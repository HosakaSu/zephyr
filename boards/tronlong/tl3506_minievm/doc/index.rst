.. SPDX-FileCopyrightText: Copyright The Zephyr Project Contributors
.. SPDX-License-Identifier: Apache-2.0

.. zephyr:board:: tl3506_minievm

Overview
********

The `Tronlong TL3506-MiniEVM <https://www.tronlong.com/productinfo173.html>`_
uses a SOM-TL3506 module with a Rockchip RK3506J. Zephyr runs on the
three Cortex-A7 cores in SMP mode or on the Cortex-M0.

Hardware
********

The tested board has 256 MiB of DDR3, 256 MiB of SPI NAND and a
microSD slot. The A7 console uses UART0 at 115200 baud, 8 data bits,
no parity and one stop bit.

Supported Features
==================

.. zephyr:board-supported-hw::

Programming and Debugging
*************************

.. zephyr:board-supported-runners::

Cortex-A7
=========

The vendor firmware initializes DDR, clocks and pin multiplexing.
OP-TEE provides PSCI over SMC to start the two secondary cores.
Zephyr uses 3040 KiB of DDR from 0x00108000 up to, but excluding,
0x00400000. This leaves the low memory used by OP-TEE and the boot
data intact. Zephyr takes over all three A7 cores from U-Boot.

.. zephyr-app-commands::
   :zephyr-app: samples/hello_world
   :board: tl3506_minievm/rk3506/a7/smp
   :goals: build

Booting the A7 cores from microSD
---------------------------------

Use U-Boot's mkimage to wrap the binary as an uncompressed Arm kernel.
The load address is fixed, but the entry point depends on the build.

.. code-block:: console

   $ entry=$(LC_ALL=C readelf -h build/zephyr/zephyr.elf | awk '/Entry point address/ {print $NF}')
   $ mkimage -A arm -O linux -T kernel -C none -a 0x00108000 -e "$entry" \
       -d build/zephyr/zephyr.bin zephyr.uImage

Use a dedicated test card. The vendor firmware may rewrite the backup
GPT when probing the card. Copy zephyr.uImage to the root of the first
ext4 partition on the microSD card. Interrupt the vendor U-Boot with
Ctrl+C during reset.
Check that the boot firmware has provided a valid device tree at
``fdt_addr_r`` (0x00063000 on the tested firmware). U-Boot needs this
tree for its handoff. Zephyr uses its own compiled devicetree.

.. code-block:: console

   => mmc list
   => ext4load mmc 0:1 0x02000000 /zephyr.uImage
   => bootm 0x02000000 - 0x00063000

On the tested U-Boot 2017.09, the card may need a second probe.
If the voltage selection fails, run ``mmc dev 1`` and retry the load
on ``0:1``. Only run ``bootm`` after a successful load. The vendor
``go`` command forces Thumb state and cannot enter this Arm image.

Booting the A7 cores from SPI NAND
----------------------------------

The vendor U-Boot can also load a Rockchip FIT from the boot partition
with ``boot_fit``. Use the board's firmware packaging tools and retain
the FDT and resource images required by U-Boot. Set the uncompressed
Arm Linux kernel subimage to zephyr.bin with the same load address
and ELF entry point as above. Replacing the boot partition requires
a working recovery method and a copy of the original boot image.

The default build prints messages similar to the following:

.. code-block:: console

   *** Booting Zephyr OS build ... ***
   Secondary CPU core 1 (MPID:0xf01) is up
   Secondary CPU core 2 (MPID:0xf02) is up
   Hello World! tl3506_minievm/rk3506/a7/smp

There is no Zephyr flash runner. Storage access in these examples
is provided by U-Boot. The eMMC variant has not been tested.

Cortex-M0
=========

The Cortex-M0 can run Zephyr while Linux runs on all three Cortex-A7
cores. The tested Linux firmware supplies a 187.5 MHz core clock. SysTick
uses this clock. The M0 has 32 NVIC interrupt inputs with two priority
bits and no vector table offset register.

.. zephyr-app-commands::
   :zephyr-app: samples/hello_world
   :board: tl3506_minievm/rk3506/m0
   :goals: build

The M0 requires a separate firmware loader on the application processor.
With the M0 held in reset, the loader must copy zephyr.bin to the 32 KiB
of system SRAM starting at 0xfff84000, then request the Rockchip firmware
to map those banks to address zero for the M0. Enable the M0 clock and
release reset only after the vector table is in place. The tested firmware
keeps the SRAM mapped to the M0 after a core reset. Reboot the board before
loading a different image.

The default console writes to ``ram_console_buf`` in M0 memory. UART0
belongs to Linux and the UART4 pins used by the vendor MCU example are
assigned to the display on the tested board. To observe output, inspect
the buffer from the M0 side or forward it to Linux from an application.
