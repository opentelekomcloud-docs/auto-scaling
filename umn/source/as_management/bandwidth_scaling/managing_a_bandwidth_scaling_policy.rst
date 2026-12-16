:original_name: as_05_0103.html

.. _as_05_0103:

Managing a Bandwidth Scaling Policy
===================================

Scenarios
---------

You can adjust the bandwidth through a bandwidth scaling policy.

This section describes how to manage bandwidth scaling policies, including enabling, disabling, modifying, deleting, and immediately executing a bandwidth scaling policy.

.. note::

   The bandwidth scaling policy configured for a released EIP still occupies the policy quota. Only accounts and IAM users with global permissions can manage the bandwidth scaling policy. IAM users whose permissions are limited to specific enterprise projects cannot manage the policy.

Enabling a Bandwidth Scaling Policy
-----------------------------------

A bandwidth scaling policy can be enabled only when its status is **Disabled**.

#. Log in to the management console.

#. Click |image1| in the upper left corner to select a region and a project.

#. Under **Computing**, click **Auto Scaling**. In the navigation pane on the left, choose **Bandwidth Scaling**.

#. Enable a bandwidth scaling policy using either of the following methods:

   Method 1: Choose **Bandwidth Scaling** from the left navigation pane. In the bandwidth scaling policy list, locate the row that contains the target bandwidth scaling policy and click **Enable** in the **Operation** column.

#. In the displayed dialog box, click **OK**.

Disabling a Bandwidth Scaling Policy
------------------------------------

A bandwidth scaling policy can be disabled only when its status is **Enabled**.

#. Log in to the management console.
#. Click |image2| in the upper left corner to select a region and a project.
#. Under **Computing**, click **Auto Scaling**. In the navigation pane on the left, choose **Bandwidth Scaling**.
#. On the **Bandwidth Scaling** page, in the bandwidth scaling policy list, locate the row that contains the target bandwidth scaling policy and click **Disable** in the **Operation** column.
#. In the displayed dialog box, click **OK**.

   .. note::

      After a bandwidth scaling policy is disabled, its status changes to **Disabled**. AS does not automatically trigger any scaling action based on a **Disabled** bandwidth scaling policy.

Modifying a Bandwidth Scaling Policy
------------------------------------

#. Log in to the management console.
#. Click |image3| in the upper left corner to select a region and a project.

3. Under **Computing**, click **Auto Scaling**. In the navigation pane on the left, choose **Bandwidth Scaling**.

4. Modify a bandwidth scaling policy using either of the following methods:

   Method 1: On the **Bandwidth Scaling** page, in the bandwidth scaling policy list, locate the row that contains the target bandwidth scaling policy and choose **More** > **Modify** in the **Operation** column.

   Method 2: On the **Bandwidth Scaling** page, in the bandwidth scaling policy list, click the name of the target bandwidth scaling policy. On the displayed page, click **Modify** in the upper right corner.

5. In the displayed dialog box, modify the parameters.

   You can modify parameters of a bandwidth scaling policy, including **Policy Name**, **EIP**, **Policy Type**, **Scaling Action**, and **Cooldown Period**.

6. Click **OK**.

.. note::

   A bandwidth scaling policy which is being executed cannot be modified.

Deleting a Bandwidth Scaling Policy
-----------------------------------

#. Log in to the management console.
#. Click |image4| in the upper left corner to select a region and a project.
#. Under **Computing**, click **Auto Scaling**. In the navigation pane on the left, choose **Bandwidth Scaling**.
#. Delete a single bandwidth scaling policy or multiple bandwidth scaling policies in batches.

   -  **Deleting a single bandwidth scaling policy**: On the **Bandwidth Scaling** page, in the bandwidth scaling policy list, locate the row that contains the target bandwidth scaling policy and choose **More** > **Delete** in the **Operation** column.
   -  **Deleting multiple bandwidth scaling policies in batches**: On the **Bandwidth Scaling** page, in the bandwidth scaling policy list, select multiple bandwidth scaling policies and click **Delete** above the list.
   -  In the displayed dialog box, click **OK**.

.. note::

   -  You can delete a bandwidth scaling policy when you no longer need it. If the policy is temporarily unneeded, you are advised to disable it rather than delete it.
   -  A bandwidth scaling policy can be deleted only when it is not being executed.

Executing a Bandwidth Scaling Policy
------------------------------------

By executing a bandwidth scaling policy, you can immediately adjust the bandwidth to that configured in the bandwidth scaling policy, instead of having to wait until the trigger condition is met.

#. Log in to the management console.

#. Click |image5| in the upper left corner to select a region and a project.

#. Under **Computing**, click **Auto Scaling**. In the navigation pane on the left, choose **Bandwidth Scaling**.

#. Execute a bandwidth scaling policy using either of the following methods:

   Method 1: On the **Bandwidth Scaling** page, in the bandwidth scaling policy list, locate the row that contains the target bandwidth scaling policy and click **Execute Now** in the **Operation** column.

   Method 2: On the **Bandwidth Scaling** page, in the bandwidth scaling policy list, click the name of the target bandwidth scaling policy. On the displayed page, click **Execute Now** in the upper right corner.

#. In the displayed dialog box, click **OK**.

.. note::

   -  A bandwidth scaling policy can be executed only when the policy is enabled and no other bandwidth scaling policy is being executed.
   -  Executing a bandwidth scaling policy does not affect automatic adjustment of the bandwidth when the trigger condition of the policy is met.

.. |image1| image:: /_static/images/en-us_image_0210485079.png
.. |image2| image:: /_static/images/en-us_image_0210485079.png
.. |image3| image:: /_static/images/en-us_image_0210485079.png
.. |image4| image:: /_static/images/en-us_image_0210485079.png
.. |image5| image:: /_static/images/en-us_image_0210485079.png
