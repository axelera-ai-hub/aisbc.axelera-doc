.. _security-guide:

==============
Security Guide
==============

This guide documents the security architecture of the Axelera Voyager BSP on
RK3588: the verified boot chain, root filesystem integrity,
and signed over-the-air updates. It covers how each mechanism is
built, how the pieces interact, and what would be required to turn it into a
production configuration.

.. admonition:: Read this first
   :class: important

   This is a **working example, not a shipping security feature.**

   We will not ship with secure boot enabled.
   Everything from U-Boot upwards is therefore implemented and functional, with
   development keys deliberately committed to the repository so that a clean
   kas build produces a bootable, self-consistent demonstration with no
   external inputs and no per-developer setup.

   The hardware root of trust below U-Boot (loader signing and OTP fusing)
   is implemented and has been tested on a sacrificial board, but it is
   **disabled by default**: fusing the OTP is irreversible. Without it the
   chain provides no security guarantee whatsoever. See
   :ref:`security-overview` for what that means concretely and
   :ref:`security-production-otp` for how to enable it.

   Read the rest of this document as "here is how the mechanism works and how
   you would configure it", not "here is how this device is secured".

.. contents::
   :local:
   :depth: 2


.. _security-overview:

Overview
========

Seven largely independent mechanisms are involved:

.. list-table::
   :header-rows: 1
   :widths: 22 30 48

   * - Mechanism
     - Protects
     - Enforcement point
   * - Rockchip loader secure boot
     - ``idblock`` (DDR init and SPL)
     - BootROM, against a hash fused into OTP
   * - SPL FIT verification
     - U-Boot proper, TF-A, OP-TEE
     - SPL, against a key in its device tree
   * - AVB (Android Verified Boot)
     - ``boot.img`` (kernel + DTB + initramfs)
     - U-Boot, against a public key in U-Boot's device tree
   * - dm-verity
     - root filesystem, per 4 KiB block
     - Kernel, against a root hash embedded in the initramfs
   * - Mender artifact signing
     - OTA update payloads
     - ``mender-client``, against a public key in the rootfs
   * - OP-TEE TA verification
     - Trusted Applications
     - OP-TEE OS (BL32), against a public key in the BL32
   * - ``/data`` encryption (optional)
     - The data contained in the ``/data`` partition
     - dm-crypt, with a credential derived by an OP-TEE TA

All of them are implemented here. The first one only takes effect once the
OTP is fused, which is not done by default (see
:ref:`security-production-otp`), and ``/data`` encryption is optional (see
:ref:`security-data-encryption`).


Chain of trust
--------------

.. image:: /build/generated/secure-bootflow.drawio.*
   :width: 70%
   :alt: Verified boot chain of trust on RK3588

.. important::

   **The chain is anchored at U-Boot, not at the BootROM.**

   ``0012-avb-Validate-vbmeta-key-against-U-Boots-dts.patch`` replaces the
   eFuse-based key validation in ``validate_vbmeta_public_key()`` with a
   comparison against a key in U-Boot's device tree. That is sound
   *only if* U-Boot itself cannot be replaced, which requires the OTP
   to be fused.

   The OTP is not fused by default. On a board that is not fused, anyone
   with write access to the eMMC can replace the loader and U-Boot with ones
   carrying their own signatures.
   On such a board, every mechanism documented below is therefore a
   **correctness and integrity** mechanism (it detects accidental
   corruption, interrupted updates and unsigned artifacts) and not a defence
   against an attacker with physical or root access.

   Fusing is irreversible, so it is left to an explicit build option. See
   :ref:`security-production-otp`.


.. _security-avb-vs-fit:

Why AVB and not FIT
-------------------

Rockchip's official secure boot documentation presents **FIT image signature
verification** as the supported mechanism for Linux on RK3588, and describes
AVB as the preferred method for other SoCs but **NOT for the RK3588**.
This BSP does the opposite: it runs a Linux system through Rockchip's Android
bootflow (``boot.img`` built with ``mkbootimg``, A/B slots,
``vbmeta``) and uses AVB to verify it.
This was a deliberate choice, and it was done to maintain the generated image
types and flashing methods used up to now: changing the image to FIT would
have required an entire architectural overhaul.

Two practical consequences follow, and both matter when reading vendor
material:

* **Vendor documentation on this subject should be treated as a starting
  point, not as authoritative.** The claim that AVB is not supported
  is demonstrably not true on this platform, thanks to our work and custom
  patches to allow just that. Where the Rockchip docs
  and the behaviour observed here disagree, the observed behaviour has been
  right so far.
* **This BSP is off the vendor-supported path.** Rockchip support for AVB
  problems on the RK3588 SoC should not be assumed, and BSP bumps may break
  the patches in :ref:`security-uboot` without warning. Budget for that at
  every kernel or U-Boot version bump.


.. _security-partitions:

Partition layout
================

The security work reshaped the GPT substantially. The layout below is the
final state after the introduction of security features, as produced by
``meta-axelera/meta-voyager/wic/voyager-gptdisk.wks.in``.

.. list-table::
   :header-rows: 1
   :widths: 8 20 12 60

   * - Dev
     - Name
     - Size
     - Purpose
   * - N/A
     - ``idblock``
     - N/A
     - ``--no-table``; BootROM-loaded TPL/SPL at sector 32
   * - p1
     - ``uboot``
     - 12M
     - U-Boot proper
   * - p2
     - ``boot_a``
     - 48M
     - Slot A ``boot.img`` (kernel + resource + verity initramfs)
   * - p3
     - ``boot_b``
     - 48M
     - Slot B ``boot.img``
   * - p4
     - ``misc``
     - 512K
     - AVB bootloader control block. Required by Rockchip's AVB code
       to exist; see :ref:`security-uboot-ab` for why it is not actually
       used for slot selection.
   * - p5
     - ``security``
     - 2M
     - Required by the Rockchip bootflow; unused in practice
   * - p6
     - ``vbmeta_a``
     - 768K
     - Signed AVB metadata for slot A
   * - p7
     - ``vbmeta_b``
     - 768K
     - Signed AVB metadata for slot B
   * - p8
     - ``env_a``
     - 128K
     - U-Boot environment (main)
   * - p9
     - ``env_b``
     - 128K
     - U-Boot environment (redundant)
   * - p10
     - ``system_a``
     - 2048M
     - Slot A dm-verity rootfs (ext4 + appended hash tree)
   * - p11
     - ``system_b``
     - 2048M
     - Slot B dm-verity rootfs
   * - p12
     - ``voyager-factory``
     - 128M
     - Factory data, mounted at ``/factory``
   * - p13
     - ``voyager-data``
     - rest
     - Persistent data, mounted at ``/data``; backs the ``/etc`` and ``/home``
       overlays. Grown to fill the eMMC on first boot, and LUKS2-encrypted
       when ``AXE_DATA_CRYPT`` is set (see :ref:`security-data-encryption`)

.. important::

   The partition layout introduced for the security implementation is
   different from the layout used in earlier releases. When upgrading a
   device from a release with a different partition layout (for example,
   from 1.3.x to 2.0.x), a full reflash using the corresponding ``.wic``
   image is required. An ``.update.img`` must not be used for this
   transition.

   See :ref:`flashing` for the board-specific flashing procedure.

The environment offset invariant
--------------------------------

``CONFIG_ENV_OFFSET`` in ``environment.cfg`` is an absolute byte offset that
U-Boot uses before any partition table is parsed. It **must** land exactly on
the start of ``env_a``. This is a hand-maintained invariant with no build-time
check, and it is the single most common way to break this layout.

The arithmetic for the current layout, with ``--align 8192`` (8 MiB) on
``uboot``:

.. code-block:: text

   uboot      8M      -> 20M
   boot_a     20M     -> 68M     (48M)
   boot_b     68M     -> 116M    (48M)
   misc       116M    -> 116.5M  (512K)
   security   116.5M  -> 118.5M  (2M)
   vbmeta_a   118.5M  -> 119.25M (768K)
   vbmeta_b   119.25M -> 120M    (768K)
   env_a      120M            = 0x7800000  <-- CONFIG_ENV_OFFSET
   env_b      120.125M        = 0x7820000  <-- CONFIG_ENV_OFFSET_REDUND

This is why the series shrank ``boot_a``/``boot_b`` from 32M to 30M when
introducing ``misc``, ``security`` and ``vbmeta_{a,b}``: the four new
partitions total exactly 4 MiB, so 2 MiB came out of each boot slot to keep
the environment at ``0x5400000``. When the boot slots were later grown to 48M
for the verity initramfs, the offsets moved to ``0x7800000``.


Changing the layout
-------------------

Partition numbers are hardcoded in seven places. If you renumber anything,
work through all of them:

.. list-table::
   :header-rows: 1
   :widths: 55 45

   * - File
     - Contains
   * - ``meta-voyager/wic/voyager-gptdisk.wks.in``
     - the layout itself
   * - ``recipes-bsp/u-boot/u-boot-rockchip/environment.cfg``
     - ``CONFIG_ENV_OFFSET``, ``CONFIG_ENV_OFFSET_REDUND``
   * - ``recipes-bsp/u-boot/libubootenv/fw_env.config``
     - ``p8`` / ``p9``
   * - ``conf/machine/include/mender.inc``
     - rootfs A/B numbers, data partition number
   * - ``conf/machine/include/axelera-base.inc``
     - ``OVERLAYFS_ETC_DEVICE``
   * - ``recipes-core/base-files/files/fstab``
     - ``/factory``, ``/data``
   * - ``recipes-mender/mender-client/files/mender.conf``
     - rootfs, boot and vbmeta device paths

Additionally, ``avbtool add_hash_footer --partition_size`` in
``linux-rockchip.inc`` must match the ``boot_a``/``boot_b`` ``--fixed-size``
exactly (currently ``50331648`` = 48 MiB). A mismatch produces a ``boot.img``
whose footer is written at the wrong offset, and AVB verification fails at
boot with a magic or hash error.


.. _security-keys:

Key material
============

There are **four** distinct key roles. Three of them are RSA keypairs used at
different boot stages by different tools, so it is best to not confuse them.

.. list-table::
   :header-rows: 1
   :widths: 20 14 22 44

   * - Role
     - Algorithm
     - Tool
     - Where the public half lives
   * - Loader and U-Boot key
     - **RSA-2048**
     - ``mkimage``, ``rk_sign_tool``
     - SPL device tree
   * - AVB root key
     - **RSA-2048**
     - ``avbtool``
     - In U-Boot's device tree as
       ``public-key`` in the ``/avb`` node
   * - Mender artifact key
     - RSA (size configurable)
     - ``mender-artifact``
     - Rootfs, ``/etc/mender/artifact-verify-key.pem``
   * - OP-TEE TA signing key
     - **RSA-2048**
     - ``sign_encrypt.py``, ``change_puk``
     - OP-TEE OS (BL32), ``oem_n`` key slot


Development keys in the tree
----------------------------

Two private keys are committed to the repository:

* ``meta-axelera/recipes-kernel/linux/files/private_key.pem`` - AVB
* ``meta-axelera/recipes-mender/mender-client/files/dev-private.key`` - Mender

This is **intentional**. Keeping them in-tree is what makes the example
reproducible: a clean checkout builds, boots and accepts a signed OTA
with no key ceremony and no per-developer configuration.

The obvious consequence is that any device built with defaults trusts anyone
who has cloned the repository. Given that the chain is unanchored anyway (see
:ref:`security-overview`), these keys are not the weakest link, but they do
mean the repository must be treated as containing no secrets.

.. warning::

   Removing the files later is not sufficient. Both keys are in git history
   and would have to be treated as permanently compromised, with history
   rewritten or the repository re-created.


.. _security-key-variables:

Where the keys come from
------------------------

Each key is read from a location set in ``kas/include/base.yaml``, under
``local_conf_header``. For the directories, the file names inside them are
fixed.

.. list-table::
   :header-rows: 1
   :widths: 30 26 44

   * - Variable
     - Points to
     - Default
   * - ``AXE_UBOOT_SIGN_KEY_DIR``
     - A directory containing ``dev.key``, ``dev.pubkey``, ``dev.crt``
     - Empty: the loader and U-Boot are not signed, and Rockchip's prebuilt
       SPL is used. See :ref:`security-loader-signing`.
   * - ``AXE_AVB_SIGN_KEY_DIR``
     - A directory containing ``private_key.pem``
     - ``meta-axelera/recipes-kernel/linux/files``, the development key.
       Must not be empty, since every build signs ``boot.img``.
   * - ``AXE_MENDER_ARTIFACT_SIGN_KEY``
     - A private key file, under any name
     - ``recipes-mender/mender-client/files/dev-private.key``.
   * - ``AXE_MENDER_ARTIFACT_PUBKEY``
     - A public key file, under any name
     - ``recipes-mender/mender-client/files/dev-public.key``.
   * - ``AXE_OPTEE_TA_SIGN_KEY_DIR``
     - A directory containing ``oem_privkey.pem``
     - Empty: OP-TEE keeps Rockchip's public test key, and TAs are signed
       with it. See :ref:`security-optee-ta-key`.
   * - ``AXE_DATA_CRYPT``
     - ``"1"`` to encrypt ``/data``
     - ``"0"``: ``/data`` is plaintext. Requires ``AXE_OPTEE_TA_SIGN_KEY_DIR``
       when enabled. See :ref:`security-data-encryption`.

Paths are resolved inside kas-container, where ``${TOPDIR}/..`` is the
repository root. Keys that must not be committed belong in
``${TOPDIR}/../env/keys/<name>``: the ``env/`` directory is ignored by git.


Generating the U-Boot/SPL key
-----------------------------

Note that for U-Boot/SPL we do NOT include a development keypair
in the repository.
The reason for this is that these are designed to end up being burned
in the OTP area, which is **irreversible**.
Please create your own keypair and put it in the ``env/keys/uboot-spl``
directory inside the root dir of our repo.
This ``env`` directory is included in ``.gitignore``, and is a place
designed to contain the production keys in a way they won't be accidentally
included in the repo commits, but still accessible from kas-container
during the build stage.

.. code-block:: bash

   mkdir -p env/keys/uboot-spl && cd env/keys/uboot-spl
   openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out dev.key
   openssl rsa -in dev.key -pubout -out dev.pubkey
   openssl req -batch -new -x509 -key dev.key -out dev.crt
   chmod 600 dev.key

``mkimage`` signs with ``dev.key`` but takes the public key it embeds
in the SPL from ``dev.crt``, so the three files must belong to the same
key. All three commands below must print the same hash:

.. code-block:: bash

   openssl rsa  -in dev.key            -noout -modulus | sha256sum
   openssl x509 -in dev.crt            -noout -modulus | sha256sum
   openssl rsa  -pubin -in dev.pubkey  -noout -modulus | sha256sum

.. warning::

   Once a board's OTP is fused with the hash of this key, the board only
   boots loaders signed with it, permanently. Keep the key, and the
   signed MASKROM loader built with it, backed up: the loader is the only
   way to reflash a fused board through MASKROM.


Generating the AVB root key
---------------------------

.. code-block:: bash

   mkdir -p env/keys/avb
   openssl genpkey -algorithm RSA \
       -pkeyopt rsa_keygen_bits:2048 \
       -outform PEM \
       -out env/keys/avb/private_key.pem

Point ``AXE_AVB_SIGN_KEY_DIR`` at this key in ``kas/include/base.yaml``
by uncommenting the correct line under ``avb-signing``:

.. code-block:: diff


   diff --git a/kas/include/base.yaml b/kas/include/base.yaml
   index 29a9e24..d6e6f7f 100644
   --- a/kas/include/base.yaml
   +++ b/kas/include/base.yaml
   @@ -180,8 +180,8 @@ local_conf_header:
        # AXE_UBOOT_SIGN_KEY_DIR = "${TOPDIR}/../env/keys/uboot-spl"

      avb-signing: |
   -    AXE_AVB_SIGN_KEY_DIR = "${TOPDIR}/../meta-axelera/recipes-kernel/linux/files"
   -    # AXE_AVB_SIGN_KEY_DIR = "${TOPDIR}/../env/keys/avb"
   +    # AXE_AVB_SIGN_KEY_DIR = "${TOPDIR}/../meta-axelera/recipes-kernel/linux/files"
   +    AXE_AVB_SIGN_KEY_DIR = "${TOPDIR}/../env/keys/avb"

      engineering: |
        DISTRO_FEATURES:append = "${@' voyager-dm-verity' if d.getVar('AXE_ENGINEERING_BUILD') != '1' else ''}"

The public part of the key will be automatically extracted by U-Boot's
recipe before embedding it in its device tree.


Generating the Mender artifact key
----------------------------------

.. code-block:: bash

   openssl genpkey -algorithm RSA \
       -pkeyopt rsa_keygen_bits:3072 \
       -out mender-private.key

   openssl rsa -in mender-private.key -pubout -out mender-public.key

Both halves are wired in through kas:

.. code-block:: diff

   diff --git a/kas/include/base.yaml b/kas/include/base.yaml
   index b90ce52..c6e8dd5 100644
   --- a/kas/include/base.yaml
   +++ b/kas/include/base.yaml
   @@ -167,5 +167,5 @@ local_conf_header:
        TOOLCHAIN_TARGET_TASK:append = "${@'' if d.getVar('PN') == 'buildtools-tarball' else ' kernel-devsrc'}"

      mender: |
   -    AXE_MENDER_ARTIFACT_SIGN_KEY = "/work/meta-axelera/recipes-mender/mender-client/files/dev-private.key"
   -    AXE_MENDER_ARTIFACT_PUBKEY = "/work/meta-axelera/recipes-mender/mender-client/files/dev-public.key"
   +    AXE_MENDER_ARTIFACT_SIGN_KEY = "path/to/your/mender-private.key"
   +    AXE_MENDER_ARTIFACT_PUBKEY = "path/to/your/mender-public.key"

Paths are resolved inside the kas container, so ``/work`` is the bind-mounted
repository root. A key held outside the repository must be mounted into the
container explicitly.

``AXE_MENDER_ARTIFACT_SIGN_KEY`` is consumed by ``voyager-updateimg.bbclass``
at artifact-build time and has no default; the class calls ``bbfatal`` if it
is empty, so an unsigned artifact cannot be produced by accident.
``AXE_MENDER_ARTIFACT_PUBKEY`` defaults to the shipped development key in
``mender-client_3.%.bbappend``, which means a **missing** public key silently
yields a device that trusts the development key. Consider making that default
fatal for production builds.


Generating the OP-TEE TA signing key
------------------------------------

.. code-block:: bash

   mkdir -p env/keys/optee
   openssl genrsa -out env/keys/optee/oem_privkey.pem 2048

Then point ``AXE_OPTEE_TA_SIGN_KEY_DIR`` at it in ``kas/include/base.yaml``,
by uncommenting the line under ``optee-signing``:

.. code-block:: yaml

   optee-signing: |
     AXE_OPTEE_TA_SIGN_KEY_DIR = "${TOPDIR}/../env/keys/optee"

.. important::

   The key must be RSA-2048: ``change_puk``, which puts its public half into
   OP-TEE, refuses any other size. See :ref:`security-optee-ta-key`.


.. _security-loader-signing:

Loader and U-Boot signing
=========================

The SPL verifies U-Boot proper before handing over to it, and every
image below the kernel is signed with a single key, so that the same
images keep working once the OTP is fused and the BootROM starts
verifying the loader as well (see :ref:`security-production-otp`).


What is signed and what verifies it
-----------------------------------

.. list-table::
   :header-rows: 1
   :widths: 30 25 45

   * - Image
     - Signed by
     - Verified by
   * - ``uboot.img`` (FIT: U-Boot, TF-A, OP-TEE, U-Boot DTB)
     - ``mkimage``
     - SPL, against the public key embedded in its device tree
   * - ``idblock.img`` (DDR init and SPL)
     - ``rk_sign_tool``
     - BootROM, only once the OTP is fused
   * - MASKROM loader (``rk3588_spl_loader_*.bin``)
     - ``rk_sign_tool``
     - BootROM, only once the OTP is fused

The FIT signature uses SHA-256 with RSA-2048 and PSS padding. ``mkimage``
marks the key as *required* in the SPL device tree, so the SPL refuses
to boot a ``uboot.img`` that is not signed with that key, whether or not
the OTP is fused.


Enabling it
-----------

Signing is controlled by ``AXE_UBOOT_SIGN_KEY_DIR``, which
by default is unset.
In :ref:`security-keys`, we created the keypair in ``env/keys/uboot-spl/``.
To enable this signing and checking, add the following in
``kas/include/base.yaml``, under the ``local_conf_header`` section:

.. code-block:: yaml

   uboot-signing: |
     AXE_UBOOT_SIGN_KEY_DIR = "${TOPDIR}/../env/keys/uboot-spl"

When the variable is set, ``u-boot-rockchip.bbappend``:

* sets ``RK_UBOOT_SPL``, so the SPL is built from source; Rockchip's
  prebuilt SPL does not contain our key and cannot verify U-Boot;
* adds ``fit-signature.cfg``, which enables ``CONFIG_FIT_SIGNATURE`` and
  ``CONFIG_SPL_FIT_SIGNATURE``, and enlarges the SPL heap with
  ``CONFIG_SPL_SYS_MALLOC_F_LEN=0x200000``: the SPL uses the simple
  allocator, which never frees, and decompressing the images while
  checking signatures exhausts the default 512 KiB;
* copies the keys into ``${B}/keys``, where ``make.sh`` expects them;
* repacks the idblock with the SPL built from source and signs it.
  The base recipe's ``make.sh --idblock`` packs Rockchip's prebuilt SPL
  and does not sign it;
* signs the MASKROM loader, deployed as ``loader.bin``, with the same key.
  Once the OTP is fused, the BootROM refuses unsigned loaders, and
  ``upgrade_tool DB`` fails with ``Download boot failed!``. A signed loader
  also works on boards that are not fused.

We also include a patch in ``u-boot-rockchip`` required for any of this
to work: without it, ``mkimage`` signs with the host OpenSSL's default
PSS salt length, which newer OpenSSL versions set to the digest length,
while the SPL only accepts the maximum.
The build then fails its own signature check with
``invalid pss padding (leftmost byte of db isn't 0x01)``.
The patch itself forces ``mkimage`` to sign with the maximum PSS salt length.


Checking a build
----------------

In ``log.do_compile`` of ``u-boot-rockchip``, a signed build reports:

.. code-block:: text

   Signature check OK
   Verifying Hash Integrity ... sha256,rsa2048:dev+
   Image(signed, version=0): uboot.img (FIT with uboot, trust...) is ready
   Image(signed): rk3588_spl_loader_v1.18.113.bin (with spl, ddr...) is ready
   signing idblock ok

An unsigned build reports ``Image(no-signed)`` instead.


Checking a board
----------------

On the serial console, the SPL reports the OTP enable flag and the
result of the signature check:

.. code-block:: text

   ## Verified-boot: 0
   sha256,rsa2048:dev+

``Verified-boot: 0`` means the OTP enable flag is not set.
``dev+`` means U-Boot was verified with the key. A ``uboot.img`` signed
with a different key is rejected, and the board does not boot:

.. code-block:: text

   padding_pss_verify: invalid pss padding (0xbc is missing)
   Failed to verify required signature 'key-dev'
   SPL: failed to boot from all boot devices


Limits
------

Until the OTP is fused, the BootROM runs any idblock. Someone able to
write the eMMC can replace the SPL with one that verifies nothing, so
this stage alone is not a root of trust: it protects the SPL to U-Boot
handover against a modified or wrongly signed ``uboot.img``, and it
prepares the images for fusing. Until then, any board can still be
recovered through MASKROM with any loader. See
:ref:`security-production-otp` for fusing.


.. _security-avb-build:

AVB: build-side implementation
==============================

Tooling
-------

``avbtool`` comes from ``python3-avbtool-native``. The kernel recipe
uses it to sign ``boot.img`` and ``vbmeta.img``, and the U-Boot recipe
uses it to extract the public key to embed it in its device tree.
Both run it with ``nativepython3``.

Image generation
----------------

All AVB work happens in ``do_deploy:append()`` in ``linux-rockchip.inc``, in
three steps.

**1. Build boot.img with the verity ramdisk embedded**

.. code-block:: bash

   ${S}/scripts/mkbootimg \
       --kernel  ${B}/arch/${ARCH}/boot/Image.lz4 \
       --ramdisk ${DEPLOY_DIR_IMAGE}/${INITRAMFS_IMAGE}-${MACHINE}.cpio.gz \
       --second  ${B}/resource.img \
       --cmdline "root=PARTUUID=${RK_ROOTDEV_UUID}" \
       -o ${DEPLOYDIR}/boot.img

The image is rebuilt by hand rather than reusing the kernel's own
``boot.img`` because ``mkbootimg`` must be given ``--ramdisk``, and because
``--cmdline`` now carries ``root=``. The hardcoded ``PARTUUID`` values were
removed from the board device trees' ``bootargs`` in a separate commit so
that this is the single source of truth.

**2. Add the AVB hash footer**

.. code-block:: bash

   nativepython3 ${STAGING_BINDIR_NATIVE}/avbtool add_hash_footer \
       --image          ${DEPLOYDIR}/boot.img \
       --partition_name boot \
       --partition_size 50331648 \
       --algorithm      SHA256_RSA2048 \
       --key            ${AXE_AVB_SIGN_KEY_DIR}/private_key.pem

``--partition_name boot`` (not ``boot_a``) is significant; see
:ref:`security-uboot-partname`.

**3. Generate the standalone vbmeta image**

.. code-block:: bash

   nativepython3 ${STAGING_BINDIR_NATIVE}/avbtool make_vbmeta_image \
       --include_descriptors_from_image ${DEPLOYDIR}/boot.img \
       --padding_size 4096 \
       --algorithm    SHA256_RSA2048 \
       --key          ${AXE_AVB_SIGN_KEY_DIR}/private_key.pem \
       --output       ${DEPLOYDIR}/vbmeta.img

``vbmeta.img`` is the signed root of the AVB metadata: it carries the hash
descriptor extracted from ``boot.img`` plus a signature over the whole
structure. It is written to *both* ``vbmeta_a`` and ``vbmeta_b`` by the WKS.

An unsigned copy of ``boot.img`` is also deployed as ``unsigned_boot.img``
for debugging and lab testing.

.. note::

   This logic originally lived in ``do_install:append()`` and was moved to
   ``do_deploy:append()`` when dm-verity was introduced, because the ramdisk
   dependency created a loop through the image recipe.


.. _security-uboot:

AVB: U-Boot modifications
=========================

Five patches and one config fragment are applied to the Rockchip U-Boot fork.
All are marked ``Upstream-Status: Inappropriate [oe-specific]``.

These patches are what makes AVB verification work for a Linux payload rather
than an Android one; see :ref:`security-avb-vs-fit`. They are the most
fragile part of the BSP and the first thing to re-test after any U-Boot
version bump; three of the five touch ``common/android_bootloader.c``.

.. list-table::
   :header-rows: 1
   :widths: 8 34 58

   * - #
     - Patch
     - Purpose
   * - 0010
     - ``avb-Spoof-A-B-slot-routing-to-follow-Mender``
     - Make AVB read the active slot from the U-Boot environment
   * - 0011
     - ``android_bootloader.c-Fix-boot-crash-with-AVB-images``
     - Strip the A/B suffix before descriptor lookup
   * - 0012
     - ``avb-Validate-vbmeta-key-against-U-Boots-dts``
     - Replace eFuse key validation with a key embedded in dts
   * - 0013
     - ``include-configs-Enlarge-SYS_BOOTM_LEN``
     - 64M -> 128M decompression window
   * - 0014
     - ``android_bootloader-Avoid-to-skip_initramfs-for-dm-ve``
     - Stop U-Boot suppressing the initramfs

``secureboot.cfg`` contains a single option:

.. code-block:: text

   CONFIG_ANDROID_AB=y


.. _security-uboot-ab:

0010 - Slot routing
-------------------

Two A/B mechanisms are in play and they disagree:

* **AVB** reads the active slot from the ``misc`` partition's bootloader
  control block, via ``rk_avb_get_current_slot()``.
* **Mender** reads and writes the U-Boot environment variable
  ``mender_boot_part``.

Rather than teach Mender to write the ``misc`` partition, which
would make the matter extremely complex,
the patch redirects AVB to the environment:

.. code-block:: diff

    int ab_get_slot_suffix(char *slot_suffix)
    {
   -	/* TODO: get from pre-loader or misc partition */
   -	if (rk_avb_get_current_slot(slot_suffix)) {
   -		printf("rk_avb_get_current_slot() failed\n");
   -		return -1;
   -	}
   +	/* Mender Integration: Override AVB slot selection */
   +	ulong part_num = env_get_ulong("mender_boot_part", 10, MENDER_ROOTFS_PART_A_NUMBER);

The patch also allows AVB to write the Mender variables back on a failed
boot, so that a boot-loop is broken by the same mechanism Mender uses.

Note the consequence: ``mender_boot_part`` holds a **rootfs** partition number
(10 or 11), and U-Boot derives the *boot* slot from it. The mapping between
rootfs slot and boot slot is therefore fixed by convention in three places:
this patch, the update module, and the WKS ordering; therefore it is not
expressible as configuration.

``MENDER_ROOTFS_PART_A_NUMBER`` reaches U-Boot through
``config_mender_defines.h``, generated by meta-mender's U-Boot integration.

.. note::

   The ``misc`` partition still has to exist for the Rockchip AVB code to
   initialise, but is no longer consulted for slot selection.


.. _security-uboot-partname:

0011 - Descriptor name mismatch
-------------------------------

``avbtool add_hash_footer --partition_name boot`` writes a descriptor named
``boot``. U-Boot, however, passes the *physical* partition name (``boot_a``
or ``boot_b``) into ``android_slot_verify()`` as the requested partition,
and libavb then fails to find a matching descriptor. The resulting NULL
dereference on the ``hdr`` array crashes the boot.

The patch strips the slot suffix before building the request list:

.. code-block:: diff

   +	char boot_base_partname[PART_NAME_LEN] = {0};
   +
   +	strncpy(boot_base_partname, boot_partname, sizeof(boot_base_partname) - 1);
   +
   +	if (slot_suffix && strlen(slot_suffix) >= 2) {
   +		/* drop a trailing "_a" / "_b" if present */
   +	}
   +
    	const char *requested_partitions[] = {
   -		boot_partname,
   +		boot_base_partname,

The alternative, signing each slot with ``--partition_name boot_a`` and
``boot_b`` and generating two vbmeta images, was not taken; it would imply
maintaining two distinct signed boot images per build, which would be identical
in all except the ``partition_name``.

.. _security-uboot-pubkey:

0012 - Embedded public key
---------------------------

In the vendor tree, ``validate_vbmeta_public_key()`` and
``validate_public_key_for_partition()`` either validate the key against eFuse
(``avb_atx_validate_vbmeta_public_key()``) or trust any key, depending on
``CONFIG_AVB_VBMETA_PUBLIC_KEY_VALIDATE``. In the second case, AVB
verification is a no-op: any correctly formatted vbmeta, signed with any key,
is accepted.

The patch makes both functions compare the key in vbmeta with the
``public-key`` property of the ``/avb`` node in U-Boot's own device tree:

.. code-block:: dts

   / {
       avb {
           u-boot,dm-pre-reloc;
           public-key = /incbin/("avb_root_pub.bin");
       };
   };

The node is defined in ``arch/arm/dts/axe-avb.dtsi``, which the patch includes
from the board device trees: ``rk3588-antelao-axe-sbc.dts``, and
``rk3588-evb.dts``, which itx-3588j uses. ``avb_root_pub.bin`` is generated at
build time from ``AXE_AVB_SIGN_KEY_DIR``, so the key is not part of the U-Boot
source, and the dtsi itself is MIT-licensed.
This allows clients enforcing secureboot to not have to disclose their public
key under the GPL license.

The key must be read from U-Boot's own device tree. With
``CONFIG_USING_KERNEL_DTB``, Rockchip's U-Boot switches ``gd->fdt_blob`` to
the kernel's device tree, which comes from the ``boot.img`` being verified: a
key read from there would let any ``boot.img`` carry its own trusted key. The
patch reads ``gd->ufdt_blob`` instead, which keeps pointing at U-Boot's device
tree. A missing key, a missing device tree or a length mismatch all leave the
key untrusted; a missing key is reported as:

.. code-block:: text

   avb_check_root_pub: No AVB root public key in U-Boot's device tree

The patch also forces the device lock state to locked, since an unlocked
device skips verification entirely. As a consequence, the ``security``
partition's lock state is ignored, and there is no supported way to unlock a
unit for development.

The key is only as protected as U-Boot itself: it lives in the U-Boot device
tree inside ``uboot.img``, which the SPL verifies only when loader signing is
enabled (see :ref:`security-loader-signing`), and the SPL is in turn verified
by the BootROM only once the OTP is fused.


0013 - Decompression window
---------------------------

Adding the ramdisk pushed the decompressed image past U-Boot's default 64 MiB
``bootm`` window:

.. code-block:: text

   Uncompressing LZ4 Kernel Image from 0x05480000 to 0x00400000 ...
   Image too large(0x4000000 >= 0x4000000): increase CONFIG_SYS_BOOTM_LEN

Raised to 128 MiB.


.. _uboot-initramfs-suppression:

0014 - Initramfs suppression
----------------------------

Rockchip's ``android_bootloader_boot_flow()`` passes ``skip_initramfs`` on the
kernel command line unless it detects Android >= 10 with dynamic partitions.
Since dm-verity setup lives *in* the initramfs, skipping it means the rootfs
is never mapped:

.. code-block:: diff

   -		if (ab_is_support_dynamic_partition(dev_desc)) {
   -			mode_cmdline = "androidboot.force_normal_boot=1";
   -		} else {
   -			mode_cmdline = "skip_initramfs";
   -		}
   +		/* For Linux dm-verity, do NOT skip_initramfs */
   +		mode_cmdline = "androidboot.force_normal_boot=1";


.. _security-dmverity:

dm-verity
=========

dm-verity presents the rootfs as a read-only device-mapper target whose every
4 KiB block is checked against a Merkle tree at read time. The tree's root
hash is fixed at build time and baked into the initramfs, which is itself
inside the AVB-verified ``boot.img``.


Kernel configuration
--------------------

``meta-axelera/recipes-kernel/linux/files/security.cfg``:

.. code-block:: text

   # Options to allow DM Verity
   CONFIG_BLK_DEV_DM=y
   CONFIG_DM_CRYPT=y
   CONFIG_BLK_DEV_CRYPTOLOOP=y
   CONFIG_DM_VERITY=y

.. note::

   This configuration came from the Rockchip reference configuration.


Build configuration
-------------------

.. code-block:: diff

   diff --git a/meta-axelera/meta-voyager/conf/distro/voyager.conf b/meta-axelera/meta-voyager/conf/distro/voyager.conf
   --- a/meta-axelera/meta-voyager/conf/distro/voyager.conf
   +++ b/meta-axelera/meta-voyager/conf/distro/voyager.conf
   @@ -39,5 +39,10 @@ DISTRO_FEATURES:remove = "vulkan"

   +INITRAMFS_IMAGE = "dm-verity-image-initramfs"
   +DM_VERITY_IMAGE = "voyager-image-weston"
   +DM_VERITY_IMAGE_TYPE = "ext4"
   +IMAGE_CLASSES += "dm-verity-img"

``dm-verity-img.bbclass`` (from ``meta-security``) hooks the image type named
by ``DM_VERITY_IMAGE_TYPE`` for the recipe named by ``DM_VERITY_IMAGE``, runs
``veritysetup format`` over the ext4 image, appends the hash tree, and
deposits ``<image>.ext4.verity`` in ``IMGDEPLOYDIR``. The root hash is picked
up by ``dm-verity-image-initramfs``, whose init script maps the volume.

.. warning::

   ``DM_VERITY_IMAGE`` is set to ``voyager-image-weston`` specifically. Other
   images that include ``voyager-image.inc`` will not get a ``.verity``
   artifact, but the WKS unconditionally references
   ``${IMAGE_LINK_NAME}.${DM_VERITY_IMAGE_TYPE}.verity``. Building a different
   image against this WKS will fail at ``do_image_wic`` rather than produce
   something insecure, but the failure is opaque.


Breaking the dependency loop
----------------------------

The natural dependency graph is circular:

.. code-block:: text

   voyager-image-weston:do_image_wic
       needs boot.img
           needs the verity initramfs
               needs the root hash
                   needs voyager-image-weston's ext4  <-- same recipe

It is resolved by keeping the loop between *tasks* rather than recipes:

* ``do_image_voyager_updateimg[depends]`` and ``do_image_wic[depends]`` point
  at ``${PN}:do_image_ext4`` and ``virtual/kernel:do_deploy``, never at
  ``do_image_complete``.
* ``IMAGE_FSTYPES`` and ``IMAGE_TYPEDEP`` were converted away from ``:append``
  so that the initramfs recipe can override them:

  .. code-block:: text

     # meta-voyager/recipes-core/images/dm-verity-image-initramfs.bbappend
     IMAGE_FSTYPES = "cpio.gz"
     IMAGE_CLASSES = "dm-verity-img"
     IMAGE_ROOTFS_SIZE = "8192"

  Without the hard assignment the initramfs would inherit ``wic``,
  ``voyager-updateimg`` and friends from the distro and recurse.


Runtime consequences
--------------------

A verity rootfs is immutable. Everything that used to write to ``/`` must be
relocated:

* ``/etc`` is an overlayfs with its upper layer on ``/data`` (p13), assembled
  by ``overlayfs-etc-preinit.sh``.
* ``/factory`` (p12) holds Mender's ``device_type``.
* ``/data`` holds Mender state and the update staging area.
* ``/home`` also lives in ``/data`` as an overlay, so the user's home directory
  can be used as normal.

Any packaging change that installs a file expected to be modified in place
will now fail at runtime rather than at build time.


.. _security-mender:

Signed OTA updates
==================

Why the rootfs A/B module was replaced
--------------------------------------

Mender's stock ``rootfs-image`` update module writes a filesystem image to
the inactive rootfs partition. Under this design that is not sufficient:

* The rootfs image is now ``ext4 + verity hash tree``, and its root hash is
  baked into the initramfs inside ``boot.img``. Updating the rootfs without
  updating ``boot.img`` produces a hash mismatch and an unbootable slot.
* ``boot.img`` and ``vbmeta.img`` are no longer shipped inside the rootfs
  (they moved to ``do_deploy``), so the old post-install script that copied
  them out of ``/boot`` no longer has anything to copy.

We therefore replaced ``mender-axelera-state-scripts`` with a custom
update module, ``mender-voyager-update-module``, which ships all three
images together.


Artifact structure
------------------

``voyager-updateimg.bbclass`` builds a zstd tarball containing:

.. code-block:: text

   <image>.ext4.verity     rootfs + hash tree
   boot.img                signed, with AVB footer and verity initramfs
   vbmeta.img              signed AVB metadata
   contents.json           { "boot": ..., "root": ..., "vbmeta": ... }

wrapped in a Mender ``module-image`` artifact of type ``mender-update``.
``contents.json`` gives the on-device module the filenames without needing to
guess them from ``DISTRO_VERSION``.


Artifact verification
---------------------

Verification is configured through ``mender.conf``:

.. code-block:: text

   "ArtifactVerifyKey": "/etc/mender/artifact-verify-key.pem"

installed from ``AXE_MENDER_ARTIFACT_PUBKEY`` by
``mender-client_3.%.bbappend``.


The mender.conf split
---------------------

Mender reads two configuration files: ``/var/lib/mender/mender.conf``
(persistent) and ``/etc/mender/mender.conf`` (transient). The BSP previously
installed its own ``/etc/mender/mender.conf`` and symlinked the other to it,
so both reads saw the same file. That was harmless until signature checking
was added, at which point:

.. code-block:: text

   ERRO[0000] both ArtifactVerifyKey and ArtifactVerifyKeys are set

The fix is to stop overriding the install and let the upstream
``mender-client`` recipe do its own splitting of the ``mender.conf`` found in
``SRC_URI``. The update module compensates by merging both files when it
parses configuration.


Update flow
-----------

.. list-table::
   :header-rows: 1
   :widths: 26 74

   * - State
     - Action
   * - ``Download``
     - Stream the tarball into ``/data/mender/update-files/staging``
   * - ``ArtifactInstall``
     - Unpack, read ``contents.json``, then write rootfs -> inactive
       ``system_{a,b}``, ``boot.img`` -> inactive ``boot_{a,b}``,
       ``vbmeta.img`` -> inactive ``vbmeta_{a,b}``. Set
       ``mender_boot_part``, ``upgrade_available=1``, ``bootcount=0``
   * - ``ArtifactVerifyReboot``
     - Assert ``upgrade_available == 1``
   * - ``ArtifactCommit``
     - Clear ``upgrade_available``
   * - ``ArtifactRollback``
     - Restore ``mender_boot_part`` from ``${FILES}/tmp/orig-part``
   * - ``Cleanup``
     - Remove the staging directory

The module reports ``SupportsRollback: Yes`` and
``NeedsArtifactReboot: Automatic``.

Because U-Boot's AVB slot selection is driven by ``mender_boot_part``
(patch 0010), writing that variable is what switches *both* the rootfs and
the verified boot slot atomically.

.. note::

   Slot A/B routing depends on ``fw_setenv`` writing an environment that
   U-Boot can read. The ``mender_saveenv_canary`` check in the module exists
   to catch a broken integration. Related: ``mkenvimage`` is invoked with
   ``-r`` so the generated ``u-boot-env.img`` carries the redundant-environment
   flag byte that ``CONFIG_ENV_OFFSET_REDUND`` makes U-Boot expect; without
   it, every boot logs ``*** Warning - bad CRC, using default environment``
   and the Mender variables are silently lost.


.. _security-optee:

OP-TEE
======

OP-TEE is the operating system of the Arm secure world. It runs Trusted
Applications (TAs) on behalf of Linux, and provides secure storage.


Components
----------

.. list-table::
   :header-rows: 1
   :widths: 24 30 46

   * - Component
     - Source
     - Notes
   * - OP-TEE OS (BL32)
     - ``bin/rk35/rk3588_bl32_v1.17.bin`` from rkbin
     - Prebuilt by Rockchip: OP-TEE 3.13 with Rockchip's changes
       (``3.13.0-860``). Packed into ``uboot.img`` and started by TF-A.
   * - ``tee-supplicant``, ``libteec``
     - ``optee-rockchip``
     - Prebuilt by Rockchip. ``tee-supplicant`` loads TAs from
       ``/lib/optee_armtz`` and serves OP-TEE's RPMB requests.
   * - TAs and ``xtest``
     - ``optee-test-rockchip``
     - Built from Rockchip's ``rk_tee_user/v2`` with Rockchip's TA dev kit.
       Engineering images only.
   * - ``change_puk``
     - ``optee-rockchip-native``
     - Build-time tool that replaces the TA verification key in the BL32.

The BL32 travels in ``uboot.img``, so it is protected exactly like U-Boot:
verified by the SPL when loader signing is enabled (see
:ref:`security-loader-signing`), and anchored only once the OTP is fused.


.. _security-optee-ta-key:

TA verification
---------------

OP-TEE only loads a TA whose signature, RSASSA-PSS with SHA-256, verifies
against a public key built into the BL32. Rockchip's BL32 has three key
slots:

.. list-table::
   :header-rows: 1
   :widths: 18 22 60

   * - Slot
     - Offset in v1.17
     - Contents
   * - ``default_n``
     - ``0x68F6F``
     - Not upstream OP-TEE's public default key; presumably Rockchip's.
   * - ``rk_n``
     - ``0x6906F``
     - Presumably Rockchip's own TA key.
   * - ``oem_n``
     - ``0x6916F``
     - Rockchip's public **test key** by default.

The private half of that test key ships in Rockchip's repository
(``rk_tee_user/v2/export-ta_arm64/keys/oem_privkey.pem``): with the default
configuration, anyone can sign a TA this OP-TEE accepts.

Setting ``AXE_OPTEE_TA_SIGN_KEY_DIR`` (see :ref:`security-key-variables`)
replaces it:

* ``u-boot-rockchip`` runs Rockchip's ``change_puk`` on the BL32 before
  ``make.sh`` packs ``uboot.img``. It overwrites the ``oem_n`` slot only,
  with the public half of ``oem_privkey.pem``. The BL32 is restored from a
  pristine copy first on every compile, so a key from an earlier build
  cannot linger once the variable changes.
* ``optee-test-rockchip`` signs its TAs with the same key.

``change_puk`` exits with status 0 even when it refuses a key, so the recipe
checks its output for ``Success!`` and stops the build otherwise. The BL32
file name is set in ``AXE_RK_BL32``, and must be updated together with
``SRCREV_rkbin``.


Secure storage
--------------

Secure storage lives in the eMMC's RPMB partition. OP-TEE derives the RPMB
authentication key from the hardware unique key (HUK), which Rockchip's
OP-TEE in turn derives from OTP.

.. warning::

   On first use, OP-TEE programs the RPMB authentication key into the eMMC,
   and this is **irreversible** for that eMMC. Running ``xtest``'s 6000
   series is enough to do it. If the HUK changes afterwards, for example
   through OTP provisioning, the data in RPMB becomes unreadable.


.. _security-data-encryption:

Encrypted /data
===============

``/data`` can be encrypted with LUKS2 on dm-crypt. The credential that
unlocks it is derived at every boot by a Trusted Application from the SoC's
hardware unique key: it is never stored, and it differs on every chip.

This is **off by default**.


Enabling it
-----------

In ``kas/include/base.yaml``, uncomment the line setting ``AXE_DATA_CRYPT``
to 1:

.. code-block:: yaml

   data-encrypt: |
     AXE_DATA_CRYPT ?= "1"

``AXE_DATA_CRYPT = "1"`` adds the ``axe-data-crypt`` distro feature, which
puts the unlock module into the initramfs and mounts ``/data`` from
``/dev/mapper/data``.

This also requires ``AXE_OPTEE_TA_SIGN_KEY_DIR`` (see
:ref:`security-optee-ta-key`). The TA's secret is bound to its UUID, so with
Rockchip's public test key anyone could sign a TA with the same UUID and
derive the same secret. Without a custom key, the ``axe-luks`` recipe is
skipped, and a build with encryption enabled fails.

.. warning::

   Encryption only protects against someone who cannot run their own code
   before the initramfs locks the TA. Without the full secure boot chain, it
   protects a removed eMMC, but not a booted device: see
   :ref:`security-data-encryption-limits`.

On the first boot with encryption enabled, ``/data`` is encrypted in place,
keeping its contents. This is intended for freshly flashed devices only.


Components
----------

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Component
     - Role
   * - AXELERA LUKS TA, from ``axe-luks``
     - Derives the secret through OP-TEE's System PTA, from the HUK, its
       UUID ``9bd53899-a598-4be0-8348-135ece5ac59e`` and a context string,
       until it is locked. Installed in the initramfs only.
   * - ``axe-luks-client``, from ``axe-luks``
     - Prints the derived credential as 64 hex characters, or locks the TA.
       Installed in the initramfs only.
   * - ``initramfs-module-dmcrypt``
     - ``/init.d/81-dmcrypt``, run after dm-verity. Starts
       ``tee-supplicant``, encrypts ``/data`` on the first boot, opens it as
       ``/dev/mapper/data`` and locks the TA.
   * - Mount integration
     - With encryption enabled, ``fstab`` and ``OVERLAYFS_ETC_DEVICE`` use
       ``/dev/mapper/data`` instead of ``/dev/mmcblk0p13``.

.. important::

   The TA's UUID and the context string, ``axe-data-v1`` in ``81-dmcrypt``,
   are inputs to the derivation. Changing either changes every device's
   credential, so both must stay fixed for the life of the product.


Key derivation
--------------

Rockchip's OP-TEE derives keys from different HUKs depending on
``CONFIG_OPTEE_SECURITY_LEVEL`` (see Rockchip's TEE SDK developer guide,
chapter 12).
At level 0, the default and our setting, OP-TEE's secure storage uses a Soft
HUK shared by all chips, while other keys come from the Hard HUK, derived
from a Device Root Key burned into each chip at manufacture.

The TA's derivation was verified to be per chip: two boards running the same
image derive different secrets, each stable across reboots.

According to Rockchip's guide, the Hard HUK does not depend on the secure
boot fields fused into the OTP.


The lock
--------

After ``/data`` is open, the initramfs locks the TA: until the next reboot,
it refuses every derivation. The TA is a single instance kept alive after
its last session closes (``TA_FLAG_SINGLE_INSTANCE`` and
``TA_FLAG_INSTANCE_KEEP_ALIVE``), so the lock outlives the initramfs.

OP-TEE 3.13 has no ``TA_FLAG_INSTANCE_KEEP_CRASHED``: if the TA crashed after
the lock, a new instance could be loaded with the lock cleared. Two measures
cover this. The TA never panics: it validates every input and returns errors
instead. And its file is only in the initramfs, so once the system has
booted, there is no file to load a new instance from.


Boot sequence
-------------

On every boot, ``81-dmcrypt``:

#. starts ``tee-supplicant`` and waits for it;
#. checks that the derivation returns a 64-character credential, before
   touching the partition;
#. if ``/data`` is not LUKS yet: grows the partition by 32 MiB, the room the
   LUKS2 header needs, and encrypts it in place with
   ``cryptsetup reencrypt --encrypt``. Only the small factory partition is
   encrypted, which takes seconds;
#. if an encryption was interrupted: resumes it;
#. grows the partition to the end of the eMMC, if not done yet. The LUKS2
   data segment has a dynamic size, so the volume follows the partition;
#. opens ``/data`` as ``/dev/mapper/data``, and locks the TA.

The credential is only ever piped into ``cryptsetup``, never stored. Any
failure stops the boot, after locking the TA.

Once ``/data`` is mounted, the ``data-growfs`` service grows ext4 inside
``/dev/mapper/data``. It replaces ``mender-growfs-data``, which uses
``parted`` (GPLv3, see :ref:`build-variants-gplv3`).

LUKS2 parameters: ``aes-xts-plain64`` with a 512-bit key, hardware-accelerated
by the ARMv8 crypto extensions; PBKDF2 with a fixed 1000 iterations, since the
credential is a random 256-bit secret rather than a password; discards
allowed, as on the plaintext partition before (see below).


Testing
-------

To check that data really is encrypted on the eMMC, write a marker to
``/data``, find it through ``/dev/mapper/data``, and read the same place on
the raw partition, past the data offset from the LUKS2 header:

.. code-block:: bash

   M="AXE-PLAINTEXT-MARKER-$(date +%s)"
   echo "$M" > /data/marker.txt
   sync; echo 3 > /proc/sys/vm/drop_caches
   off=$(grep -a -b -o -m1 "$M" /dev/mapper/data | cut -d: -f1)
   dd if=/dev/mmcblk0p13 bs=4096 skip=1 count=4 2>/dev/null | grep -a -o '"segments":{[^}]*}'
   seg=16777216    # the "offset" printed above
   dd if=/dev/mapper/data bs=1 skip=$off count=64 2>/dev/null | od -c | head -2
   dd if=/dev/mmcblk0p13 bs=1 skip=$((seg + off)) count=64 2>/dev/null | od -c | head -2
   rm /data/marker.txt

The first ``dd`` shows the marker; the second shows random bytes.

Engineering images include ``cryptsetup``, to check the volume itself:

.. code-block:: bash

   # A wrong credential, in the real format, must be rejected
   head -c 32 /dev/urandom | od -An -tx1 | tr -d ' \n' | \
       cryptsetup open --test-passphrase --key-file=- --keyfile-size=64 \
       /dev/disk/by-partlabel/voyager-data

   # LUKS2, aes-xts-plain64 with 512 bits, PBKDF2 at 1000 iterations,
   # and exactly one keyslot
   cryptsetup luksDump /dev/disk/by-partlabel/voyager-data

   # Active, with discards
   cryptsetup status data


.. _security-data-encryption-limits:

Limitations
-----------

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Limitation
     - Consequence
   * - The TA cannot tell who calls it
     - Anyone who runs their own code before the initramfs locks the TA can
       derive the credential. Encryption is only meaningful with: the signed
       boot chain and fused OTP, the U-Boot console closed, the U-Boot
       environment protected from Linux (including raw writes to its
       partitions), and anti-rollback.
   * - Protection at rest only
     - Root on the running system reads ``/data`` through the open mapping,
       like any process. What the lock protects is the credential itself.
   * - No recovery keyslot
     - Deliberate. If the SoC fails, the data on that device is lost.
   * - No ``TA_FLAG_INSTANCE_KEEP_CRASHED`` in OP-TEE 3.13
     - Mitigated as described above; a crash bug in the TA combined with
       root access could still recover the credential.
   * - Discards allowed
     - TRIM reaches the eMMC, as before encryption. Someone holding the raw
       chip can see which blocks are in use, never their contents.


.. _security-production:

What a production configuration would require
=============================================

This section is **not a procedure to follow**. It exists so that the distance
between the current example and a genuinely secured device is
written down and can be estimated, should the requirement ever appear.

Software side
-------------

All of this is within the BSP and has been exercised in some form:

* Generate AVB, Mender and loader keypairs in an HSM or an offline key store.
* Point ``AXE_AVB_SIGN_KEY_DIR``, ``AXE_UBOOT_SIGN_KEY_DIR`` and
  ``AXE_OPTEE_TA_SIGN_KEY_DIR`` to the directories containing the new keys,
  and set ``AXE_MENDER_ARTIFACT_SIGN_KEY`` / ``AXE_MENDER_ARTIFACT_PUBKEY``
  (see :ref:`security-key-variables`).
* Purge the development keys, treating both as compromised and rewriting
  history.
* Make ``AXE_MENDER_ARTIFACT_PUBKEY`` fatal when unset, rather than defaulting
  to the development key.
* If ``/data`` must be encrypted, set ``AXE_DATA_CRYPT``, with the
  prerequisites listed in :ref:`security-data-encryption-limits`.

Hardware side
-------------

All of this is implemented, and has been run on a sacrificial board:

* Sign the ``idblock``, the MASKROM loader and U-Boot (see
  :ref:`security-loader-signing`).
* Flash the signed firmware.
* Fuse the OTP with the hash of the loader public key (see
  :ref:`security-production-otp`).
* Confirm that the BootROM refuses an unsigned loader.


.. _security-production-otp:

OTP fusing
----------

.. warning::

   Fusing is **irreversible**. A fused board only boots an ``idblock``
   signed with the U-Boot/SPL key, and only accepts a MASKROM loader signed
   with it. Losing the key or the signed loader means the board can no
   longer be reflashed through MASKROM. Try it on sacrificial hardware
   first.

With ``AXE_UBOOT_BURN_KEY_HASH = "1"``, ``u-boot-rockchip.bbappend`` passes
``--burn-key-hash`` to Rockchip's ``fit.sh``, which sets ``burn-key-hash``
in the ``/signature/key-dev`` node of the SPL device tree. On the first
boot of an image built this way, the SPL writes the hash of the public key
into the OTP and enables secure boot. From then on, the BootROM verifies
the ``idblock``, and any loader downloaded in MASKROM, against that hash.

``fit.sh`` only honours the flag when signing, so the build stops if
``AXE_UBOOT_BURN_KEY_HASH`` is set without ``AXE_UBOOT_SIGN_KEY_DIR``,
rather than producing an image that does not fuse.

**1. Prepare the key**

Generate and check the key as described in
:ref:`security-keys`, and back up ``env/keys/uboot-spl``.

**2. Build an image that fuses**

In ``kas/include/base.yaml``, enable signing and set the flag:

.. code-block:: yaml

   AXE_UBOOT_SIGN_KEY_DIR = "${TOPDIR}/../env/keys/uboot-spl"
   AXE_UBOOT_BURN_KEY_HASH = "1"

Before flashing, check that the SPL device tree in the U-Boot build
directory carries the flag:

.. code-block:: console

   $ fdtget spl/u-boot-spl.dtb /signature/key-dev burn-key-hash
   1

Back up the signed ``loader.bin`` from the deploy directory as well: it is
the loader needed to flash the board once it is fused.

**3. Flash and boot**

Flash the ``.wic`` image (see :ref:`flashing`). On the first boot, the SPL
reports:

.. code-block:: text

   RSA: Write RSA key hash successfully.

The kernel command line of this first boot still shows
``fuse.programmed=0``, since it was read before the write.

**4. Check the fused board**

From the second boot, the SPL and U-Boot report:

.. code-block:: text

   ## Verified-boot: 1
   sha256,rsa2048:dev+
   ...
   Vboot=1, SecureBoot enabled, AVB verify

and ``/proc/cmdline`` contains ``fuse.programmed=1``.

In MASKROM, an unsigned loader must now be refused:

.. code-block:: console

   $ sudo upgrade_tool DB rk3588_spl_loader_v1.15.113.bin
   Download boot failed!

After a refused download, power cycle the board before trying again:
the BootROM does not accept another download until then.
The signed ``loader.bin`` must then download normally.


.. _security-verification:

Verification
============

Boot chain
----------

* Confirm AVB verified the boot image and that initramfs was not skipped:

  .. code-block:: console

     cat /proc/cmdline

  Expect to find the following:

  .. code-block:: console

     androidboot.verifiedbootstate=green
     androidboot.veritymode=enforcing
     root=PARTUUID=...

  And ``skip_initramfs`` to be **absent** (see :ref:`uboot-initramfs-suppression` above).

  .. note::

    ``verifiedbootstate`` is the most useful single indicator. U-Boot sets it to
    ``green`` only when the vbmeta signature validated against the key in the
    device tree *and* every hash descriptor matched. ``orange`` means verification
    was skipped because the device reported itself unlocked; since
    patch :ref:`security-uboot-pubkey` is meant to make this impossible,
    treat it as that patch having stopped working rather than as a configuration
    problem. ``red`` means verification ran and failed.

    ``veritymode=enforcing`` confirms dm-verity will fail on a hash
    mismatch rather than merely logging it.

Root filesystem integrity
-------------------------

* Check device-mapper came up at all:

  .. code-block:: console

     dmesg | grep -i "device-mapper"

  Expect an ``ioctl ... initialised`` line. If this is missing, nothing below
  will work and the kernel configuration is the place to look for mistakes.

* Check ``dm-verity`` is initialised:

  .. code-block:: console

     dmesg | grep -i "device-mapper: verity"

  Which should output something similar to this:

  .. code-block:: console

     [    6.136278] device-mapper: verity: sha256 using implementation "sha256-ce"

* And check that the rootfs is correctly mounted:

  .. code-block:: console

     findmnt /

  The root mount should be a ``/dev/mapper`` device and read-only,
  something like:

  .. code-block:: console

     TARGET SOURCE             FSTYPE OPTIONS
     /      /dev/mapper/rootfs ext4   ro,relatime,seclabel

  The source must be a ``/dev/mapper`` node. 

  .. note::

   A raw ``/dev/mmcblk*`` source means the initramfs fell through to mounting
   the backing partition directly, so dm-verity is not in the path at all.
   The rootfs would still appear read-only in that case, so this check cannot
   be replaced by looking at the mount options alone.

* Confirm the mapped device is a verity target and not some other
  device-mapper type:

  .. code-block:: console

     cat /sys/block/$(basename $(readlink -f /dev/mapper/rootfs))/dm/uuid

  Expect a ``CRYPT-VERITY-`` prefix (or ``VERITY-``).

* Negative test

  It must not be possible to remount the rootfs as read-write, even with
  root access to the board:

  .. code-block:: console

    mount -o remount,rw /

  Expect something similar to:

  .. code-block:: text

    mount: /: cannot remount /dev/root read-write, is write-protected.

  This is the strongest check in this section. It fails at the *block device*
  layer, not the mount layer: a dm-verity target implements no write path, so
  the mapped device carries the read-only flag and the kernel refuses the
  remount outright. A rootfs that is merely mounted ``ro``, with a writable
  device underneath, would remount successfully here.

  A write to a protected path must be refused:

  .. code-block:: console

     echo test > /usr/bin/verity_write_probe

  Expect ``Read-only file system``. Anything else means the rootfs is
  writable and the integrity guarantee is void; remove the file if it was
  actually created.

  This check is weaker than the remount one but is closer to how a real-world
  problem tied to this would come up, e.g. a script or a daemon attempting
  to write something in ``/``. It is good to double check.

Update signing
--------------

* Sign an artifact with a different key and confirm the client rejects it
  rather than installing it. A build without ``AXE_MENDER_ARTIFACT_SIGN_KEY``
  must fail at ``do_image_voyager_updateimg``.

.. _rollback_protection:

Rollback Protection
===================

The chain of trust does not prevent the writing of a correctly signed, but
outdated image. Rollback protection is needed to prevent downgrades to less
secure versions.

Protection OTA downgrade
------------------------
The Mender update refuses to enter ``ArtifactInstall`` state if the payload of the
``.mender`` contains an image whose version is less than the one found in
``/etc/os-release`` (link to ``/usr/lib/os-release``, which is Read-Only):

.. code-block:: diff

   diff --git a/meta-axelera/recipes-mender/mender-voyager-update-module/files/mender-update b/meta-axelera/recipes-mender/mender-voyager-update-module/files/mender-update
        index 88141d3..4f785e8 100644
        --- a/meta-axelera/recipes-mender/mender-voyager-update-module/files/mender-update
        +++ b/meta-axelera/recipes-mender/mender-voyager-update-module/files/mender-update
        @@ -3,6 +3,8 @@ set -e

        STATE="$1"
        FILES="$2"
        +SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
        +VERSION_CHECK="${SCRIPT_DIR}/voyager-version-check.py"

Protection from OTA update prevention + downgrade
-------------------------------------------------
The ``vbmeta.img`` can be built with an index in its header by assigning the
desired index to ``AVB_ROLLBACK_INDEX`` variable. It is checked at boot time and
compared to the index stored in **secure storage**:

* If ``vbmeta.img`` index < stored index: boot failure
* If ``vbmeta.img`` index > stored index and ``upgrade_available=0``: stored index
  updated, boot succeeds
* If ``vbmeta.img`` index == stored index: no stored index update, boot succeeds.

If an OTA update is taking place (``upgrade_available=1``) the stored index cannot
be updated otherwise a failure of the updated image would leave the board
unbootable. The update takes place immediately after ``mender-update commit`` is
called by ``mender-commit-check.service`` systemd unit, when the board reboots to
the updated partition after ``mender-update install``.

Updating the stored index from Linux requires a Trusted Application for accessing
accessing the same secure storage backend that U-Boot and AVB read and write on.
The TA is called by ``ArtifactCommit_Leave`` Mender state script through its
client with the command

   .. code-block:: console

        security-rollback-checkpoint commit

and only updates the stored index (increasing it by 1) if the currently active
``vbmeta.img``'s header index is strictly less than the stored one.

.. _security-limitations:

Known limitations
=================

Deliberate, per the current scope
---------------------------------

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Limitation
     - Consequence
   * - OTP not fused by default
     - No hardware root of trust unless the board is fused. Until then,
       everything above is an integrity mechanism only.
   * - Development private keys in git history
     - The repository contains no secrets and must not be assumed to.
   * - Device lock state hardcoded
     - No supported unlock path; dev units need a separate U-Boot.


Inherited from Rockchip's OP-TEE
--------------------------------

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Limitation
     - Consequence
   * - OP-TEE OS is a prebuilt binary
     - It cannot be rebuilt or configured; only its TA key can be replaced,
       with ``change_puk``.
   * - TA signing key limited to RSA-2048
     - ``change_puk`` refuses other key sizes.
   * - ``rk_n`` and ``default_n`` key slots untested
     - Rockchip may still be able to sign TAs these devices accept.
   * - No PKCS#11 TA
     - PKCS#11 is unavailable; ``xtest`` is built without its PKCS#11 tests.
