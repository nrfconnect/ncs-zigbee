.. _zigbee_ncp_sample:

Zigbee: NCP
###########

.. contents::
   :local:
   :depth: 2

The :ref:`Zigbee <zigbee_index>` NCP sample demonstrates the usage of Zigbee's :ref:`ug_zigbee_platform_design_ncp_details` architecture.

Together with the source code from :ref:`ug_zigbee_tools_ncp_host`, you can use this sample to create a complete and functional Zigbee device for development and evaluation.
For example, as shown in the `Testing`_ scenario, you can program a development kit with the NCP sample and bundle it with the simple gateway application on the NCP host processor.

|zigbee_ncp_cert_xref|

You can then use this sample together with the :ref:`Zigbee Light bulb <zigbee_light_bulb_sample>` to set up a basic Zigbee network.

Requirements
************

The sample supports the following development kits:

.. include:: /includes/device_table_ncp.txt

The nRF5340 DK (``nrf5340dk/nrf5340/cpuapp``) is supported only for development.

You can use any of the development kits listed above.

To test this sample, you also need the following:

* :ref:`ug_zigbee_tools_ncp_host` tool, which is based on the ZBOSS stack and requires a PC with an operating system compatible with the 64-bit Ubuntu |ubuntu_version| Linux.
  The tool is available for download as a standalone :file:`zip` package using the following link:

  * `ZBOSS NCP Host`_ (|zigbee_ncp_package_version|)

  For more information, see also the `NCP Host documentation`_ and :ref:`ug_zigbee_tools_ncp_host`.
* The :ref:`zigbee_light_bulb_sample` sample programmed on one separate device.

This means that you need at least two development kits for testing this sample.

.. figure:: /images/zigbee_ncp_sample_overview.svg
   :alt: Zigbee NCP sample setup overview

   Zigbee NCP sample setup overview

Overview
********

The sample demonstrates using a Nordic Semiconductor's Development Kit as a Zigbee Network Co-Processor.

The sample uses the ``CONFIG_ZIGBEE_LIBRARY_NCP_DEV`` Kconfig option, which is available as part of the :ref:`zboss_configuration`.
This option uses a production version of ZBOSS that has not been certified.
See :ref:`zboss_configuration` for details.
The NCP Kconfig option extends the compilation process with an implementation of the ZBOSS API serialization through NCP commands.
It also implements the ZBOSS default signal handler function that controls the ZBOSS and commissioning logic.

The NCP application creates and starts a ZBOSS thread as well as the communication channel for NCP commands that are exchanged between the connectivity device and the host processor.

Configuration
*************

|config|

See :ref:`ug_zigbee_configuring_eui64` for information about how to configure the IEEE address for this sample.

Serial communication setup
==========================

The communication channel uses Zephyr's :ref:`UART API <zephyr:uart_api>`.

.. tabs::

   .. group-tab:: nRF54LM20 DK
      
      The serial device is selected in devicetree like this:

      .. code-block:: devicetree

         chosen {
             ncs,zigbee-uart = &uart20;
         };

      By default, Zephyr's logger uses ``uart21`` and the NCP sample communicates through the UART serialization using ``uart20``.
      The DTS overlay file configures ``uart20`` to be connected to the on-board J-Link instead of ``uart21``.
      As the result, Zephyr's logger ``uart21`` is available only through GPIO pins (**P1.08** and **P1.09**).

      The ``uart21`` pins are configured by devicetree overlay files for each supported development kit in the :file:`boards` directory.

   .. group-tab:: nRF54L15 DK
      
      The serial device is selected in devicetree like this:

      .. code-block:: devicetree

         chosen {
             ncs,zigbee-uart = &uart21;
         };

      By default, Zephyr's logger uses ``uart20``, and the NCP sample communicates through the UART serialization using ``uart21``.
      The DTS overlay file configures ``uart21`` to connect to the on-board J-Link instead of ``uart20``.
      As a result, Zephyr's logger on ``uart20`` is available only through GPIO pins (**P1.08** and **P1.09**).

      The ``uart20`` pins are configured by devicetree overlay files for each supported development kit in the :file:`boards` directory.

   .. group-tab:: nRF5340 DK

      The serial device is selected in devicetree like this:

      .. code-block:: devicetree

         chosen {
             ncs,zigbee-uart = &uart0;
         };

      By default, Zephyr's logger uses ``uart0``, and the NCP sample communicates through the UART serialization using ``uart1``.
      The DTS overlay file configures ``uart1`` to connect to the on-board J-Link instead of ``uart0``.
      As a result, Zephyr's logger on ``uart0`` is available only through GPIO pins (**P1.04** and **P1.05**).

      The ``uart0`` pins are configured by devicetree overlay files for each supported development kit in the :file:`boards` directory.

   .. group-tab:: nRF52840 and nRF52833 DKs

      The serial device is selected in the following devicetree:

      .. code-block:: devicetree

         chosen {
             ncs,zigbee-uart = &uart0;
         };

      By default, Zephyr's logger uses ``uart0``, and the NCP sample communicates through the UART serialization using ``uart1``.
      The DTS overlay file configures ``uart1`` to connect to the on-board J-Link instead of ``uart0``.
      As a result, Zephyr's logger on ``uart0`` is available only through GPIO pins (**P1.01** and **P1.02**).

      The ``uart0`` pins are configured by devicetree overlay files for each supported development kit in the :file:`boards` directory.

Communication through USB
=========================

.. note::
     Communication through USB is available for nRF54LM20, nRF5340, nRF52840, and nRF52833 SoCs.

To change the communication channel from the default UART to nRF USB CDC ACM ``cdc_acm_uart0``, use the :file:`prj_usb.conf` configuration file and add the ``-DFILE_SUFFIX=usb`` flag to the build command.
When using the nRF52840 Dongle, please add the ``-DFILE_SUFFIX=dongle`` flag to the build command instead.
See :ref:`Providing CMake options <nrf:configuring_cmake>` for instructions on how to add these flags to your build.
For example, when building from the command line, use the following commands:

.. code-block:: console

   west build samples/ncp -b nrf52840dk/nrf52840 -- -DFILE_SUFFIX=usb

.. code-block:: console

   west build samples/ncp -b nrf52840dongle/nrf52840 -- -DFILE_SUFFIX=dongle

The USB device VID and PID are configured by the :file:`prj_usb.conf` and :file:`prj_dongle.conf` files.

When you change the communication channel to nRF USB using either :file:`prj_usb.conf` or :file:`prj_dongle.conf` and select any of the :file:`<board>_usb.overlay` or :file:`<board>_dongle.overlay` files, respectively, :ref:`Zigbee stack logs <zigbee_ug_logging_stack_logs>` are printed by default using ``uart1``.
This is configured in the project file with the following settings:

* ``CONFIG_ZBOSS_TRACE_BINARY_LOGGING`` - To enable binary format.
* ``CONFIG_ZBOSS_TRACE_UART_LOGGING`` - To select the UART serial over the nRF USB serial.
  This option is set by default when the binary format is enabled.

And, in the overlay file like this:

.. code-block:: devicetree

   chosen {
       ncs,zboss-trace-uart = &uart1;
   };

Alternatively, you can configure :ref:`Zigbee stack logs <zigbee_ug_logging_stack_logs>` to be printed in binary format using an additional CDC ACM device (a second virtual COM port) on the same nRF USB.
The primary NCP CDC ACM interface is already initialized at boot from :file:`prj_usb.conf` or :file:`prj_dongle.conf`.
To add a second instance for trace logs, complete the following steps:

1. Set the following Kconfig options:

   * ``CONFIG_ZBOSS_TRACE_BINARY_LOGGING`` - This option enables the binary format.
   * ``CONFIG_ZBOSS_TRACE_USB_CDC_LOGGING`` - This option selects nRF USB serial over UART serial.

#. Create two instances of USB CDC ACM for the application:

   a. Create two entries in the DTS overlay file :file:`<board>_usb.overlay` or :file:`<board>_dongle.overlay` for the selected board, one for each USB CDC ACM instance.
      See :ref:`CDC ACM <zephyr:usb_device_stack>` for more information.
   #. Extend the ``zephyr_udc0`` node in the DTS overlay file to also configure the second USB CDC ACM instance ``"cdc_acm_uart1"``:

      .. code-block:: devicetree

         &zephyr_udc0 {
            cdc_acm_uart0: cdc_acm_uart0 {
               compatible = "zephyr,cdc-acm-uart";
            };

            cdc_acm_uart1: cdc_acm_uart1 {
               compatible = "zephyr,cdc-acm-uart";
            };
         };

#. Configure the chosen tracing UART device like this:

   .. code-block:: devicetree

      chosen {
          ncs,zboss-trace-uart = &cdc_acm_uart1;
      };

With this configuration, you have two serial ports created by the NCP sample.
Use the first one for NCP communication.
Use the second serial port for collecting Zigbee stack logs.

You can also check the :file:`prj_usb.conf` file that contains the complete Kconfig configuration of Zigbee stack logs over nRF USB serial commented out.
For more configuration options, see :ref:`Zigbee stack logs <zigbee_ug_logging_stack_logs>`.

..
  Bootloader support
  ==================

  The bootloader support in the NCP sample for the ``nrf54l15dk/nrf54l15/cpuapp`` board target is by default disabled, but you can enable :ref:`MCUboot <mcuboot:mcuboot_ncs>`.

  MCUboot
  -------

  When you select `Communication through USB`_, MCUboot is built with support for a single application slot, and it uses the USB DFU class driver to allow uploading of the image over USB.

  If you want to use the default UART serial communication channel, set the ``CONFIG_BOOTLOADER_MCUBOOT`` Kconfig option to enable MCUboot.
  To use the same MCUboot configuration as in `Communication through USB`_, you need to provide MCUboot with the Kconfig options included in the :file:`sysbuild/mcuboot_usb.conf` file.
  See :ref:`Image-specific variables <nrf:cmake_options_images>` in the |NCS| documentations to learn how to set the required options.

  MCUboot with the USB DFU requires a larger partition.
  To increase the partition, adjust the ``boot_partition`` size in a board-specific devicetree overlay file (for example, :file:`boards/<board_target>_usb.overlay`).
  If your configuration uses MCUboot, provide a matching overlay under :file:`sysbuild/mcuboot/boards/` and set ``zephyr,code-partition`` to ``&boot_partition``.
  See :ref:`zigbee_ug_static_partition` in the |addon| documentation and :ref:`Migrating partition configuration from Partition Manager to devicetree (DTS) <nrf:migration_partitions>` in the |NCS| documentation for details.

  For instructions on how to set these additional options and configuration at build time, see :ref:`Providing CMake options <nrf:configuring_cmake>` and :ref:`Configuring and building <nrf:configuration_and_build>` in the |NCS| documentation.

  See :ref:`Using MCUboot in nRF Connect SDK <mcuboot:mcuboot_ncs>` for information about build system automatically generated files.

  After every reset, the sample first boots to MCUboot and then, after a couple of seconds, the NCP sample is booted.
  When booted to MCUboot, you can upload the new image with the `dfu-util tool`_.
  See the Testing section of the :zephyr:code-sample:`usb-dfu` Zephyr sample for the list of required dfu-util commands.

  .. note::
     Using ``dfu-util`` in this sample flow is intended for development and testing of the USB variant only and is not described as a production firmware update mechanism for end products.

  To learn more about configuring bootloader for an application in |NCS|, see the `Secure bootloader chain` page in the |NCS| documentation.

..
  FEM support
  ===========

  .. include:: /includes/sample_fem_support.txt

.. _zigbee_ncp_r22_behavior:

Zigbee PRO core behavior (R22 or R23 mode)
==========================================

The NCP sample is built with ``CONFIG_ZIGBEE_LIBRARY_NCP_DEV``, so the ``CONFIG_ZIGBEE_PRO_CORE_BEHAVIOR_R22`` and ``CONFIG_ZIGBEE_PRO_CORE_BEHAVIOR_R23`` Kconfig options described in :ref:`zigbee_ug_r22_behavior` are not available.
The sample does not call :c:func:`zboss_use_r22_behavior` on its own, so the NCP does not switch to R22 mode by itself.

The host selects the mode by sending the ``NCP_HL_SET_NWK_CONF_PRESET`` command to the NCP.
The NCP does not retain the selected mode across resets, so the host must send the command on every start.
This is required for Zigbee 3.0 product certification, which needs the core stack to run in R22 mode (see :ref:`zboss_certification_r22_mode`).

The command has a one-byte body that contains the network preset:

.. list-table::
   :header-rows: 1

   * - Preset
     - Value
     - Effect on the NCP
   * - ``NCP_NWK_CONF_R22_BEHAVIOR``
     - 1
     - Applies :c:func:`zboss_use_r22_behavior` on the NCP.
   * - ``NCP_NWK_CONF_R23_BEHAVIOR``
     - 2
     - Applies ``zboss_use_r23_behavior()`` on the NCP.

Only the values 1 and 2 are valid.
The ``NCP_NWK_CONF_NONE`` value (0) is used by the host only to indicate that no preset was requested, and it must not be sent to the NCP.
The NCP does not support any other value and asserts on it.

The preset replaces the individual key negotiation, pre-shared key (PSK) secrets, ZDO configuration command encryption, Green Power and joining settings.
Send it before you change any of these parameters.

If you use the :ref:`ug_zigbee_tools_ncp_host` package, call :c:func:`zboss_use_r22_behavior` or ``zboss_use_r23_behavior()`` in your host application before starting the stack.
The host library then sends the command to the NCP at startup.
If you use a host stack that is not based on the package, send the command yourself.

The ``NCP_HL_SET_NWK_CONF_PRESET`` command and the ``NCP_NWK_CONF_*`` values are defined in the :file:`ncp_hl_proto.h` header file, which is located in the :file:`src/ncp/high_level/common` directory of the `ZBOSS NCP Host`_ package.

.. _zigbee_ncp_vendor_specific_commands:

Vendor-specific commands
========================

You can extend the NCP sample with support for vendor-specific commands to implement new features, such as controlling LEDs.
These commands let you request custom actions over the ZBOSS NCP protocol.

Vendor-specific commands are sent over the NCP protocol using the following types of packets:

* Request

  These can be sent only by the host.
  The nRF SoC must respond to all of them.

* Response

  These can be sent only by the nRF SoC.
  The nRF SoC can send them only when requested by the host.
  This limitation can be bypassed by indications.

* Indication

  These can be sent only by the nRF SoC.
  The indications are sent on demand from the nRF SoC to the host, for example to inform the host about polling avoidance or sudden or rare events, such as pressing the button.
  Indications are neither responded to nor acknowledged.

By default, the NCP sample already supports the vendor-specific commands for controlling a LED.

Implementing vendor-specific commands
-------------------------------------

.. note::
      The steps in this section describe the process of implementing the vendor-specific commands in the NCP sample.
      Documentation for the implementation steps for the host side is not yet available.

To implement custom vendor-specific commands, you need to modify the NCP sample as follows:

1. Implement a callback for handling custom commands requests.

   The function must follow the :c:struct:`zb_ncp_custom_request_cb_t` declaration.
   For an example, see :c:func:`ncp_vendor_specific_req_handler` in the sample.
   This function parses the command payload, validates it, performs required action on **LED 1**, and sends a response.

#. Register the handler function using :c:func:`zb_ncp_custom_register_request_cb`, as implemented in the sample.

   Once the callback is registered, it is called for every custom command request received from the host.

#. At the end of the custom request callback, implement the response to the request using one of the following options:

   * Implement an immediate response that is sent just after the request is received and parsed.
     For this option, make sure that the length of the response is returned from the custom command callback (implemented in step 1) and :c:func:`zb_ncp_custom_response` is called with a buffer that contains both the response payload and the parameters encapsulated in :c:struct:`ncp_hl_custom_resp_t`.
   * Implement a delayed response that can be useful for example to implement commands that require more time to complete.
     For this option, make sure that :c:macro:`NCP_RET_LATER` is returned from the custom command callback (implemented in step 1) and :c:func:`zb_ncp_custom_response` is called after this callback.

   If the function fails, it must return an error code, while a response is automatically generated by the stack.
   See :c:func:`ncp_vendor_specific_req_handler` for an example of the immediate response.
#. Implement custom indications by using :c:func:`zb_ncp_custom_indication` to send an indication to the host.

   The NCP sample demonstrates the indication usage to inform the host about the index of the LED that is controlled by custom requests.
   The indication is sent three seconds after start-up.
   See :c:func:`custom_indication` in the sample to see how to pass the data to the indication's payload.

Once you complete these steps and configure the vendor-specific commands on the host, you can call these commands from the host to use the extended functionalities in the NCP sample.

.. _zigbee_ncp_user_interface:

User interface
**************

.. tabs::

   .. group-tab:: nRF54 DKs

	  All the NCP sample's interactions with the application are automatically handled using serial communication.

   .. group-tab:: nRF52840, nRF52833 and nRF5340 DKs

	  All the NCP sample’s interactions with the application are automatically handled using serial or USB communication.

Building and running
********************

.. |sample path| replace:: :file:`samples/ncp`

|enable_zigbee_before_testing|

.. include:: /includes/build_and_run.txt

.. _zigbee_ncp_testing:

Testing
=======

After building the sample and programming it to your development kit, complete the following steps to test it:

.. tabs::

   .. group-tab:: nRF54 DKs

	  1. Download and extract the `ZBOSS NCP Host`_ package.

   	     .. note::
              If you are using a Linux distribution different than the 64-bit Ubuntu |ubuntu_version|, make sure to rebuild the package libraries and applications.
              Follow the instructions in the `Rebuilding the ZBOSS libraries for host`_ section in the `NCP Host documentation`_.

	  #. Get the kit’s serial port name (for example, ``/dev/ttyACM0``).
	  #. Turn on the development kit that runs the Light bulb sample.
	  #. To start the simple gateway application, run the following command with *serial_port_name* replaced with the serial port name used for communication with the NCP sample:

   	    .. parsed-literal::
	          :class: highlight

	          NCP_SLAVE_PTY=*serial_port_name* ./application/simple_gw/simple_gw
	  
	  The simple gateway device forms the Zigbee network and opens the network for 180 seconds for new devices to join.
	  When the light bulb joins the network, the **LED 2** on the light bulb device turns on to indicate that it is connected to the simple gateway.
	  The gateway then starts discovering the On/Off cluster.
	  When it is found, the simple gateway configures bindings and reporting for the device.
	  It then starts sending On/Off toggle commands with a 15-second interval that toggle the **LED 1** on the light bulb on and off.

   .. group-tab:: nRF52840, nRF52833 and nRF5340 DKs

	  1. Download and extract the `ZBOSS NCP Host`_ package.

   	     .. note::
              If you are using a Linux distribution different than the 64-bit Ubuntu |ubuntu_version|, make sure to rebuild the package libraries and applications.
              Follow the instructions in the `Rebuilding the ZBOSS libraries for host`_ section in the `NCP Host documentation`_.

	  #. If you are using `Communication through USB`_, connect the nRF USB port of the NCP sample’s development kit to the PC USB port with a USB cable.
	  #. Get the kit’s serial port name (for example, ``/dev/ttyACM0``). If you are communicating through the nRF USB, get the nRF USB serial port name.
	  #. Turn on the development kit that runs the Light bulb sample.
	  #. To start the simple gateway application, run the following command with *serial_port_name* replaced with the serial port name used for communication with the NCP sample:

   	    .. parsed-literal::
	          :class: highlight

	          NCP_SLAVE_PTY=*serial_port_name* ./application/simple_gw/simple_gw
	  
	  The simple gateway device forms the Zigbee network and opens the network for 180 seconds for new devices to join.
	  When the light bulb joins the network, the **LED 3** on the light bulb device turns on to indicate that it is connected to the simple gateway.
	  The gateway then starts discovering the On/Off cluster.
	  When it is found, the simple gateway configures bindings and reporting for the device.
	  It then starts sending On/Off toggle commands with a 15-second interval that toggle the **LED 2** on the light bulb on and off.

Dependencies
************

This sample uses the following |NCS| libraries:

* Zigbee subsystem:

  * :file:`zb_nrf_platform.h`

It uses the ZBOSS stack:

* :ref:`zigbee_zboss` |zboss_version| (`API documentation`_)

In addition, it uses the following Zephyr libraries:

* :file:`include/device.h`
* :ref:`Logging <zephyr:logging_api>`
* :ref:`UART API <zephyr:uart_api>`
