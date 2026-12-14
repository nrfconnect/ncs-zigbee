.. _release_notes_next:

Release notes for |addon| vX.Y.Z - TBD
######################################

The following release is :ref:`supported <nrf:software_maturity>`.

* Added:

  * The ``zboss_traces_uart``, ``zboss_traces_usb``, and ``zboss_traces_usb_composite`` snippets for collecting binary ZBOSS traces over UART or USB when debugging support cases.
    See :ref:`ug_zigbee_configuring_zboss_traces_snippets`.

* Fixed:

  * Green Power proxy on the nRF5340 SoC no longer goes silent on the network when the device originates a GPDF (for example, as TempMaster after a GPD Channel Request).
