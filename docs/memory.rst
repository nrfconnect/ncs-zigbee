.. _zigbee_memory:

Memory requirements
###################

.. contents::
   :local:
   :depth: 2

This page provides information about the amount of flash memory and RAM that is required by the :ref:`zigbee_samples`.
Use it to check if your application has enough space for a given configuration.
Values are provided for :ref:`ZBOSS libraries <zigbee_zboss>`.

To measure thread stack usage and adjust stack Kconfig options for your product, see :ref:`zigbee_memory_optimization`.

Samples were built using the available :ref:`zigbee_zboss`.
Unless stated otherwise, the default :file:`prj.conf` was used.

Memory layout in DTS
********************

The :ref:`zigbee_samples` define flash partitions in Devicetree (DTS).
The |addon| ships ready-made partition files under :file:`dts/` in the |addon| repository.
Use them as-is, or copy and adjust them for your board.

Each layout starts with a base :file:`.dtsi` file for your SoC.
To use MCUboot or FOTA together, include a matching :file:`.dtsi` file after the base file.
Some :file:`.dtsi` files apply to any board with a given SoC.
Others apply only to a specific development kit (DK).

Every base layout reserves the end of internal flash for:

* ``storage_partition`` - Zephyr settings storage
* ``zboss_nvram`` - ZBOSS non-volatile data
* ``zboss-product-config`` - ZBOSS product configuration

The nRF52840 Dongle layout reserves a further 128 KB at the top of flash for the factory-programmed Nordic Open USB DFU bootloader, which shrinks ``slot0_partition`` accordingly.
Keep that region free in derived layouts: writing to it erases the bootloader settings, after which the bootloader rejects the application and stays in DFU mode.

The nRF54LM20 Dongle layout preserves the MCUboot and secondary image partitions defined by the board.
It resizes ``slot0_partition`` and reserves space for Zephyr settings, ZBOSS non-volatile data, and ZBOSS product configuration.

The following table lists the available files, which targets they cover, and when to use each variant:

.. list-table:: DTS partition layout variants
   :header-rows: 1

   * - Variant
     - Path
     - Targets
     - When to use

   * - Base
     - :file:`dts/zigbee/<soc>_partitions.dtsi`
     - | nRF52833 (SoC)
       | nRF52840 (SoC)
       | nRF52840 Dongle (DK only)
       | nRF5340 application and network cores (SoC)
       | nRF54L05 (SoC)
       | nRF54L10 (SoC)
       | nRF54LC10A (SoC)
       | nRF54L15 (SoC)
       | nRF54LM20 (SoC)
     - Required starting point for any Zigbee application.

   * - Board-specific base
     - :file:`dts/zigbee/nrf54lm20dongle_partitions.dtsi`
     - nRF54LM20 Dongle (board only)
     - Required for Zigbee applications built for the ``nrf54lm20dongle/nrf54lm20b/cpuapp`` board target.

   * - MCUboot (USB transport)
     - :file:`dts/zigbee/mcuboot_usb_transport/<soc>_partitions.dtsi`
     - | nRF52833 (SoC)
       | nRF52840 (SoC)
       | nRF5340 application core (SoC)
       | nRF54LM20 (SoC)
     - Adds ``boot_partition`` (MCUboot) and resizes ``slot0_partition`` to fit.
       Use with sysbuild when the bootloader is updated over USB.

   * - External flash (FOTA)
     - :file:`dts/zigbee/ext_flash/<board>_partitions.dtsi`
     - | nRF52833 DK (DK only)
       | nRF52840 DK (DK only)
       | nRF5340 DK (DK only)
       | nRF54L10 DK (DK only)
       | nRF54L15 DK (DK only)
       | nRF54LM20 DK (DK only)
     - Keeps the primary image on internal flash and places the secondary upgrade slot (``slot1_partition``) on external SPI NOR.
       Adds ``boot_partition`` (MCUboot) and resizes ``slot0_partition`` to fit.
       On the nRF5340 DK, external flash can also hold ``image-3``.
       Used with the ``zigbee_fota`` snippet.

   * - Internal RRAM dual-slot (FOTA)
     - :file:`dts/zigbee/fota_internal/<board>_partitions.dtsi`
     - | nRF54LC10 DK (DK only)
     - MCUboot plus ``slot0_partition`` and ``slot1_partition`` in internal RRAM.
       Selected through the ``zigbee_fota`` snippet on this board (no external flash on the DK).

To add an overlay file to your application, add an ``#include`` line to :file:`app.overlay` or to a board overlay in :file:`boards/`.
Always include the base :file:`.dtsi` first, then any optional overlay.

See an example for the nRF54LM20 DK with external-flash FOTA in the :file:`boards/nrf54lm20dk_nrf54lm20a_cpuapp.overlay` file:

.. code-block:: dts

   #include <zigbee/nrf54lm20_cpuapp_partitions.dtsi>
   #include <zigbee/ext_flash/nrf54lm20dk_cpuapp_partitions.dtsi>

On the nRF54LC10 DK:

.. code-block:: dts

   #include <zigbee/nrf54lc10_cpuapp_partitions.dtsi>
   #include <zigbee/fota_internal/nrf54lc10dk_cpuapp_partitions.dtsi>

RAM and flash memory requirements
*********************************

RAM and flash memory requirement values differ depending on the programmed sample.

The following tables and bar charts list memory requirement values for Zigbee samples.

Memory layout is taken from the DTS files used by each sample variant, while memory usage is taken from the build output.

Values are provided in kilobytes (KB).
Unsupported sample variants are omitted from each board view.
``--`` indicates that a partition is not used by the sample configuration.

Table columns are grouped by internal NVM, external NVM (when used), and RAM.
Application, MCUboot, upgrade slot, and RAM cells show used and free space separated by ``/``.
Other NVM columns list the reserved partition size for that region.

.. tabs::

   .. group-tab:: Charts

      .. tabs::

         ..
            .. group-tab:: nRF52833

               Memory requirements for samples running on the :ref:`nRF52833 DK <nrf:app_boards>` (:doc:`nrf52833dk <zephyr:boards/nordic/nrf52833dk/doc/index>`).

               .. memory-board::
                  :board: nrf52833

         .. group-tab:: nRF52840

            Memory requirements for samples running on the :ref:`nRF52840 DK <nrf:app_boards>` (:doc:`nrf52840dk <zephyr:boards/nordic/nrf52840dk/doc/index>`).

            .. memory-board::
               :board: nrf52840

         .. group-tab:: nRF52840 Dongle

            Memory requirements for samples running on the :ref:`nRF52840 Dongle DK <nrf:app_boards>`  (:doc:`nrf52840dongle <zephyr:boards/nordic/nrf52840dongle/doc/index>`).

            .. memory-board::
               :board: nrf52840_dongle

         .. group-tab:: nRF5340

            Memory requirements for samples running on the :ref:`nRF5340 DK <nrf:app_boards>` (:doc:`nrf5340dk <zephyr:boards/nordic/nrf5340dk/doc/index>`).

            .. memory-board::
               :board: nrf5340

         ..
            .. group-tab:: nRF54L05

               Memory requirements for samples running on the :ref:`nRF54L05 emulation on the nRF54L15 DK <nrf:app_boards>` (:doc:`nrf54l15dk <zephyr:boards/nordic/nrf54l15dk/doc/index>`).

               .. memory-board::
                  :board: nrf54l05

         .. group-tab:: nRF54L10

            Memory requirements for samples running on the :ref:`nRF54L10 emulation on the nRF54L15 DK <nrf:app_boards>` (:doc:`nrf54l15dk <zephyr:boards/nordic/nrf54l15dk/doc/index>`).

            .. memory-board::
               :board: nrf54l10

         .. group-tab:: nRF54LC10

            Memory requirements for samples running on the :ref:`nRF54LC10 DK <nrf:app_boards>` (:doc:`nrf54lc10dk <zephyr:boards/nordic/nrf54lc10dk/doc/index>`).

            .. memory-board::
               :board: nrf54lc10

         .. group-tab:: nRF54L15

            Memory requirements for samples running on the :ref:`nRF54L15 DK <nrf:app_boards>` (:doc:`nrf54l15dk <zephyr:boards/nordic/nrf54l15dk/doc/index>`).

            .. memory-board::
               :board: nrf54l15

         .. group-tab:: nRF54LM20

            Memory requirements for samples running on the :ref:`nRF54LM20 DK <nrf:app_boards>` (:doc:`nrf54lm20dk <zephyr:boards/nordic/nrf54lm20dk/doc/index>`) with the ``nrf54lm20dk/nrf54lm20a/cpuapp`` or ``nrf54lm20dk/nrf54lm20b/cpuapp`` board targets.

            .. memory-board::
               :board: nrf54lm20

         .. group-tab:: nRF54LM20 Dongle

            Memory requirements for samples running on the nRF54LM20 Dongle with the ``nrf54lm20dongle/nrf54lm20b/cpuapp`` board target.

            .. memory-board::
               :board: nrf54lm20_dongle

   .. group-tab:: Tables

      .. tabs::

         ..
            .. group-tab:: nRF52833

               The following table lists memory requirements for samples running on the :ref:`nRF52833 DK <nrf:app_boards>` (:doc:`nrf52833dk <zephyr:boards/nordic/nrf52833dk/doc/index>`).

               .. memory-table::
                  :board: nrf52833

         .. group-tab:: nRF52840

            The following table lists memory requirements for samples running on the :ref:`nRF52840 DK <nrf:app_boards>` (:doc:`nrf52840dk <zephyr:boards/nordic/nrf52840dk/doc/index>`).

            .. memory-table::
               :board: nrf52840

         .. group-tab:: nRF52840 Dongle

            The following table lists memory requirements for samples running on the :ref:`nRF52840 Dongle DK <nrf:app_boards>`  (:doc:`nrf52840dongle <zephyr:boards/nordic/nrf52840dongle/doc/index>`).

            .. memory-table::
               :board: nrf52840_dongle

         .. group-tab:: nRF5340

            The following table lists memory requirements for samples running on the :ref:`nRF5340 DK <nrf:app_boards>` (:doc:`nrf5340dk <zephyr:boards/nordic/nrf5340dk/doc/index>`).

            .. memory-table::
               :board: nrf5340

         ..
            .. group-tab:: nRF54L05

               The following table lists memory requirements for samples running on the :ref:`nRF54L05 emulation on the nRF54L15 DK <nrf:app_boards>` (:doc:`nrf54l15dk <zephyr:boards/nordic/nrf54l15dk/doc/index>`).

               .. memory-table::
                  :board: nrf54l05

         .. group-tab:: nRF54L10

            The following table lists memory requirements for samples running on the :ref:`nRF54L10 emulation on the nRF54L15 DK <nrf:app_boards>` (:doc:`nrf54l15dk <zephyr:boards/nordic/nrf54l15dk/doc/index>`).

            .. memory-table::
               :board: nrf54l10

         .. group-tab:: nRF54LC10

            The following table lists memory requirements for samples running on the :ref:`nRF54LC10 DK <nrf:app_boards>` (:doc:`nrf54lc10dk <zephyr:boards/nordic/nrf54lc10dk/doc/index>`).

            .. memory-table::
               :board: nrf54lc10

         .. group-tab:: nRF54L15

            The following table lists memory requirements for samples running on the :ref:`nRF54L15 DK <nrf:app_boards>` (:doc:`nrf54l15dk <zephyr:boards/nordic/nrf54l15dk/doc/index>`).

            .. memory-table::
               :board: nrf54l15

         .. group-tab:: nRF54LM20

            The following table lists memory requirements for samples running on the :ref:`nRF54LM20 DK <nrf:app_boards>` (:doc:`nrf54lm20dk <zephyr:boards/nordic/nrf54lm20dk/doc/index>`) with the ``nrf54lm20dk/nrf54lm20a/cpuapp`` or ``nrf54lm20dk/nrf54lm20b/cpuapp`` board targets.

            .. memory-table::
               :board: nrf54lm20

         .. group-tab:: nRF54LM20 Dongle

            The following table lists memory requirements for samples running on the nRF54LM20 Dongle with the ``nrf54lm20dongle/nrf54lm20b/cpuapp`` board target.

            .. memory-table::
               :board: nrf54lm20_dongle

.. toctree::
   :maxdepth: 1
   :caption: Guides

   Optimizing stack usage <memory_optimization>
