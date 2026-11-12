Revision History
==================================================

`-------------------------------------------------------------`

| Author: **Annachiara Gallo <annachiara.gallo@amarulasolutions.com>**
| Date:   **December 9 2026**

**Changes**::

  - AXELERA-250 Add Rollback Protection section

| Author: **Patrick Barsanti <patrick.barsanti@amarulasolutions.com>**
| Date:   **December 15 2026**

**Changes**::

  - AXELERA-249 Document MASKROM loader signing and OTP fusing, now
    implemented and tested
  - AXELERA-252 Document the removal of GPLv3 packages from Release
    builds, and the new /data grow
  - AXELERA-255 Document tools/axe_flashing.sh, and flashing fused boards

| Author: **Sezen Tosunoglu <sezen@amarulasolutions.com>**
| Date:   **November 30 2026**

**Changes**::

  - AXELERA-272 When moving from a software release with a different partition layout
    the board must be flashed using the corresponding .wic image.

| Author: **Sezen Tosunoglu <sezen@amarulasolutions.com>**
| Date:   **November 27 2026**

**Changes**::

  - AXELERA-272 Update container documentation according to the
    changes of the environment setup and start scripts.

| Author: **Sezen Tosunoglu <sezen@amarulasolutions.com>**
| Date:   **November 27 2026**

**Changes**::

  - AXELERA-269 Add MAC address behavior; after flashing a random MAC
    address will be assigned.


| Author: **Patrick Barsanti <patrick.barsanti@amarulasolutions.com>**
| Date: **November 26 2026**

**Changes**::

  - AXELERA-248 Update security documentation to add /data partition
    encryption using dm-crypt and LUKS2 explanation


| Author: **Patrick Barsanti <patrick.barsanti@amarulasolutions.com>**
| Date: **November 12 2026**

**Changes**::

  - AXELERA-247 Update security documentation to add OP-TEE description
    and how to generate and replace the keys for it


| Author: **Annachiara Gallo <annachiara.gallo@amarulasolutions.com>**
| Date:   **November 9 2026**

**Changes**::

  - AXELERA-260 Add build variants detailing introduction and usage
    of the AXE_ENGINEERING_BUILD variable


| Author: **Patrick Barsanti <patrick.barsanti@amarulasolutions.com>**
| Date: **November 4 2026**

**Changes**::

  - AXELERA-246 Update security documentation following BSP changes
    on key handling


| Author: **Michael Trimarchi <michael@amarulasolutions.com>**
| Date: **October 29 2026**

**Changes**::

  - AXELERA-242 Update Mender installation commands for Scarthgap


| Author: **Patrick Barsanti <patrick.barsanti@amarulasolutions.com>**
| Date: **October 29 2026**

**Changes**::

  - AXELERA-246 Document U-Boot, MASKROM and SPL loader signing


| Author: **Patrick Barsanti <patrick.barsanti@amarulasolutions.com>**
| Date: **October 12 2026**

**Changes**::

  - AXELERA-239 Improve repository cloning and branch documentation
  - AXELERA-239 Update build instructions for Scarthgap and kas-container
  - AXELERA-239 Document WIC image flashing for Antelao


| Author: **Patrick Barsanti <patrick.barsanti@amarulasolutions.com>**
| Date: **September 4 2026**

**Changes**::

  - AXELERA-213 Add security documentation covering verified boot,
    root filesystem integrity and signed OTA updates
  - AXELERA-213 Add Draw.io diagram support and improve build artifact handling
  - AXELERA-213 Improve documentation dependency management using venv


| Author: **Patrick Barsanti <patrick.barsanti@amarulasolutions.com>**
| Date: **December 11 2025**

**Changes**::

  - AXELERA-171 Add instructions for updating the Metis driver using
    its Debian package and `dpkg`


| Author: **Patrick Barsanti <patrick.barsanti@amarulasolutions.com>**
| Date: **December 11 2025**

**Changes**::

  - AXELERA-170 Improve flashing documentation and add Antelao reference image


| Author: **Meena Murthy <meena.murthy@amarulasolutions.com>**
| Date: **November 28 2025**

**Changes**::

  - Update documentation with Antelao flashing information, build
    prerequisites, Ubuntu 24.04 support and general improvements


| Author: **Patrick Barsanti <patrick.barsanti@amarulasolutions.com>**
| Date: **November 12 2025**

**Changes**::

  - AXELERA-151 Add SATA benchmarking documentation and cleanup instructions


| Author: **Patrick Barsanti <patrick.barsanti@amarulasolutions.com>**
| Date: **November 7 2025**

**Changes**::

  - AXELERA-151 Add SATA benchmarking documentation and results example


| Author: **Michael Trimarchi <michael@amarulasolutions.com>**
| Date: **October 27 2025**

**Changes**::

  - AXELERA-138 Document the updated partition layout with redundant
    boot partitions and environment storage


| Author: **Meena Murthy <Meena.Murthy@amarulasolutions.com>**
| Date: **September 24 2025**

**Changes**::

  - AXELERA-117 Update documentation with stress-ng results


| Author: **Meena Murthy <Meena.Murthy@amarulasolutions.com>**
| Date: **September 04 2025**

**Changes**::

  - AXELERA-104 Create mender documentation in axelera-doc


| Author: **Michael Trimarchi <michael@amarulasolutions.com>**
| Date: **May 30 2025**
| Release v1.1.0-rc1 Axelera Yocto

**Changes**::

  - AXELERA-59	Add NetworkManager and `nmcli`
  - AXELERA-60	Documentation: how to set a static IP address
  - AXELERA-61	Add password to root user, make passwords somewhat secure
  - AXELERA-62	Documentation: how to change password
  - AXELERA-63	Add wireguard
  - AXELERA-64	Add `tar`
  - AXELERA-65	Add Axelera container data persistence
  - AXELERA-66	Documentation: how to change SSH config
  - AXELERA-68	Upgrade Metis driver

| Author: **Michael Trimarchi <michael@amarulasolutions.com>**
| Date: **Mar 13 2025**
| Release v1.0.0 Axelera Yocto

**Changes**::

  First release of Yocto Kirkstone Antelao release. Provide all the basic features


| Author: **Adam Duskett <Adam.Duskett@amarulasolutions.com>**
| Date: **Fri Aug 30**

**Changes**::

  - Split into multiple files.
  - Rework Revision history page formatting.
  - Add more thorough prerequisites documentation.


`---------------------------------`

| Author: **Jagan Teki <jagan@amarulasolutions.com>**
| Date: **Thu Aug 1**

**Changes**::

  Initial Documentation
