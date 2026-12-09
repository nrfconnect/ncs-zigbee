.. _release_notes_next:

Release notes for |addon| vX.Y.Z
#################################

This release has :ref:`supported <nrf:software_maturity>` maturity status.

* Fixed:

  * Handling of ``ZB_BDB_SIGNAL_DEVICE_FIRST_START`` in the default signal handler so factory-new devices retry steering and Touchlink targets open their window.
  * Touchlink target timeout and start-failure handling in ZBOSS BDB so factory-new routers restore their factory-new state instead of asserting on the next commissioning attempt.
  * Touchlink target commissioning in the Zigbee application utilities so network steering does not start while a target window is pending or open.
  * Touchlink target channel selection in the Zigbee application utilities by temporarily adding Zigbee Light Link (ZLL) primary channels to the APS channel mask during the target window.
    This works around a ZBOSS 5 issue that triggers a radio assertion when no ZLL primary channel is configured (see :ref:`known_issues`, KRKNWK-22862).
