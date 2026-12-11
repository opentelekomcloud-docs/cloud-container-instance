:original_name: cci_01_0005.html

.. _cci_01_0005:

Environment Configuration
=========================

.. _cci_01_0005__section1370153917546:

Creating VPC Endpoints
----------------------

VPC endpoints are required to access services using the 100.x.x.x network segment from within the tenant VPC.

-  To pull images from a repository of SWR Enterprise Edition, you need a VPC endpoint for accessing OBS.
-  To pull images from a public image repository of SWR Basic Edition, you need a VPC endpoint for accessing SWR and a VPC endpoint for accessing OBS in the VPC where the workload is deployed.

   .. note::

      CCI is deployed in multiple clusters based on VPCs. The default route tables of some clusters already contain routes to the CIDR blocks of internal services such as OBS. When pods are scheduled to these clusters, they can directly access OBS to pull images. In this case, images can be pulled successfully even if no VPC endpoint is created. However, pod scheduling locations cannot be guaranteed. To ensure that all pods can pull images stably, you still need to create the corresponding VPC endpoint as required.

#. On the **VPC Endpoints** page, click **Create VPC Endpoint**.

   The **Create VPC Endpoint** page is displayed.

#. Buy a VPC endpoint for accessing SWR.

   a. On the **VPC Endpoints** page, click **Create VPC Endpoint**.

      The **Create VPC Endpoint** page is displayed.

   b. Configure parameters as prompted. For details, see :ref:`Table 1 <cci_01_0005__table5726658203319>`.

      .. _cci_01_0005__table5726658203319:

      .. table:: **Table 1** Parameters for configuring an SWR VPC endpoint

         +-----------------------+-----------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | Parameter             | Example               | Description                                                                                                                                                |
         +=======================+=======================+============================================================================================================================================================+
         | Region                | None                  | Specifies the region where the VPC endpoint will be used to connect a VPC endpoint service.                                                                |
         |                       |                       |                                                                                                                                                            |
         |                       |                       | Resources in different regions cannot communicate with each other over an intranet. Select the nearest region for lower network latency and faster access. |
         +-----------------------+-----------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | Service Category      | Cloud services        | Select **Cloud services**.                                                                                                                                 |
         +-----------------------+-----------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | Service Name          | None                  | This parameter is available only when you select **Cloud services** for **Service Category**.                                                              |
         |                       |                       |                                                                                                                                                            |
         |                       |                       | Search for **swr** and select the target SWR service name.                                                                                                 |
         +-----------------------+-----------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | Service List          | None                  | This parameter is available only when you select **Find a service by name** for **Service Category**.                                                      |
         +-----------------------+-----------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | VPC                   | None                  | The VPC where the target VPC endpoint is deployed.                                                                                                         |
         +-----------------------+-----------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | Tag                   | example_key1          | The tag that is used to classify and identify the VPC endpoint.                                                                                            |
         |                       |                       |                                                                                                                                                            |
         |                       | example_value1        | The tag settings can be modified after the VPC endpoint is created                                                                                         |
         +-----------------------+-----------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------+

      .. table:: **Table 2** Tag requirements for VPC endpoints

         +-----------------------------------+--------------------------------------------------------------------------------------+
         | Parameter                         | Requirement                                                                          |
         +===================================+======================================================================================+
         | Tag key                           | -  Cannot be left blank.                                                             |
         |                                   | -  Must be unique for each resource.                                                 |
         |                                   | -  Can contain a maximum of 128 characters.                                          |
         |                                   | -  Can contain only digits, letters, hyphens (-), underscores (_), and at signs (@). |
         +-----------------------------------+--------------------------------------------------------------------------------------+
         | Tag value                         | -  Can be left blank.                                                                |
         |                                   | -  Can contain a maximum of 255 characters.                                          |
         |                                   | -  Can contain only digits, letters, hyphens (-), underscores (_), and at signs (@). |
         +-----------------------------------+--------------------------------------------------------------------------------------+

   c. Confirm the configuration and click **Create Now**.

      -  Confirm the specifications and click **Submit**.
      -  If any parameter is incorrect, click **Previous**, modify it as needed, and click **Submit**.

#. Buy a VPC endpoint for accessing OBS.

   a. On the **VPC Endpoints** page, click **Create VPC Endpoint**.

      The **Create VPC Endpoint** page is displayed.

   b. Configure parameters as prompted.

      -  **Region**: Select a region as needed.
      -  **Service Category**: Set it to **Find a service by name**. You can obtain the name of the VPC endpoint service for OBS by submitting a service ticket. Enter the service name and click **Verify** to confirm that the service name is correct.
      -  **VPC**: Select the VPC where the workload is located. When you create a VPC endpoint for a VPC endpoint service of the gateway type, **Route Table** is displayed. You are advised to select all route tables. Otherwise, the network may be unreachable.

      Specify other parameters as needed.

      .. table:: **Table 3** VPC endpoint parameters

         +-----------------------+------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | Parameter             | Example                | Description                                                                                                                                                |
         +=======================+========================+============================================================================================================================================================+
         | Region                | None                   | Specifies the region where the VPC endpoint will be used to connect a VPC endpoint service.                                                                |
         |                       |                        |                                                                                                                                                            |
         |                       |                        | Resources in different regions cannot communicate with each other over an intranet. Select the nearest region for lower network latency and faster access. |
         +-----------------------+------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | Service Category      | Find a service by name | Select **Find a service by name** when you buy a VPC endpoint for accessing OBS.                                                                           |
         +-----------------------+------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | VPC                   | None                   | The VPC where the target VPC endpoint is deployed.                                                                                                         |
         +-----------------------+------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | Tag                   | example_key1           | The tag that is used to classify and identify the VPC endpoint.                                                                                            |
         |                       |                        |                                                                                                                                                            |
         |                       | example_value1         | The tag settings can be modified after the VPC endpoint is created                                                                                         |
         +-----------------------+------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------+

      .. table:: **Table 4** Tag requirements for VPC endpoints

         +-----------------------------------+--------------------------------------------------------------------------------------+
         | Parameter                         | Requirement                                                                          |
         +===================================+======================================================================================+
         | Tag key                           | -  Cannot be left blank.                                                             |
         |                                   | -  Must be unique for each resource.                                                 |
         |                                   | -  Can contain a maximum of 128 characters.                                          |
         |                                   | -  Can contain only digits, letters, hyphens (-), underscores (_), and at signs (@). |
         +-----------------------------------+--------------------------------------------------------------------------------------+
         | Tag value                         | -  Can be left blank.                                                                |
         |                                   | -  Can contain a maximum of 255 characters.                                          |
         |                                   | -  Can contain only digits, letters, hyphens (-), underscores (_), and at signs (@). |
         +-----------------------------------+--------------------------------------------------------------------------------------+

   c. Confirm the configuration and click **Create Now**.

      -  Confirm the specifications and click **Submit**.
      -  If any parameter is incorrect, click **Previous**, modify it as needed, and click **Submit**.

#. Purchase a cloud service API VPC endpoint.

   a. On the **VPC Endpoints** page, click **Create VPC Endpoint**.

      The **Create VPC Endpoint** page is displayed.

   b. Configure parameters as prompted.

      -  **Region**: Select a region as needed.
      -  Select **Cloud services** for **Service Category**, and search for and select the target service. For example, enter **swr-api** to search for SWR.
      -  **VPC**: Select the VPC where the workload is located.
      -  **Subnet**: Select the subnet where the workload is located.

      Specify other parameters as needed.

      .. table:: **Table 5** VPC endpoint parameters

         +-----------------------+-----------------------+--------------------------------------------------------------------------------------------------------------------------------------------+
         | Parameter             | Example               | Description                                                                                                                                |
         +=======================+=======================+============================================================================================================================================+
         | Region                | None                  | The region where the VPC endpoint is located.                                                                                              |
         |                       |                       |                                                                                                                                            |
         |                       |                       | Resources in different regions cannot communicate over an intranet. Select the nearest region for lower network latency and faster access. |
         +-----------------------+-----------------------+--------------------------------------------------------------------------------------------------------------------------------------------+
         | Service Category      | Cloud services        | Select **Cloud services** when purchasing an API VPC endpoint.                                                                             |
         +-----------------------+-----------------------+--------------------------------------------------------------------------------------------------------------------------------------------+
         | Service List          | None                  | This parameter is available only when you select **Cloud services** for **Service Category**.                                              |
         |                       |                       |                                                                                                                                            |
         |                       |                       | VPC endpoint services have been pre-created by operations personnel. Select the desired one.                                               |
         +-----------------------+-----------------------+--------------------------------------------------------------------------------------------------------------------------------------------+
         | VPC                   | None                  | The VPC where the target VPC endpoint is deployed.                                                                                         |
         +-----------------------+-----------------------+--------------------------------------------------------------------------------------------------------------------------------------------+
         | Tag                   | example_key1          | The tag that is used to classify and identify the VPC endpoint.                                                                            |
         |                       |                       |                                                                                                                                            |
         |                       | example_value1        | The tag settings can be modified after the VPC endpoint is created.                                                                        |
         +-----------------------+-----------------------+--------------------------------------------------------------------------------------------------------------------------------------------+

      .. table:: **Table 6** Tag requirements for VPC endpoints

         +-----------------------------------+--------------------------------------------------------------------------------------+
         | Parameter                         | Requirement                                                                          |
         +===================================+======================================================================================+
         | Tag key                           | -  Cannot be left blank.                                                             |
         |                                   | -  Must be unique for each resource.                                                 |
         |                                   | -  Can contain a maximum of 128 characters.                                          |
         |                                   | -  Can contain only digits, letters, hyphens (-), underscores (_), and at signs (@). |
         +-----------------------------------+--------------------------------------------------------------------------------------+
         | Tag value                         | -  Can be left blank.                                                                |
         |                                   | -  Can contain a maximum of 255 characters.                                          |
         |                                   | -  Can contain only digits, letters, hyphens (-), underscores (_), and at signs (@). |
         +-----------------------------------+--------------------------------------------------------------------------------------+

   c. Confirm the configuration and click **Create Now**.

      -  Confirm the specifications and click **Submit**.
      -  If any parameter is incorrect, click **Previous**, modify it as needed, and click **Submit**.

#. Click **Back to VPC Endpoint List** after the task is submitted.

#. View the endpoint details by clicking each endpoint ID.

Logging In to the CCI Console
-----------------------------

Log in to the CCI console and grant CCI the permissions to access other cloud services.

#. Log in to the CCI console.

#. If you are logging in to the CCI console for the first time, click **Agree** to grant CCI the permissions to access other cloud services.

   After the permissions are granted, an agency named **cci_admin_trust** is created. You can view the agency on the IAM console.

   .. note::

      CCI does not allow you to create resources in sub-projects.

.. _cci_01_0005__section1593133403517:

(Optional) Uploading Images
---------------------------

The cloud platform provides the SWR service for you to upload container images to an image repository so that you can easily pull these images when creating workloads in CCI. For details about how to upload images, see `Uploading an Image Through the Client <https://docs.otc.t-systems.com/software-repository-container/umn/image_management/uploading_an_image_through_the_client.html>`__.
