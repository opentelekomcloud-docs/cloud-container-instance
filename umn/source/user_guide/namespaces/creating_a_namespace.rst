:original_name: cci_01_0001.html

.. _cci_01_0001:

Creating a Namespace
====================

Namespaces are used to logically divide your resources into different groups, especially in scenarios where a large number of users from multiple teams work on different projects.

CCI provides general computing resources and allows you to create pods with vCPUs for general computing.

.. note::

   -  One account can create a maximum of five namespaces in a region.
   -  When you create a namespace, CCI automatically creates elastic network interfaces in the associated VPC for network management. These network interfaces are reserved and not bound to any instance when the namespace is created. They will be bound to pods during pod creation. On the VPC console, you can see that these network interfaces are displayed as primary network interfaces. They are not bound to any instance and cannot be deleted. Do not manually delete them. If you delete them, the pod networks in the namespace may be abnormal or the pods may fail to be created.

Relationship Between Namespaces and Networks
--------------------------------------------

As shown in :ref:`Figure 1 <cci_01_0001__fig119999112419>`, when a namespace is created, the corresponding networks are created. You can configure one or more subnets of a single VPC for these networks. Containers and other resources created in this namespace will run in the VPC and subnet you select.

If you want to run resources of multiple services in the same VPC, you need to consider network planning, such as subnet CIDR block division and IP address planning.

.. _cci_01_0001__fig119999112419:

.. figure:: /_static/images/en-us_image_0000002517194740.png
   :alt: **Figure 1** Relationship between namespaces and VPC subnets

   **Figure 1** Relationship between namespaces and VPC subnets

Application Scenarios
---------------------

Namespaces can be used to isolate a part of the environment. If you have a large number of projects and personnel, you can create different namespaces based on project attributes. For example, you can create a namespace for production, test, and development, respectively.

.. _cci_01_0001__section940418587214:


Creating a Namespace
--------------------

#. Log in to the CCI console.

#. In the navigation pane, choose **Namespaces**.

#. On the **Namespaces** page, click **Create Namespace** in the upper right corner.

#. Configure basic information.

   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter                         | Description                                                                                                                                     |
   +===================================+=================================================================================================================================================+
   | Namespace Name                    | You can create different namespaces for environment isolation.                                                                                  |
   |                                   |                                                                                                                                                 |
   |                                   | -  The namespace name must be globally unique across all CCI users and cannot duplicate the namespace name of any other user.                   |
   |                                   | -  Enter 1 to 63 characters, starting and ending with a lowercase letter or digit. Only lowercase letters, digits, and hyphens (-) are allowed. |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+

#. (Optional) Specify monitoring settings.

   +----------------+----------------------------------------------------------------+
   | Parameter      | Description                                                    |
   +================+================================================================+
   | AOM (Optional) | If this option is enabled, you need to select an AOM instance. |
   +----------------+----------------------------------------------------------------+

#. Configure the network plane.

   .. table:: **Table 1** Network plane settings

      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Parameter                         | Description                                                                                                                                                                                                                                                                                                                                                       |
      +===================================+===================================================================================================================================================================================================================================================================================================================================================================+
      | VPC                               | Select the VPC where the workloads are running. If no VPC is available, create one first. The VPC cannot be changed after the namespace is created.                                                                                                                                                                                                               |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                   |
      |                                   | Recommended CIDR blocks: 10.0.0.0/8-22, 172.16.0.0/12-22, and 192.168.0.0/16-22                                                                                                                                                                                                                                                                                   |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                   |
      |                                   | .. important::                                                                                                                                                                                                                                                                                                                                                    |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                   |
      |                                   |    NOTICE:                                                                                                                                                                                                                                                                                                                                                        |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                   |
      |                                   |    -  You cannot set the VPC CIDR block and subnet CIDR block to 10.247.0.0/16 because this CIDR block is reserved for workloads. If you select this CIDR block, there may be IP address conflicts, which may result in workload creation failure or service unavailability. If you do not need to access pods through workloads, you can select this CIDR block. |
      |                                   |    -  After the namespace is created, you can choose **Namespaces** in the navigation pane and view the VPC and subnet in the **Subnet** column.                                                                                                                                                                                                                  |
      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | OBS VPCEP                         | When enabled, OBS VPC endpoints are created automatically.                                                                                                                                                                                                                                                                                                        |
      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Subnet                            | Select the subnet where the workloads are running. If no subnet is available, create one first. The subnet cannot be changed after the namespace is created.                                                                                                                                                                                                      |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                   |
      |                                   | -  A certain number of IP addresses (**10** by default) in the subnet will be warmed up for the namespace.                                                                                                                                                                                                                                                        |
      |                                   | -  You can set the number of IP addresses to be warmed up in :ref:`Advanced Settings <cci_01_0001__li9748113803217>`.                                                                                                                                                                                                                                             |
      |                                   | -  If warming up IP addresses for the namespace is enabled, the VPC and subnet can only be deleted after the namespace is deleted.                                                                                                                                                                                                                                |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                   |
      |                                   | .. note::                                                                                                                                                                                                                                                                                                                                                         |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                   |
      |                                   |    Ensure that there are sufficient available IP addresses in the subnet. If IP addresses are insufficient, workload creation will fail.                                                                                                                                                                                                                          |
      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Security Group                    | Select a security group. If no security group is available, create one first. The security group cannot be changed after the namespace is created.                                                                                                                                                                                                                |
      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

#. .. _cci_01_0001__li9748113803217:

   (Optional) Specify advanced settings.

   Each namespace provides an IP pool. You can specify the pool size to reduce the duration for assigning IP addresses and speed up the workload creation.

   For example, 200 pods are running routinely, and 200 IP addresses are required in the IP pool. During peak hours, the IP pool instantly scales out to provide 65,535 IP addresses. After a specified interval (for example, 23 hours), the IP addresses that exceed the pool size (65,535 - 200 = 65,335) will be recycled.

   .. table:: **Table 2** (Optional) Advanced namespace settings

      +-----------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Parameter                         | Description                                                                                                                                                                                                                                                                |
      +===================================+============================================================================================================================================================================================================================================================================+
      | IP Pool Warm-up for Namespace     | -  An IP pool is provided for each namespace, with the number of IP addresses you specify here. IP addresses will be assigned in advance to accelerate workload creation.                                                                                                  |
      |                                   | -  An IP pool can contain a maximum of 65,535 IP addresses.                                                                                                                                                                                                                |
      |                                   | -  When using general-computing pods, you are advised to configure an appropriate size for the IP pool based on service requirements to accelerate workload startup.                                                                                                       |
      |                                   | -  Configure the pre-assigned IP address count carefully. If it exceeds the available IPs in the subnet, other services will be affected.                                                                                                                                  |
      +-----------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | IP Address Recycling Interval (h) | Pre-assigned IP addresses that become idle can be recycled within the duration you specify here.                                                                                                                                                                           |
      |                                   |                                                                                                                                                                                                                                                                            |
      |                                   | .. note::                                                                                                                                                                                                                                                                  |
      |                                   |                                                                                                                                                                                                                                                                            |
      |                                   |    Recycling mechanism:                                                                                                                                                                                                                                                    |
      |                                   |                                                                                                                                                                                                                                                                            |
      |                                   |    -  Recycling time: The **yangtse.io/warm-pool-recycle-interval** field configured on the network determines when the IP addresses can be recycled. If **yangtse.io/warm-pool-recycle-interval** is set to **24**, the IP addresses can only be recycled 24 hours later. |
      |                                   |    -  Recycling rate: A maximum of 50 IP addresses can be recycled at a time. This prevents IP addresses from being repeatedly assigned or released due to fast or frequent recycling.                                                                                     |
      +-----------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

#. Click **OK**.

   You can view the created namespace and the VPC and subnet configured for it.

   By default, CCI creates an agency for users to access peripheral services in the namespace. This agency is encrypted and stored in **aksk-secret**. The encryption and decryption material is stored in **system-preset-aeskey**. These resources are managed by CCI and hidden from the console. You can view them via API, but manual configuration is not recommended.

Deleting a Namespace
--------------------

.. important::

   Deleting a namespace will delete all resources (such as workloads, Services, pods, ConfigMaps, and secrets) related to the namespace.

#. Log in to the CCI console.
#. In the navigation pane, choose **Namespaces**.
#. On the **Namespaces** page, locate the namespace you want to delete and click **Delete** in the **Operation** column. In the **Delete Namespace** dialog box, enter **DELETE** and click **OK**.

   .. note::

      To delete a VPC or subnet, go to the VPC console.
