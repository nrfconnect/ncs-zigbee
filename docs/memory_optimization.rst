.. _zigbee_memory_optimization:

Optimizing stack usage
######################

.. contents::
   :local:
   :depth: 2

Zigbee applications in the |addon| share flash and RAM between the Zephyr kernel, the :ref:`zigbee_zboss` stack, radio services, and your application code.
The :ref:`zigbee_memory` page lists flash and RAM usage for :ref:`zigbee_samples` and describes Devicetree partitions.
This page explains how to **measure** thread stack usage and **adjust** stack sizes for your product.

Add-on samples use conservative stack defaults so they build and run on all supported boards without tuning.
Before you reduce ``CONFIG_*_STACK_SIZE`` values to recover RAM, measure stack peaks under workloads that match your product (join, routing, ZCL traffic, FOTA, multiprotocol activity, and factory-reset flows).

General RAM guidance for the |NCS| also applies; see :ref:`app_memory` in the |NCS| documentation.

.. _zigbee_memory_optimization_snippets:

Stack measurement snippets
**************************

The |addon| ships two optional snippets for development builds: ``thread_stack_analyzer`` and ``thread_stack_shell``.
They cannot be used in a release configuration.

.. list-table::
   :header-rows: 1

   * - Snippet
     - Purpose

   * - ``thread_stack_analyzer``
     - Enables Zephyr's :ref:`thread analyzer <zephyr:thread_analyzer>` to print stack usage for all threads on the UART console at a fixed interval.
       Use this when you want unattended logging while a test or script exercises the device.

   * - ``thread_stack_shell``
     - Enables the Zephyr shell ``kernel thread stacks`` command so you can read stack usage on demand over the UART console.
       Use this for interactive checks after specific operations.

Apply one snippet when building any Zigbee application or sample, for example:

.. code-block:: console

   west build -p always -b nrf54lm20dk/nrf54lm20a/cpuapp samples/template -S thread_stack_analyzer

Do not enable both snippets in the same build unless you need both behaviors.
They increase RAM and ROM use compared with a minimal application.

.. _zigbee_memory_optimization_measure:

Measuring stack usage
*********************

Use one of the snippets above to collect per-thread stack usage over UART while the device runs your workload.

Thread analyzer (snippet ``thread_stack_analyzer``)
===================================================

With the snippet applied, connect to the UART console and watch periodic reports prefixed with ``Thread analyze:``.
Each line names a thread and shows unused bytes, used bytes, configured stack size, and CPU usage.

Example excerpt from the :ref:`Zigbee Template <zigbee_template_sample>` sample on the nRF52840 DK shortly after startup:

.. code-block:: none

   Thread analyze:
    zboss               : STACK: unused 2048 usage 1280 / 3328 (38 %); CPU: 93 %
    sysworkq            : STACK: unused 800 usage 224 / 1024 (21 %); CPU: 0 %
    MPSL Work           : STACK: unused 780 usage 244 / 1024 (23 %); CPU: 0 %
    ISR0                : STACK: unused 1524 usage 524 / 2048 (25 %); CPU: 0 %

Exercise your application (network join, ZCL commands, OTA, Bluetooth® LE activity if applicable) and note the **highest used** values for ``zboss`` and any other threads that appear.
Keep margin above those peaks when you set Kconfig stack sizes.

You can change the reporting interval with ``CONFIG_THREAD_ANALYZER_AUTO_INTERVAL`` without removing the snippet:

.. code-block:: console

   west build ... -S thread_stack_analyzer -DCONFIG_THREAD_ANALYZER_AUTO_INTERVAL=10

Zephyr shell (snippet ``thread_stack_shell``)
=============================================

With the snippet applied, open the UART shell and run:

.. code-block:: console

   kernel thread stacks

Example output from the :ref:`Zigbee Template <zigbee_template_sample>` sample on the nRF52840 DK after startup (thread addresses vary):

.. code-block:: none

   0x20002280 zboss                (real size 3328):	unused 2048	usage 1280 / 3328 (38 %)
   0x20001b20 sysworkq             (real size 1024):	unused  816	usage  208 / 1024 (20 %)
   0x20001c80 MPSL Work            (real size 1024):	unused  780	usage  244 / 1024 (23 %)
   0x2000db00 IRQ 00               (real size 2048):	unused 1524	usage  524 / 2048 (25 %)

Run the command after initialization and again after stressful operations; compare ``usage`` to the ``real size`` for each thread.

.. note::

   The Template sample returns from ``main()`` after :c:func:`zigbee_enable`, so ``main`` is often not listed.
   On the :ref:`Zigbee shell <zigbee_shell_sample>` sample, use ``shell_uart`` (and ``zboss``) instead of ``main``.

.. _zigbee_memory_optimization_configure:

Configuring stack sizes
***********************

Most Zephyr threads have a Kconfig option that sets the maximum stack size.
After measuring usage, adjust only the threads that need more headroom or that can be reduced safely.

Zigbee-specific threads
=======================

The following options cover the stacks most Zigbee products tune first.

.. list-table::
   :header-rows: 1

   * - Thread name (typical)
     - Kconfig option
     - Notes

   * - ``main``
     - ``CONFIG_MAIN_STACK_SIZE``
     - Application code until :c:func:`zigbee_enable` and any work on the main thread.
       Default values depend on SoC and enabled features; see :file:`subsys/Kconfig`.

   * - ``zboss``
     - ``CONFIG_ZBOSS_DEFAULT_THREAD_STACK_SIZE``
     - ZBOSS scheduler and stack APIs; thread created by :c:func:`zigbee_enable`.
       See :ref:`zigbee_ug_zboss_thread` in :ref:`ug_zigbee_configuring` and :file:`subsys/Kconfig`.

   * - ``sysworkq``
     - ``CONFIG_SYSTEM_WORKQUEUE_STACK_SIZE``
     - Zephyr system workqueue.
       Default values are set in :file:`subsys/Kconfig` (for example, larger when the SoftDevice Controller is used).

Other threads
=============

Depending on your configuration, also review stacks reported by the analyzer or shell, including:

* ``MPSL Work`` — ``CONFIG_MPSL_WORK_STACK_SIZE`` (multiprotocol builds)
* ``shell_uart`` — ``CONFIG_SHELL_STACK_SIZE`` (shell or debug)
* Bluetooth LE TX/RX threads — Bluetooth Kconfig stack options (multiprotocol samples)
* ``logging`` / log processing thread — ``CONFIG_LOG_PROCESS_THREAD_STACK_SIZE`` when deferred logging is enabled
* ``ISR0`` — interrupt stack; increase only when faults point to ISR context

Increase stack sizes in :file:`prj.conf`, a board-specific :file:`.conf` file, or with ``-DCONFIG_...`` on the ``west build`` command line.

.. _zigbee_memory_optimization_troubleshoot:

Troubleshooting
***************

If the device faults with a stack overflow or hard fault:

1. Read the fault log and identify which **thread** was running.
2. Find the matching Kconfig option in the tables above and **increase** that stack size.
3. Rebuild, remeasure, and confirm peaks still fit with margin.

For development builds, ``CONFIG_HW_STACK_PROTECTION`` can help catch overflows earlier at the cost of some overhead.

If reducing stacks, change one option at a time and rerun your measurement workflow (snippet or ``kernel thread stacks``) after each change.