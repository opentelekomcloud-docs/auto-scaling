:original_name: as_06_0101.html

.. _as_06_0101:

Health Check
============

AS provides health check. A health check periodically checks the status of each instance in an AS group and automatically removes unhealthy instances from the group. Then, AS group adds new instances so that the number of instances is the same as the expected number. The health check methods of an AS group include ECS health check and ELB health check.

Constraints
-----------

-  Even when an AS group is disabled, AS still checks the health of instances in the AS group, but does not remove unhealthy instances.

Health Check Methods
--------------------

A health check removes unhealthy instances from an AS group. Then, AS adds new instances to the AS group so that the number of instances is the same as the expected number. There are two types of AS group health checks.

-  **ECS health check**: checks the ECS instance status. If an ECS instance is stopped or deleted, it is considered unhealthy. **ECS health check** is the default health check method for an AS group. The AS group periodically uses the check result to determine the status of each ECS instance in the AS group. If an ECS instance is unhealthy, AS removes the ECS instance from the AS group.

-  **ELB health check**: determines the ECS instance status using a load balancing listener. If the AS group uses load balancers, the health check method can also be **ELB health check**.

   If you add multiple load balancers to an AS group, an ECS instance is considered healthy only when all load balancers detect that the ECS instance is healthy. If any load balancer detects that an ECS instance is unhealthy, the ECS instance will be removed from the AS group.

In both the **ECS health check** and **ELB health check** methods, AS removes unhealthy ECS instances from the AS group. Whether a removed ECS instance will be deleted depends on how the instance was added to the AS group.

For ECS instances automatically added to an AS group during scaling actions, AS removes and deletes them. For instances manually added to an AS group, AS only removes them from the AS group.
