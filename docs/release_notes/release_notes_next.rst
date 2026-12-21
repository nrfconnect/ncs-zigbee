.. _release_notes_next:

Release notes for |addon| vX.Y.Z - TBD
######################################

The following release is :ref:`supported <nrf:software_maturity>`.

* Added:

  * The ``zboss_traces_uart``, ``zboss_traces_usb``, and ``zboss_traces_usb_composite`` snippets for collecting binary ZBOSS traces over UART or USB when debugging support cases.
    See :ref:`ug_zigbee_configuring_zboss_traces_snippets`.
  * The :ref:`zigbee_memory_optimization` guide and the ``thread_stack_analyzer`` and ``thread_stack_shell`` snippets for measuring thread stack usage during development.

* Updated:

  * Moved sample partition layout DTSI files from :file:`dts/` to :file:`dts/zigbee/`.
    Board overlays must include them with the ``zigbee/`` devicetree prefix (for example ``#include <zigbee/nrf52840_partitions.dtsi>``).
    See :ref:`migration_partition_dtsi` for the required update steps.

* Fixed:
  * Green Power proxy on the nRF5340 SoC no longer goes silent on the network when the device originates a GPDF (for example, as TempMaster after a GPD Channel Request).
  * Handling of ``ZB_BDB_SIGNAL_DEVICE_FIRST_START`` in the default signal handler so factory-new devices retry steering and Touchlink targets open their window.
  * Touchlink target timeout and start-failure handling in ZBOSS BDB so factory-new routers restore their factory-new state instead of asserting on the next commissioning attempt.
  * Touchlink target commissioning in the Zigbee application utilities so network steering does not start while a target window is pending or open.
  * Touchlink target channel selection in the Zigbee application utilities by temporarily adding Zigbee Light Link (ZLL) primary channels to the APS channel mask during the target window.
    This works around a ZBOSS 5 issue that triggers a radio assertion when no ZLL primary channel is configured (see :ref:`known_issues`, KRKNWK-22862).