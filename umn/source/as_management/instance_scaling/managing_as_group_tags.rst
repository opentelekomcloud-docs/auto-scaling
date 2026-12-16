:original_name: as_06_0104.html

.. _as_06_0104:

Managing AS Group Tags
======================

Scenarios
---------

If you have many resources of the same type, you can use tags to manage resources flexibly. You can identify specified resources quickly using the tags allocated to them.

Using a tag, you can assign custom data to each AS group. You can organize and manage AS groups, for example, classify AS group resources by usage, owner, or environment.

Each tag contains a key and a value. You can specify the key and value for each tag. A key can be a category associated with certain values, such as usage, owner, and environment.

For example, if you want to distinguish between the test environment and production environment, you can allocate a tag with the key **environment** to each AS group. For the test environment, the key value is **test** and for the production environment, the key value is **production**. You are advised to use one or more groups of consistent tags to manage your AS group resources.

After you allocate a tag to an AS group, the system will automatically add the tag to the instances automatically created in the AS group. If you add a tag to an AS group or modify the tag, the new tag will be added to the ECSs automatically created in the AS group. Creating, deleting, or modifying the tag of an AS group will have no impact on the ECSs in the AS group.

Constraints on Using Tags
-------------------------

You must observe the following rules when using tags:

-  By default, a maximum of 10 tags can be added to each AS group.

-  Each tag contains a key and a value.
-  You can set the tag value to an empty character string.
-  If you delete an AS group, all tags of the group will also be deleted.

Adding Tags to an AS Group
--------------------------

#. Log in to the management console.

#. Click |image1| in the upper left corner to select a region and a project.

#. Under **Computing**, click **Auto Scaling**. In the navigation pane on the left, choose **Instance Scaling**. Then click the **AS Groups** tab.

#. Click the name of the target AS group. The AS group overview page is displayed.

#. Click the **Tags** tab and then click **Add Tag**.

   Set tag parameters as required based on the tag naming rules listed in :ref:`Table 1 <as_06_0104__table1012762612513>`.

#. Click **OK**.

.. _as_06_0104__table1012762612513:

.. table:: **Table 1** Tag naming rules

   +-----------------------+--------------------------------------------------------------------------------------------------------------------------+-----------------------+
   | Parameter             | Requirement                                                                                                              | Example Value         |
   +=======================+==========================================================================================================================+=======================+
   | Tag Key               | -  It cannot be empty.                                                                                                   | Organization          |
   |                       | -  Each key must be unique to the AS group.                                                                              |                       |
   |                       | -  A key can contain a maximum of 36 characters, including only digits, letters, hyphens (-), and underscores (_).       |                       |
   +-----------------------+--------------------------------------------------------------------------------------------------------------------------+-----------------------+
   | Tag Value             | -  It can be an empty string.                                                                                            | Apache                |
   |                       | -  Only one tag value can be added to a tag key.                                                                         |                       |
   |                       | -  A tag value can contain a maximum of 43 characters, including only digits, letters, hyphens (-), and underscores (_). |                       |
   +-----------------------+--------------------------------------------------------------------------------------------------------------------------+-----------------------+

Modifying or Deleting Tags of an AS Group
-----------------------------------------

#. Log in to the management console.
#. Click |image2| in the upper left corner to select a region and a project.
#. Under **Computing**, click **Auto Scaling**. In the navigation pane on the left, choose **Instance Scaling**. Then click the **AS Groups** tab.
#. Click the name of the target AS group. The AS group overview page is displayed.
#. On the **Tags** tab, locate the row that contains the target tag and click **Edit** or **Delete** in the **Operation** column.

   -  Click **Edit** and edit the required parameters based on the rules listed in :ref:`Table 1 <as_06_0104__table1012762612513>`.
   -  Click **Delete** to delete the target tag.

#. Click **OK**.

.. |image1| image:: /_static/images/en-us_image_0000002693041190.png
.. |image2| image:: /_static/images/en-us_image_0000002693041188.png
