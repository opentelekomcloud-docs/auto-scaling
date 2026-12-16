:original_name: as_06_0106.html

.. _as_06_0106:

Viewing Monitoring Metrics
==========================

Scenarios
---------

The cloud platform provides Cloud Eye to help you obtain the status of your ECS instances. This section describes how to view details of AS group metrics to obtain information about the status of the ECS instances in the AS group.

Prerequisites
-------------

The ECS instance is running properly.

Constraints
-----------

-  If there are no instances in an AS group, only the **Number of Instances** metric is available. Metrics such as **CPU Usage** and **Disks Read Rate** are available only when there are instances in the AS group.
-  Monitoring metrics such as **CPU Usage** and **Disks Read Rate** are not available for ECS instances that are stopped, faulty, or deleted. After such ECS instances restart or recover, the monitoring metrics are available.

Viewing Monitoring Metrics on Auto Scaling
------------------------------------------

#. Log in to the management console.

#. Click |image1| in the upper left corner to select a region and a project.

#. Under **Computing**, click **Auto Scaling**. In the navigation pane on the left, choose **Instance Scaling**. Then click the **AS Groups** tab.

#. Click the name of the target AS group to go to the **Overview** page.

#. Click the **Monitoring** tab to view the monitoring data.

   You can view data of the last one, three, 12, or 24 hours, or last 7 days. If you want to view data for a longer time range, click **View details** to go to the **Cloud Eye** page, hover your mouse over a graph, and click |image2|.

Viewing Monitoring Metrics on Cloud Eye
---------------------------------------

#. Log in to the management console.

#. Click |image3| in the upper left corner to select a region and a project.

#. Under **Management & Deployment**, select **Cloud Eye**.

#. In the navigation pane on the left, choose **Cloud Service Monitoring** > **Auto Scaling**.

#. Locate the row that contains the target AS group and click **View Metric** in the **Operation** column to view monitoring data.

   You can view data of the last one, three, 12, or 24 hours, or last 7 days. Hover your mouse over a graph and click |image4| to view data for a longer time range.

.. note::

   It can take a period of time to obtain and transfer the monitoring data. Therefore, wait for a while and then check the data.

.. |image1| image:: /_static/images/en-us_image_0000002693041190.png
.. |image2| image:: /_static/images/en-us_image_0210500918.png
.. |image3| image:: /_static/images/en-us_image_0210485079.png
.. |image4| image:: /_static/images/en-us_image_0210500918.png
