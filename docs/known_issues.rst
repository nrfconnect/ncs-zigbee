.. _known_issues:

Known issues
############

.. contents::
   :local:
   :depth: 3

Known issues listed on this page *and* tagged with the :ref:`latest release version <release_notes>` are valid for the current state of development.
Use the drop-down filter to see known issues for previous releases and check if they are still valid.

A known issue can list one or both of the following entries:

* **Affected platforms:**

  If a known issue does not have any specific platforms listed, it is valid for all hardware platforms.

* **Workaround:**

  Some known issues have a workaround.
  Sometimes, they are discovered later and added over time.

.. version-filter::
  :default: v2-0-0
  :container: dl/dt
  :tags: [("wontfix", "Won't fix")]

.. page-filter::
  :name: issues

  wontfix    Won't fix

List of known issues
********************

.. rst-class:: v2-0-0

KRKNWK-22862: Touchlink commissioning and factory-new steering failures on ZBOSS 5
  On ZBOSS 5, failed ``ZB_BDB_SIGNAL_DEVICE_FIRST_START`` handling prevents factory-new routers and end devices from retrying steering or opening a Touchlink target window, and restarts rejoin even on ``RET_INTERRUPTED``.
  In addition, single-channel mode keeps the default BDB secondary channel mask, and pressing the Touchlink button in the :ref:`zigbee_light_switch_sample` while Touchlink is running can loop or restart rejoin.
  Starting a Touchlink target window without any Zigbee Light Link (ZLL) primary channel (11, 15, 20, or 25) in the APS channel mask (for example, in single-channel mode when another channel is configured) can also select an invalid radio channel, triggering an IEEE 802.15.4 radio assertion and resetting the device.

  **Workaround:** For the Touchlink target channel assertion, include the ZLL primary channels in the APS channel mask with :c:func:`zb_set_channel_mask` before starting the Touchlink target window, and restore the configured mask when the window finishes.
  Applications that use :c:func:`zigbee_touchlink_target_signal_handler` in the Zigbee application utilities apply this workaround automatically.

.. rst-class:: v2-0-0

KRKNWK-22663: NCP connectivity firmware is not supported
  The :ref:`NCP sample <zigbee_ncp_sample>` cannot be built in the current |addon| release because the precompiled NCP development libraries (``libncp-dev*.a``) are not shipped.
  Attempting to build the sample fails at CMake configuration with an explicit error.
  The :ref:`ZBOSS NCP Host <ug_zigbee_tools_ncp_host>` package is also not included in this release.

  Restoring NCP connectivity firmware and the host package is planned for a future add-on release (without a confirmed timeline).

.. rst-class:: v1-4-1 v1-4-0 v1-3-0 v1-2-1 v1-2-0 v1-1-0 v1-0-0

KRKNWK-22975: Device resets on join deny when a BDB secondary channel set is configured
  A factory-new router or end device that sets both a primary and a secondary BDB channel set (for example with ``zb_set_bdb_primary_channel_set()`` and ``zb_set_bdb_secondary_channel_set()``) can reset with a ZBOSS fatal error when the coordinator denies MAC association (Association Response status 0x02, PAN Access Denied).
  The same coordinator behavior does not cause a reset if only the primary channel set is configured and the secondary set is left unset.

  **Workaround:** In :file:`lib/zboss/src/commissioning/bdb/zdo_commissioning_bdb.c`, at the start of :c:func:`bdb_network_steering_start_scan`, reuse the buffer before getting the network discovery request parameters.
  Replace the line that declares ``req`` and calls ``ZB_BUF_GET_PARAM`` in one step with:

  .. code-block:: c

     zb_nlme_network_discovery_request_t *req;

     zb_buf_reuse(param);
     req = ZB_BUF_GET_PARAM(param, zb_nlme_network_discovery_request_t);

.. rst-class:: v2-0-0 v1-4-0

KRKNWK-22891: Green Power proxy crashes when sending a GPDF to a bidirectional Green Power Device
  On routers and coordinators with Zigbee Green Power enabled (``CONFIG_ZIGBEE_GP_PB``), the device asserts in the nRF 802.15.4 Radio Driver the first time it transmits a GPDF to a Green Power Device.
  This happens, for example, when the device acts as a TempMaster and answers a GPD Channel Request with a Channel Configuration, or sends a Commissioning Reply to a bidirectional Green Power Device.
  The add-on transceiver schedules the frame with :c:func:`nrf_802154_transmit_raw_at` without setting the ``channel`` field of the metadata, so the driver attempts to transmit on channel 0.
  After the assertion, the device stops responding on the network.

  **Workaround:** In the :file:`subsys/osif/zb_nrf_transceiver.c` file, set the transmission channel in the ``ZB_MAC_TX_WAIT_ZGP`` case of the :c:func:`zb_trans_transmit` function:

  .. code-block:: c

     nrf_802154_transmit_at_metadata_t at_metadata = {
             .frame_props = {
                     .is_secured = false,
                     .dynamic_data_is_set = false,
             },
             .cca = false,
             .channel = current_channel,
     };

  The change is in the add-on sources only, so you do not need to update the precompiled ZBOSS libraries.
  Rebuild your application to apply it.

.. rst-class:: v2-0-0 v1-4-1 v1-4-0

KRKNWK-22972: Green Power proxy stops responding on the nRF5340 SoC after originating a GPDF
  On the nRF5340 SoC, if you enable Zigbee Green Power (``CONFIG_ZIGBEE_GP_PB``) on a router or coordinator, the device can stop participating in the Zigbee network.
  This happens the first time the device must transmit a Green Power Data Frame (GPDF) itself while using the serialized 802.15.4 driver on the application core (with the radio on the network core).
  The device transmits GPDFs when it acts as a TempMaster, for example, when it answers a GPD Channel Request with a Channel Configuration maintenance frame.
  Only the first transmission in the GPDF burst might reach the air.
  The follow-up retransmissions are issued from the transmit-complete callback while the Spinel IPC path to the network core is still busy.
  As a result, the serialization layer times out and the application core faults, so the device no longer acknowledges or relays Zigbee traffic.

  **Affected platforms:** Application core of the nRF5340 SoC with serialized 802.15.4 (``CONFIG_NRF_802154_SER_HOST``).

  **Workaround:** Cherry-pick and apply commit with the fix from ``main`` (commit hash: ``97ccec75440095eb1f3372aebb72e9735c7a6076``).

.. rst-class:: v1-4-1 v1-4-0 v1-3-0 v1-2-1 v1-2-0 v1-1-0 v1-0-0

NCSIDB-1980: NCP UART link stops responding to the host after a long ZBOSS stall
  The :ref:`NCP <zigbee_ncp_sample>` link can enter a permanent TX error state if the ZBOSS thread is blocked for more than 700 ms (the link-layer send timeout) during a transmission to the host.
  A typical cause of such a stall is NVRAM page migration.
  The issue is more likely on nRF52 Series devices, where erasing flash pages during the migration takes the longest.
  The fix included in the |addon| v1.4.1 only ignores late UART send-complete events, so the link can still enter the TX error state after a send timeout.

  **Workaround:** Use one of the following options:

  * Reset the NCP from the host when the link stops responding.
  * Modify the NCP UART transport so that each pending UART send-complete event is delivered on the ZBOSS thread immediately before the link-layer poll, at most once per send operation.

.. rst-class:: v2-0-0 v1-4-0 v1-3-0 v1-2-1

KRKNWK-22790: Trust Center cannot join more than about 20 devices
  On a coordinator or Trust Center, the APS link key-pair table can fill with duplicate records when a joined device sends APS-secured traffic the TC cannot decrypt.
  Further joins then fail during TCLK authorization.
  The table can remain full after a reset until NVRAM is erased.

  **Workaround:** Erase ZBOSS NVRAM on the affected coordinator and form the network again.

.. rst-class:: v1-4-0 v1-3-0 v1-2-1 v1-2-0 v1-1-0 v1-0-0

KRKNWK-22734: Increased power consumption when using precompiled ZBOSS libraries
  Precompiled libraries shipped with the |addon| include ZBOSS diagnostic features that are intended for testing and certification tooling only.
  The diag core watchdog can reschedule a stack alarm about every second, which increases average power consumption on sleepy end devices.

  **Workaround:** Cancel the diag core watchdog alarm in the application's :c:func:`zboss_signal_handler` when handling the ``ZB_ZDO_SIGNAL_SKIP_STARTUP`` signal.
  The alarm is scheduled during the stack initialization, and ``ZB_ZDO_SIGNAL_SKIP_STARTUP`` is the first signal the stack sends after :c:func:`zigbee_enable` is called, so the cancellation runs once, from the ZBOSS thread context:

  .. code-block:: c

     #include <zboss_api.h>

     void zboss_signal_handler(zb_bufid_t bufid)
     {
             zb_zdo_app_signal_type_t sig = zb_get_app_signal(bufid, NULL);

             switch (sig) {
             case ZB_ZDO_SIGNAL_SKIP_STARTUP:
                     (void)ZB_SCHEDULE_APP_ALARM_CANCEL(zb_diag_core_watchdog, ZB_ALARM_ANY_PARAM);
                     ZB_ERROR_CHECK(zigbee_default_signal_handler(bufid));
                     break;
             /* ... other signals ... */
             default:
                     ZB_ERROR_CHECK(zigbee_default_signal_handler(bufid));
                     break;
             }

             if (bufid) {
                     zb_buf_free(bufid);
             }
     }

.. rst-class:: v1-4-0

KRKNWK-22613: Zigbee FOTA does not work for the light bulb sample
  When Zigbee FOTA variant is enabled using the :file:`prj_fota.conf` file, the light bulb sample does not compile.
  This issue is related to the missing Kconfig options for the FOTA variant.

  **Workaround:** Cherry-pick and apply commit with the fix from ``main`` (commit hash: ``fda1f10981dc88553078f9f3aa14e3d4189007d2``).

.. rst-class:: v2-0-0 v1-4-1 v1-4-0

KRKNWK-22334: Zigbee Touchlink commissioning does not work reliably when Zigbee FOTA is enabled
  When Zigbee Firmware-Over-the-Air (FOTA) is enabled, Zigbee Touchlink commissioning does not work reliably.
  This issue is not observed when Zigbee FOTA is disabled.

.. rst-class:: v2-0-0 v1-4-1 v1-4-0

KRKNWK-22335: Zigbee Touchlink initiator is not always able to pair after single button activation
  In some cases, pressing the dedicated button does not pair the :ref:`zigbee_light_switch_sample`, acting as Touchlink initiator, with the :ref:`zigbee_light_bulb_sample`, acting as Touchlink target.

  **Workaround:** If the devices are not paired within 5–7 seconds after pressing the button, short-press the button once again on the light switch.

.. rst-class:: v2-0-0 v1-4-1 v1-4-0

KRKNWK-22343: Zigbee Touchlink initiator does not work when Zigbee Sleepy End Device behavior is enabled
  Touchlink commissioning uses inter-PAN frames that require the Zigbee End Device to keep its radio receiver active.
  Sleepy End Device behavior disables the receiver between polls to the parent, so Touchlink pairing fails when it is enabled.

  **Workaround:** Do not enable both ``CONFIG_LIGHT_SWITCH_LOW_POWER`` and ``CONFIG_ZIGBEE_TOUCHLINK_INITIATOR`` Kconfig options at the same time.
  Use Sleepy End Device behavior for low-power operation without Touchlink, or disable sleepy mode when building with Touchlink initiator support.

.. rst-class:: v1-2-1 v1-2-0 v1-1-0 v1-0-0

KRKNWK-21267: NCP crashes when migrating from the R22 to R23 firmware
  After migrating the ZBOSS firmware from R22 to R23, the Network Co-Processor (NCP) crashes during the migration of application datasets.
  This issue occurs only when the host application uses application‑specific datasets (:c:macro:`ZB_NVRAM_APP_DATA1` to :c:macro:`ZB_NVRAM_APP_DATA4` types).

.. rst-class:: v2-0-0 v1-4-1 v1-4-0 v1-3-0 v1-2-1 v1-2-0 v1-1-0 v1-0-0

KRKNWK-21057: Poll Control cluster values overwritten to defaults on reboot
  After a sleepy end device (SED) reboots, the Poll Control cluster attributes are not restored to the values set before the reboot.
  Instead, they are reverted to their default values.

  **Workaround:** Restore the cluster attributes in the application signal handler, inside :c:macro:`ZB_BDB_SIGNAL_DEVICE_REBOOT` case:

  .. code-block:: C

    case ZB_BDB_SIGNAL_DEVICE_REBOOT:
      /* Apply Poll Control values loaded from NVRAM to the PIM (Poll Interval Manager) */
      {
        zb_uint8_t endpoint = get_endpoint_by_cluster(ZB_ZCL_CLUSTER_ID_POLL_CONTROL, ZB_ZCL_CLUSTER_SERVER_ROLE);
        if (endpoint) {
          zb_zcl_attr_t *attr_desc;
          
          attr_desc = zb_zcl_get_attr_desc_a(endpoint,
            ZB_ZCL_CLUSTER_ID_POLL_CONTROL, ZB_ZCL_CLUSTER_SERVER_ROLE,
            ZB_ZCL_ATTR_POLL_CONTROL_LONG_POLL_INTERVAL_ID);

          if (attr_desc) {
            zb_uint32_t long_poll = ZB_ZCL_GET_ATTRIBUTE_VAL_32(attr_desc);
            zb_zdo_pim_set_long_poll_interval(ZB_QUARTERECONDS_TO_MSEC(long_poll));
          }
          
          attr_desc = zb_zcl_get_attr_desc_a(endpoint,
            ZB_ZCL_CLUSTER_ID_POLL_CONTROL, ZB_ZCL_CLUSTER_SERVER_ROLE,
            ZB_ZCL_ATTR_POLL_CONTROL_SHORT_POLL_INTERVAL_ID);

          if (attr_desc) {
            zb_uint16_t short_poll = ZB_ZCL_GET_ATTRIBUTE_VAL_16(attr_desc);
            zb_zdo_pim_set_fast_poll_interval(ZB_QUARTERECONDS_TO_MSEC(short_poll));
          }

          attr_desc = zb_zcl_get_attr_desc_a(endpoint,
            ZB_ZCL_CLUSTER_ID_POLL_CONTROL, ZB_ZCL_CLUSTER_SERVER_ROLE,
            ZB_ZCL_ATTR_POLL_CONTROL_FAST_POLL_TIMEOUT_ID);

          if (attr_desc) {
            zb_uint16_t fast_poll_timeout = ZB_ZCL_GET_ATTRIBUTE_VAL_16(attr_desc);
            zb_zdo_pim_set_fast_poll_timeout(ZB_QUARTERECONDS_TO_MSEC(fast_poll_timeout));
          }
        }
      }
    /* fall-through */

.. rst-class:: v1-2-1 v1-2-0 v1-1-0 v1-0-0

KRKNWK-20726: Too frequent keep-alive messages from SED to parent
  When using the Light Switch sample application with a sleepy end device (SED), the SED sends End Device Timeout Requests to its parent too often if the parent supports the End Device Timeout Request Keepalive method.
  This increases SED power consumption compared to using only the MAC Data Poll Keepalive method, because requests are longer and End Device Timeout Responses must be received.

  **Workaround:** Use :c:func:`zb_zdo_pim_set_long_poll_interval` rather than :c:func:`zb_set_keepalive_timeout` to set the long poll interval, or manually cherry-pick and apply commit with the fix from ``main`` (commit hash: ``aa9763a8b1296baab2f302a5816215df3e4523b7``).

.. rst-class:: v1-4-0 v1-3-0 v1-2-1 v1-2-0 v1-1-0 v1-0-0

KRKNWK-21014: Increased power consumption after leaving network
  After a SED leaves the network and starts scanning for networks again, it does not go back to sleep as expected, leading to increased power consumption.

  **Workaround:** In the application signal handler, at the end of :c:macro:`ZB_BDB_SIGNAL_STEERING`, :c:macro:`ZB_BDB_SIGNAL_TC_REJOIN_DONE`, and :c:macro:`ZB_BDB_SIGNAL_DEVICE_REBOOT` cases, add:

  .. code-block:: C

    ZB_TRANSCEIVER_SET_RX_ON_OFF(zb_get_rx_on_when_idle());

.. rst-class:: v1-4-1 v1-4-0 v1-3-0 v1-2-1 v1-2-0 v1-1-0 v1-0-0

NCSIDB-1336: Zigbee Router device cannot rejoin after missing Network Key update or rotation
  If a Zigbee Router device does not receive Network Key update or rotation messages (for example, while resetting or powered off), it may fall out of sync with the Trust Center and continue using old keys.

  Section 4.3.6.1 of the Zigbee Core Specification states that a device which has missed a network key update may use procedures to obtain the latest key. 
  That optional wording means the stack is not required to recover automatically.
  In addition, BDB 3.0 does not describe a procedure a Zigbee Router can use to verify that its security keys are still valid.

  **Workaround:** Extend the Router application to handle :c:macro:`ZB_NLME_STATUS_INDICATION` when the status is ``ZB_NWK_COMMAND_STATUS_BAD_KEY_SEQUENCE_NUMBER``.
  Do not initiate a rejoin immediately after the first such status, because that could help an attacker force a rejoin without knowing the network key.
  After several indications (for example, five), check whether the device is still connected to the network.
  Do this by using the :c:func:`zb_zdo_simple_desc_req` function.
  If the returned message status is not ``ZB_ZDP_STATUS_SUCCESS``, start rejoin by calling :c:func:`zb_bdb_initiate_tc_rejoin`.
  The device can then obtain the current key and rejoin whether the network is open or closed.

  Place the logic in ``zboss_signal_handler()`` (inside the ``switch`` over the signal type), for example:

  .. code-block:: C
     :caption: Excerpt inside ``zboss_signal_handler()``

     case ZB_NLME_STATUS_INDICATION: {
       zb_zdo_signal_nlme_status_indication_params_t *nlme_status_ind =
         ZB_ZDO_SIGNAL_GET_PARAMS(sig_hdr, zb_zdo_signal_nlme_status_indication_params_t);

       if (nlme_status_ind->nlme_status.status ==
           ZB_NWK_COMMAND_STATUS_BAD_KEY_SEQUENCE_NUMBER) {
         /* Count indications; after a threshold, verify connectivity, then
          * zb_bdb_initiate_tc_rejoin if needed. */
       }
       break;
     }

.. rst-class:: wontfix v2-0-0 v1-4-1 v1-4-0 v1-3-0 v1-2-1 v1-2-0 v1-1-0 v1-0-0

KRKNWK-12115: Simultaneous commissioning of many devices can cause the Coordinator device to assert
  The Zigbee Coordinator can assert when multiple devices are being commissioned at the same time.
  In some cases, the device can end up in a low memory state.

  The :ref:`Zigbee network coordinator <zigbee_network_coordinator_sample>` sample includes :file:`zb_mem_config_max.h` by default, which already selects the coordinator-oriented configurable-memory profile, but the derived scheduler queue and buffer pool sizes can still be too small for very bursty join traffic.

  **Workaround:** Where possible, reduce parallel commissioning. 
  If you still hit asserts or allocation failures, increase the coordinator's scheduler queue and buffer pool:

  #. Add a custom memory configuration header to your coordinator application (for layout, follow the :ref:`Light switch <zigbee_light_switch_sample>` sample and its :file:`samples/light_switch/include/zb_mem_config_custom.h` file).
  #. Populate that header starting from the contents of :file:`zb_mem_config_max.h`, then override the limits as needed (see :file:`zb_mem_config_common.h` for how the base profile maps to numeric sizes).
  #. In the custom header, after the block that includes :file:`zb_mem_config_common.h`, add overrides such as:

     .. code-block:: c

        /* Increase scheduler queue depth (allowed range 48U–256U). */
        #undef ZB_CONFIG_SCHEDULER_Q_SIZE
        #define ZB_CONFIG_SCHEDULER_Q_SIZE 96U
        /* Increase IOBUF pool (allowed range 48U–127U). */
        #undef ZB_CONFIG_IOBUF_POOL_SIZE
        #define ZB_CONFIG_IOBUF_POOL_SIZE 64U

  #. In the coordinator :file:`main.c`, replace ``#include <zb_mem_config_max.h>`` with ``#include "zb_mem_config_custom.h"`` (or your header name).

  Rebuild and re-check static RAM usage (see :ref:`zigbee_memory`). 
  Higher pools increase footprint.

.. rst-class:: v1-3-0 v1-2-1 v1-2-0 v1-1-0 v1-0-0

KRKNWK-7723: OTA upgrade process restarting after client reset
  If the device resets while the ZCL OTA Upgrade Client is downloading an image, the transfer typically starts again from the beginning instead of continuing at the previous offset.

  Download progress depends on volatile stack client state as well as OTA attributes. 
  That state is not preserved across a chip reset in the default configuration.
