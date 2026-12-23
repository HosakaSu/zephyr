.. SPDX-FileCopyrightText: Copyright The Zephyr Project Contributors
.. SPDX-License-Identifier: Apache-2.0

.. zephyr:board:: tl3562_minievm

Overview
********

The Tronlong TL3562-MiniEVM uses a Rockchip RK3562 with four Arm Cortex-A53 cores.
Zephyr runs on the boot CPU in AArch64 non-secure mode. The boot firmware initializes
DRAM and configures the UART0 clock and pin multiplexing.

Supported Features
******************

.. zephyr:board-supported-hw::

Programming and Debugging
*************************

.. zephyr:board-supported-runners::

Build the :zephyr:code-sample:`hello_world` sample:

.. zephyr-app-commands::
   :zephyr-app: samples/hello_world
   :board: tl3562_minievm/rk3562
   :goals: build

Boot from U-Boot
================

Connect the USB debug port (CON4) to the host. Open UART0 at 115200 baud, 8 data bits,
no parity, 1 stop bit and no flow control.

On the host, record the size and CRC32 of the raw image. The following command prints
both values in hexadecimal:

.. code-block:: shell

   python3 - <<'PY'
   import pathlib
   import zlib

   image = pathlib.Path("build/zephyr/zephyr.bin").read_bytes()
   print(hex(len(image)), f"{zlib.crc32(image):08x}")
   PY

While Linux is running on the board, copy the image to
``/root/zephyr-a53-tmp/tl3562-hello.bin`` on the eMMC root filesystem and run ``sync``.
Reboot the board. On the tested firmware the boot delay is zero, so start pressing
:kbd:`Ctrl+C` repeatedly as soon as the U-Boot banner appears. Stop at the ``=>`` prompt.

Check that the 2 MiB range starting at ``0x04080000`` is free in the memory map:

.. code-block:: console

   => sysmem_dump

The tested eMMC layout uses an ext4 root filesystem on device 0, partition 6.
Adjust the device, partition and file path to match your installation. You can also
load the image from a microSD card.

.. code-block:: console

   => load mmc 0:6 0x04080000 /root/zephyr-a53-tmp/tl3562-hello.bin

After a successful load, verify the size and CRC32 in RAM:

.. code-block:: console

   => echo ${filesize}
   => crc32 0x04080000 ${filesize}

Start Zephyr only if both values match the host results:

.. code-block:: console

   => go 0x04080000

Expected console output:

.. code-block:: console

   Hello World! tl3562_minievm/rk3562

Zephyr takes over the boot CPU. Reset the board to return to U-Boot.
