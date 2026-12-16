:original_name: en-us_topic_2019013003.html

.. _en-us_topic_2019013003:

Overview
========

AS policies can trigger scaling actions to adjust bandwidth or the number of instances in an AS group. An AS policy defines what conditions will trigger a scaling action and what action will be triggered. When the trigger conditions are met, a scaling action is performed automatically.

.. note::

   If multiple AS policies are applied to an AS group, a scaling action is triggered as long as any of the AS policies is invoked, provided that the AS policies do not conflict with each other.

   The number of instances in an AS group will never exceed the specified maximum and minimum numbers of instances configured.

Constraints
-----------

A maximum of 50 AS policies can be created for an AS group.

AS Policy Types
---------------

-  Alarm policy: AS automatically adjusts the number of ECS instances in an AS group or sets the number of instances to the configured value when an alarm is generated for a configured metric, such as the CPU usage.
-  Scheduled policy: AS automatically increases or decreases the number of ECS instances in an AS group or sets the number of instances to the configured value at a specified time.
-  Periodic policy: AS automatically increases or decreases the number of ECS instances in an AS group or sets the number of instances to the configured value at a configured interval, such as daily, weekly, and monthly.

Resource Adjustment Modes
-------------------------

.. table:: **Table 1** Supported resource adjustment modes

   +--------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Resource Adjustment Mode | Description                                                                                                                                                                                                                                                                                                                             |
   +==========================+=========================================================================================================================================================================================================================================================================================================================================+
   | Dynamic                  | AS adjusts the number of instances or bandwidth size when an alarm policy is triggered. This mode is suitable for scenarios where workloads are unpredictable. Alarm policies are used to trigger scaling actions based on real-time monitoring data (such as CPU usage) to dynamically adjust the number of instances in the AS group. |
   +--------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Planned                  | AS adjusts the number of instances or bandwidth size when a periodic or scheduled policy is triggered. This mode is suitable for scenarios where workloads are periodic.                                                                                                                                                                |
   +--------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Manual                   | Manually add instances to or remove instances from an AS group, or manually change the expected number of instances to quickly adjust the number of instances in an AS group. This mode is suitable for scenarios with traffic spikes (such as e-commerce promotions) or requiring manual emergency intervention.                       |
   +--------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
