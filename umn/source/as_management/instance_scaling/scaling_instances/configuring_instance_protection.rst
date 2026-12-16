:original_name: as_04_0107.html

.. _as_04_0107:

Configuring Instance Protection
===============================

Scenarios
---------

To control whether an instance can be removed automatically from an AS group, use instance protection. Once configured, when AS automatically scales in the AS group, the instance that is protected will not be removed.

Prerequisites
-------------

Instance protection does not protect instances from the following:

-  Health check replacement if the instance fails health checks
-  Manual removal

   .. note::

      -  Instance protection does not protect unhealthy instances because such instances cannot provide services.
      -  By default, instance protection does not take effect on the ECSs that are newly created in or added to an AS group.
      -  If an instance is removed from an AS group, its instance protection setting is lost.

Enabling Instance Protection
----------------------------

#. Log in to the management console.

#. Click |image1| in the upper left corner and select the desired region and project.

#. Under **Computing**, click **Auto Scaling**. In the navigation pane on the left, choose **Instance Scaling**. Then click the **AS Groups** tab.

#. Click the name of the target AS group. The AS group overview page is displayed.

#. Click the **Instances** tab. On the instance list page, enable instance protection for target instances. You can enable instance protection for one or more instances at a time.

   **Enabling instance protection for a single instance**: Locate the row that contains the target instance and enable instance protection.

   **Enabling instance protection for multiple instances**: Select multiple target instances and choose **More** > **Enable Instance Protection** above the instance list. In the displayed dialog box, click **OK**.

Disabling Instance Protection
-----------------------------

#. Log in to the management console.

#. Click |image2| in the upper left corner and select the desired region and project.

#. Under **Computing**, click **Auto Scaling**. In the navigation pane on the left, choose **Instance Scaling**. Then click the **AS Groups** tab.

#. Click the name of the target AS group. The AS group overview page is displayed.

#. Click the **Instances** tab. On the instance list page, disable instance protection for target instances. You can disable instance protection for one or more instances at a time.

   **Disabling instance protection for a single instance**: Locate the row that contains the target instance and disable instance protection.

   **Disabling instance protection for multiple instances**: Select multiple target instances and choose **More** > **Disable Instance Protection** above the instance list. In the displayed dialog box, click **OK**.

.. |image1| image:: /_static/images/en-us_image_0210485079.png
.. |image2| image:: /_static/images/en-us_image_0000002727437408.png
