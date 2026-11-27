Axelera container usage
=======================

Prerequisites
-------------

Please note all of the following commands must be
ran through a shell inside the board. The board MUST be
connected to the internet, as some components are fetched while compiling
`gst-operators`.

The easiest way to do this is to connect the board to your router through an
Ethernet cable.

Container setup
---------------

The setup script has to be executed on first boot, after flashing the board.

Head to the correct home directory, where you will find both scripts used to run
the container. This depends on which board you are using.

* Antelao::

    cd /home/antelao

* Firefly::

    cd /home/firefly

Run the setup script, passing the SDK version to install::

    ./setup_axelera_environment.sh <SDK-version>

Note that this will take a long time, because it has to download about 6GB.

Starting the container
----------------------

For all usage of the container it will be sufficient to use Axelera's python script,
which can also be found at `/home/firefly/` or `/home/antelao`:

Start the container with::

    ./start_axelera.py start --container-name <container-name> --version <SDK-version>

The container name is chosen by the user. The SDK version must match the
version passed to ``setup_axelera_environment.sh``.

The startup script checks that Docker and its daemon are available and that
the requested SDK image is present locally. It then configures the container,
including the required device and library access, host networking, shared
directory and display access where applicable.

When a new container is created, the script starts an interactive shell in
the Voyager SDK directory and activates the Python virtual environment.

First-time container initialization
-----------------------------------

When a new container is created, initialize the SDK libraries and operators
once. From the shell inside the container, run::

    make clobber-libs && make operators

This operation downloads and builds the required components. An internet
connection is required inside the container. It may take several minutes;
do not interrupt the process.

This initialization is required only when creating a new container. It does
not need to be repeated when restarting or re-entering that container.

Re-entering an existing container
---------------------------------

The startup script checks whether a container with the specified name already
exists:

* If the container is running, the script attaches to it.
* If the container has stopped, the script starts it again and attaches to it.

Use the same container name to retain the existing container state and data
between sessions. To create a separate container, specify a different name.

Additional options
------------------

The startup script supports the following options:

* ``--detach``: starts the container in detached mode. This is primarily
  intended for testing.
* ``--verbose`` or ``-v``: enables verbose output.
* ``--help`` or ``-h``: displays usage information.

Shared directory
----------------

There is a shared directory between the container and the host machine, to allow simple file sharing and data persistence.

This directory is contained in the home directory of the user for the specific board:

.. list-table:: Shared directories
   :widths: 25 50 50
   :header-rows: 1

   * - Board name
     - Host machine dir
     - Container dir
   * - antelao
     - /home/antelao/shared
     - /home/ubuntu/shared
   * - firefly
     - /home/firefly/shared
     - /home/ubuntu/shared

Inference test
--------------

The following procedure verifies SDK functionality by deploying a network and
running inference on the accelerator.

Run all commands from the Voyager SDK directory, with the Python virtual
environment activated. When using the container, the startup script opens a
shell in this directory and activates the environment automatically.

Download test media
~~~~~~~~~~~~~~~~~~~

Create a directory for the test videos::

    mkdir -p media

Download the test videos::

    curl -# "https://media.axelera.ai/artifacts/test_videos/h265/traffic1_480p.mp4" -o "media/traffic1_480p.mp4"
    curl -# "https://media.axelera.ai/artifacts/test_videos/h265/traffic1_720p.mp4" -o "media/traffic1_720p.mp4"
    curl -# "https://media.axelera.ai/artifacts/test_videos/h265/traffic1_1080p.mp4" -o "media/traffic1_1080p.mp4"

    curl -# "https://media.axelera.ai/artifacts/test_videos/h265/traffic2_480p.mp4" -o "media/traffic2_480p.mp4"
    curl -# "https://media.axelera.ai/artifacts/test_videos/h265/traffic2_720p.mp4" -o "media/traffic2_720p.mp4"
    curl -# "https://media.axelera.ai/artifacts/test_videos/h265/traffic2_1080p.mp4" -o "media/traffic2_1080p.mp4"

    curl -# "https://media.axelera.ai/artifacts/test_videos/h265/traffic3_480p.mp4" -o "media/traffic3_480p.mp4"
    curl -# "https://media.axelera.ai/artifacts/test_videos/h265/traffic3_720p.mp4" -o "media/traffic3_720p.mp4"
    curl -# "https://media.axelera.ai/artifacts/test_videos/h265/traffic3_1080p.mp4" -o "media/traffic3_1080p.mp4"

    curl -# "https://media.axelera.ai/artifacts/test_videos/h265/traffic4_480p.mp4" -o "media/traffic4_480p.mp4"
    curl -# "https://media.axelera.ai/artifacts/test_videos/h265/traffic4_720p.mp4" -o "media/traffic4_720p.mp4"
    curl -# "https://media.axelera.ai/artifacts/test_videos/h265/traffic4_1080p.mp4" -o "media/traffic4_1080p.mp4"

    curl -# "https://media.axelera.ai/artifacts/test_videos/h265/intersection_road.mp4" -o "media/intersection_road.mp4"
    curl -# "https://media.axelera.ai/artifacts/test_videos/h265/knife.mp4" -o "media/knife.mp4"
    curl -# "https://media.axelera.ai/artifacts/test_videos/h265/gun.mp4" -o "media/gun.mp4"
    curl -# "https://media.axelera.ai/artifacts/test_videos/h265/dancing.mp4" -o "media/dancing.mp4"

Deploy the SqueezeNet network
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Deploy the SqueezeNet network::

    ./deploy.py squeezenet1.0-imagenet

The deployment process compiles the network and prepares it for inference on
the accelerator.

Run inference
~~~~~~~~~~~~~

Run inference passing the network YAML and a source (one of the downloaded videos)::

    ./inference.py squeezenet1.0-imagenet media/traffic1_480p.mp4

Any of the other downloaded videos can also be used as input.
