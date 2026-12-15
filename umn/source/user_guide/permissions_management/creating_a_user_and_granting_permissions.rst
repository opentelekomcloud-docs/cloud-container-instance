:original_name: cci_01_0072.html

.. _cci_01_0072:

Creating a User and Granting Permissions
========================================

This section describes how to use `IAM <https://docs.otc.t-systems.com/identity-access-management/umn/service_overview/what_is_iam.html#iam-01-0026>`__ to implement fine-grained permissions control for your CCI resources. With IAM, you can:

-  Create IAM users for employees based on your enterprise's organizational structure. Each IAM user will have their own security credentials for accessing CCI resources.
-  Grant users only the permissions required to perform a given task based on their job responsibilities.
-  Entrust an account or cloud service to perform efficient O&M on your CCI resources.

If your account does not require individual IAM users, skip this section.

The following is the procedure for granting permissions (see :ref:`Figure 1 <cci_01_0072__fig673713328586>`).

Prerequisites
-------------

You have learned about the permissions supported by CCI.

Process Flow
------------

.. _cci_01_0072__fig673713328586:

.. figure:: /_static/images/en-us_image_0000002568265953.png
   :alt: **Figure 1** Process of granting CCI permissions

   **Figure 1** Process of granting CCI permissions

#. .. _cci_01_0072__li2706103635114:

   `Create a user group and assign permissions <https://docs.otc.t-systems.com/identity-access-management/umn/getting_started/creating_a_user_group_and_assigning_permissions.html#iam-01-0030>`__.

   Create a user group (for example, **Developers**) on the IAM console and assign the **CCI CommonOperations** policy to the group. CCI is a project-level service. When assigning system-defined policies to users, you also need to assign the **IAM ReadOnlyAccess** policy to the users.

#. `Create an IAM user and add it to the user group <https://docs.otc.t-systems.com/identity-access-management/umn/getting_started/creating_a_user_and_adding_the_user_to_a_user_group.html>`__.

   Create a user (for example, **James**) on the IAM console and add the user to the group created in :ref:`1 <cci_01_0072__li2706103635114>`.

#. Log in as the IAM user and verify permissions.

   Log in to the management console as the user you created and verify that the user has the assigned permissions.

   -  Choose **Service List** > **Cloud Container Instance**. In the navigation pane, choose **Workloads**. On the **Deployments** tab, click **Create Deployment**. If the Deployment is created successfully, the **CCI CommonOperations** policy has taken effect.
   -  Choose **Service List** > **Cloud Container Instance**. In the navigation pane, choose **Namespaces**. On the page displayed, click **Create Namespace**. If the namespace cannot be created, the **CCI CommonOperations** policy has taken effect.
