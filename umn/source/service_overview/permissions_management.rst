:original_name: cci_03_1008.html

.. _cci_03_1008:

Permissions Management
======================

If you need to assign different permissions to employees in your enterprise to access your CCI resources, Identity and Access Management (IAM) is a good choice for fine-grained permissions management. IAM provides identity authentication, permissions management, and access control, enabling secure access to your cloud resources.

With IAM, you can use your account to create IAM users, and assign permissions to the users to control their access to specific resources. For example, some software developers in your enterprise need to use CCI resources but should not be allowed to delete the resources or perform any other high-risk operations. In this scenario, you can create IAM users for the software developers and grant them only the permissions required for using CCI resources.

If your account does not require individual IAM users for permissions management, skip this section.

CCI Permissions
---------------

By default, new IAM users do not have permissions assigned. You need to add a user to one or more groups, and attach permissions policies or roles to these groups. Users inherit permissions from the groups to which they are added and can perform specified operations on cloud services based on the permissions.

CCI is a project-level service deployed and accessed in specific regions. To assign CCI permissions to a user group, specify the scope as region-specific projects and select projects for the permissions to take effect. If **All projects** is selected, the permissions will take effect for the user group in all region-specific projects. When accessing CCI, the users need to switch to a region where they have been authorized to use this service.

You can grant users permissions by using roles and policies.

-  Roles: A type of coarse-grained authorization mechanism that defines permissions related to user responsibilities. This mechanism provides only a limited number of service-level roles for authorization. Cloud services depend on each other. When using roles to assign permissions, you also need to assign dependent roles. However, roles are not an ideal choice for fine-grained authorization and secure access control.
-  Policies: A type of fine-grained authorization mechanism that defines permissions required to perform operations on specific cloud resources under certain conditions. This mechanism allows for more flexible policy-based authorization, meeting requirements for least privilege access. For example, you can grant IAM users only the permissions for managing a certain type of CCI resources. Most policies define permissions based on APIs.

:ref:`Table 1 <cci_03_1008__table1409182914134>` lists all the system-defined roles and policies supported by CCI. System-defined policies in role- or policy-based authorization are not interoperable with those in identity policy-based authorization.

.. _cci_03_1008__table1409182914134:

.. table:: **Table 1** System-defined roles and policies supported by CCI

   +----------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+
   | Role/Policy Name     | Description                                                                                                                                                                 | Type                  |
   +======================+=============================================================================================================================================================================+=======================+
   | CCI FullAccess       | Full permissions for CCI. Users granted these permissions can create, delete, query, and update all CCI resources.                                                          | System-defined policy |
   +----------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+
   | CCI ReadOnlyAccess   | Read-only permissions for CCI. Users granted these permissions can only view CCI resources.                                                                                 | System-defined policy |
   +----------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+
   | CCI CommonOperations | Common user permissions for CCI. Users granted these permissions can perform all operations except creating, deleting, and modifying networks, and resources in namespaces. | System-defined policy |
   +----------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+
   | CCI Administrator    | Administrator permissions for CCI. Users granted these permissions can create, delete, query, and update all CCI resources.                                                 | System-defined role   |
   +----------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+

:ref:`Table 2 <cci_03_1008__table65762630>` lists the permissions granted by a CCI FullAccess policy.

.. _cci_03_1008__table65762630:

.. table:: **Table 2** Permissions granted by a CCI FullAccess policy

   +--------------+---------------------------------------------------------------------+
   | Action       | Description                                                         |
   +==============+=====================================================================+
   | cci:``*``:\* | Perform all operations on CCI.                                      |
   +--------------+---------------------------------------------------------------------+
   | vpc:``*``:\* | Perform all operations on Virtual Private Cloud (VPC).              |
   +--------------+---------------------------------------------------------------------+
   | elb:``*``:\* | Perform all operations on Elastic Load Balance (ELB).               |
   +--------------+---------------------------------------------------------------------+
   | sfs:``*``:\* | Perform all operations on Scalable File Service (SFS).              |
   +--------------+---------------------------------------------------------------------+
   | obs:``*``:\* | Perform all operations on Object Storage Service (OBS).             |
   +--------------+---------------------------------------------------------------------+
   | evs:``*``:\* | Perform all operations on Elastic Volume Service (EVS).             |
   +--------------+---------------------------------------------------------------------+
   | aom:``*``:\* | Perform all operations on Application Operations Management (AOM).  |
   +--------------+---------------------------------------------------------------------+
   | apm:``*``:\* | Perform all operations on Application Performance Management (APM). |
   +--------------+---------------------------------------------------------------------+
   | swr:``*``:\* | Perform all operations on SoftWare Repository for Container (SWR).  |
   +--------------+---------------------------------------------------------------------+
   | nat:``*``:\* | Perform all operations on NAT Gateway.                              |
   +--------------+---------------------------------------------------------------------+
   | kms:cmk:\*   | Perform all operations on Key Management Service (KMS).             |
   +--------------+---------------------------------------------------------------------+

:ref:`Table 3 <cci_03_1008__table11562191511348>` lists the permissions granted by a CCI ReadOnlyAccess policy.

.. _cci_03_1008__table11562191511348:

.. table:: **Table 3** Permissions granted by a CCI ReadOnlyAccess policy

   =============== ==============================================
   Action          Description
   =============== ==============================================
   cci:``*``:get   Query details about all CCI resources.
   cci:``*``:list  List all CCI resources.
   vpc:``*``:get   Query details about all VPC resources.
   vpc:``*``:list  List all VPC resources.
   ecs:``*``:get   Query details about all ECS resources.
   ecs:``*``:list  List all ECS resources.
   elb:``*``:get   Query details about all ELB resources.
   elb:``*``:list  List all ELB resources.
   sfs:``*``:get\* Query details about all SFS resources.
   sfs:``*``:list  List all SFS resources.
   obs:``*``:get\* Query details about all OBS resources.
   obs:``*``:list  List all OBS resources.
   evs:``*``:get\* Query details about all EVS resources.
   evs:``*``:list  List all EVS resources.
   aom:``*``:get   Query details about all AOM resources.
   aom:``*``:list  List all AOM resources.
   amp:``*``:get   Query details about all APM resources.
   apm:``*``:list  List all APM resources.
   swr:``*``:get   Query details about all SWR resources.
   swr:``*``:list  List all SWR resources.
   nat:``*``:get   Query details about all NAT Gateway resources.
   nat:``*``:list  List all NAT Gateway resources.
   kms:cmk:get     Query key information.
   kms:cmk:list    List all keys.
   =============== ==============================================

:ref:`Table 4 <cci_03_1008__table16111512108>` lists the permissions granted by a CCI CommonOperations policy.

.. _cci_03_1008__table16111512108:

.. table:: **Table 4** Permissions granted by a CCI CommonOperations policy

   +-----------------------------+----------------------------------------------------+
   | Action                      | Description                                        |
   +=============================+====================================================+
   | cci:namespace:get           | Query namespace details.                           |
   +-----------------------------+----------------------------------------------------+
   | cci:namespace:list          | List all namespaces.                               |
   +-----------------------------+----------------------------------------------------+
   | cci:network:get             | Query network details.                             |
   +-----------------------------+----------------------------------------------------+
   | cci:network:list            | List networks.                                     |
   +-----------------------------+----------------------------------------------------+
   | cci:namespaceSubResource:\* | Perform all operations on resources in namespaces. |
   +-----------------------------+----------------------------------------------------+
   | cci:addonTemplate:\*        | Perform all operations on add-on templates.        |
   +-----------------------------+----------------------------------------------------+
   | cci:addonInstance:\*        | Perform all operations on add-on pods.             |
   +-----------------------------+----------------------------------------------------+
   | vpc:``*``:\*                | Perform all operations on VPC.                     |
   +-----------------------------+----------------------------------------------------+
   | elb:``*``:\*                | Perform all operations on ELB.                     |
   +-----------------------------+----------------------------------------------------+
   | sfs:``*``:\*                | Perform all operations on SFS.                     |
   +-----------------------------+----------------------------------------------------+
   | obs:``*``:\*                | Perform all operations on OBS.                     |
   +-----------------------------+----------------------------------------------------+
   | evs:``*``:\*                | Perform all operations on EVS.                     |
   +-----------------------------+----------------------------------------------------+
   | aom:``*``:\*                | Perform all operations on AOM.                     |
   +-----------------------------+----------------------------------------------------+
   | apm:``*``:\*                | Perform all operations on APM.                     |
   +-----------------------------+----------------------------------------------------+
   | swr:``*``:\*                | Perform all operations on SWR.                     |
   +-----------------------------+----------------------------------------------------+
   | nat:``*``:\*                | Perform all operations on NAT Gateway.             |
   +-----------------------------+----------------------------------------------------+
   | kms:cmk:\*                  | Perform all operations on KMS.                     |
   +-----------------------------+----------------------------------------------------+

:ref:`Table 5 <cci_03_1008__en-us_topic_0000001728689217_table126113571055>` lists the common operations supported by system-defined permissions for CCI.

.. _cci_03_1008__en-us_topic_0000001728689217_table126113571055:

.. table:: **Table 5** Common operations supported by system-defined permissions

   +---------------------------------+---------------+-------------------+----------------------+
   | Operation                       | CCIFullAccess | CCIReadOnlyAccess | CCI CommonOperations |
   +=================================+===============+===================+======================+
   | Creating a namespace            | Y             | x                 | x                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Deleting a namespace            | Y             | x                 | x                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Listing namespaces              | Y             | Y                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Querying namespace details      | Y             | Y                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Creating a network              | Y             | x                 | x                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Deleting networks               | Y             | x                 | x                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Listing networks                | Y             | Y                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Querying network details        | Y             | Y                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Updating a network              | Y             | x                 | x                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Creating a pod                  | Y             | x                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Deleting pods                   | Y             | x                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Listing pods                    | Y             | Y                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Querying pod details            | Y             | Y                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Updating a pod                  | Y             | x                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Running commands in a pod       | Y             | x                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Querying pod logs               | Y             | Y                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Creating a ConfigMap            | Y             | x                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Deleting a ConfigMap            | Y             | x                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Listing ConfigMaps              | Y             | Y                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Querying ConfigMap details      | Y             | Y                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Updating a ConfigMap            | Y             | x                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Creating a secret               | Y             | x                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Deleting a secret               | Y             | x                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Listing secrets                 | Y             | Y                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Querying secret details         | Y             | Y                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Updating a secret               | Y             | x                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Creating a Service              | Y             | x                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Deleting a Service              | Y             | x                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Listing Services                | Y             | Y                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Querying Service details        | Y             | Y                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Updating a Service              | Y             | x                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Creating a Deployment           | Y             | x                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Deleting a Deployment           | Y             | x                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Listing Deployments             | Y             | Y                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Querying Deployment details     | Y             | Y                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Updating a Deployment           | Y             | x                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Creating an HPA policy          | Y             | x                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Deleting an HPA policy          | Y             | x                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Listing HPA policies            | Y             | Y                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Querying HPA policy details     | Y             | Y                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Updating an HPA policy          | Y             | x                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Creating a PV                   | Y             | x                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Deleting a PV                   | Y             | x                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Listing PVs                     | Y             | Y                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Querying PV details             | Y             | Y                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Updating a PV                   | Y             | x                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Creating a PVC                  | Y             | x                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Deleting a PVC                  | Y             | x                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Listing PVCs                    | Y             | Y                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Querying PVC details            | Y             | Y                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Updating a PVC                  | Y             | x                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Listing storage classes         | Y             | Y                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Creating an image snapshot      | Y             | x                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Deleting an image snapshot      | Y             | x                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Listing image snapshots         | Y             | Y                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+
   | Querying image snapshot details | Y             | Y                 | Y                    |
   +---------------------------------+---------------+-------------------+----------------------+

CCI supports authorization with identity policies. :ref:`Table 6 <cci_03_1008__en-us_topic_0000001728689217_table25652039101120>` lists all system-defined identity policies for CCI with identity policy-based authorization. System-defined policies in identity policy-based authorization are not interoperable with those in role- or policy-based authorization.

.. _cci_03_1008__en-us_topic_0000001728689217_table25652039101120:

.. table:: **Table 6** System-defined identity policies for CCI

   +----------------------+-------------------------------+--------------------------------+
   | Identity Policy Name | Description                   | Type                           |
   +======================+===============================+================================+
   | CCIFullAccessPolicy  | Full permissions for CCI      | System-defined identity policy |
   +----------------------+-------------------------------+--------------------------------+
   | CCIReadOnlyPolicy    | Read-only permissions for CCI | System-defined identity policy |
   +----------------------+-------------------------------+--------------------------------+

The following table lists the permissions of the CCIFullAccessPolicy identity policy.

.. table:: **Table 7** Permissions assigned by CCIFullAccessPolicy

   +-------------------------------+------------------------------------------------------------------+
   | Action                        | Description                                                      |
   +===============================+==================================================================+
   | cci:``*``:\*                  | Perform all operations on CCI.                                   |
   +-------------------------------+------------------------------------------------------------------+
   | vpc:subnets:create            | Create a VPC subnet.                                             |
   +-------------------------------+------------------------------------------------------------------+
   | vpc:subnets:get               | Query VPC subnet details.                                        |
   +-------------------------------+------------------------------------------------------------------+
   | vpc:subnets:update            | Update a VPC subnet.                                             |
   +-------------------------------+------------------------------------------------------------------+
   | vpc:subnets:delete            | Delete a VPC subnet.                                             |
   +-------------------------------+------------------------------------------------------------------+
   | vpc:vpcs:create               | Create a VPC.                                                    |
   +-------------------------------+------------------------------------------------------------------+
   | vpc:vpcs:get                  | Query VPC details.                                               |
   +-------------------------------+------------------------------------------------------------------+
   | vpc:vpcs:list                 | List VPCs.                                                       |
   +-------------------------------+------------------------------------------------------------------+
   | vpc:vpcs:update               | Update a VPC.                                                    |
   +-------------------------------+------------------------------------------------------------------+
   | vpc:vpcs:delete               | Delete a VPC.                                                    |
   +-------------------------------+------------------------------------------------------------------+
   | vpc:ports:get                 | Query VPC port details.                                          |
   +-------------------------------+------------------------------------------------------------------+
   | vpc:ports:list                | List VPC ports.                                                  |
   +-------------------------------+------------------------------------------------------------------+
   | vpc:quotas:list               | List VPC resource quotas.                                        |
   +-------------------------------+------------------------------------------------------------------+
   | vpc:securityGroups:get        | Query security group details.                                    |
   +-------------------------------+------------------------------------------------------------------+
   | vpc:securityGroupRules:get    | Query security group rule details.                               |
   +-------------------------------+------------------------------------------------------------------+
   | swr:namespace:list\*          | (SWR Shared Edition) List organizations.                         |
   +-------------------------------+------------------------------------------------------------------+
   | swr:namespace:get\*           | (SWR Shared Edition) Query organization permissions and details. |
   +-------------------------------+------------------------------------------------------------------+
   | swr:repo:list\*               | (SWR Shared Edition) List all image resources.                   |
   +-------------------------------+------------------------------------------------------------------+
   | swr:repo:get\*                | (SWR Shared Edition) Query details about all image resources.    |
   +-------------------------------+------------------------------------------------------------------+
   | swr:repo:download             | (SWR Shared Edition) Download images.                            |
   +-------------------------------+------------------------------------------------------------------+
   | swr::listQuotas               | (SWR Shared Edition) List quotas.                                |
   +-------------------------------+------------------------------------------------------------------+
   | swr::getDomainOverview        | (SWR Shared Edition) Query the tenant resource overview.         |
   +-------------------------------+------------------------------------------------------------------+
   | swr::getDomainResourceReports | (SWR Shared Edition) Query tenant resource statistics.           |
   +-------------------------------+------------------------------------------------------------------+
   | swr:instance:get\*            | Query details about all SWR instance resources.                  |
   +-------------------------------+------------------------------------------------------------------+
   | swr:instance:list\*           | List all SWR instance resources.                                 |
   +-------------------------------+------------------------------------------------------------------+

.. table:: **Table 8** Permissions assigned by CCIReadOnlyPolicy

   +-------------------------------+------------------------------------------------------------------+
   | Action                        | Description                                                      |
   +===============================+==================================================================+
   | cci:``*``:get\*               | Query details about all CCI resources.                           |
   +-------------------------------+------------------------------------------------------------------+
   | cci:``*``:list\*              | List all CCI resources.                                          |
   +-------------------------------+------------------------------------------------------------------+
   | vpc:subnets:get               | Query VPC subnet details.                                        |
   +-------------------------------+------------------------------------------------------------------+
   | vpc:vpcs:get                  | Query VPC details.                                               |
   +-------------------------------+------------------------------------------------------------------+
   | vpc:vpcs:list                 | List VPCs.                                                       |
   +-------------------------------+------------------------------------------------------------------+
   | vpc:ports:get                 | Query VPC port details.                                          |
   +-------------------------------+------------------------------------------------------------------+
   | vpc:ports:list                | List VPC ports.                                                  |
   +-------------------------------+------------------------------------------------------------------+
   | vpc:quotas:list               | Query VPC resource quotas.                                       |
   +-------------------------------+------------------------------------------------------------------+
   | vpc:securityGroups:get        | Query security group details.                                    |
   +-------------------------------+------------------------------------------------------------------+
   | vpc:securityGroupRules:get    | Query security group rule details.                               |
   +-------------------------------+------------------------------------------------------------------+
   | swr:namespace:list\*          | (SWR Shared Edition) List organizations.                         |
   +-------------------------------+------------------------------------------------------------------+
   | swr:namespace:get\*           | (SWR Shared Edition) Query organization permissions and details. |
   +-------------------------------+------------------------------------------------------------------+
   | swr:repo:list\*               | (SWR Shared Edition) List all image resources.                   |
   +-------------------------------+------------------------------------------------------------------+
   | swr:repo:get\*                | (SWR Shared Edition) Query details about all image resources.    |
   +-------------------------------+------------------------------------------------------------------+
   | swr:repo:download             | (SWR Shared Edition) Download images.                            |
   +-------------------------------+------------------------------------------------------------------+
   | swr::listQuotas               | (SWR Shared Edition) Query quotas.                               |
   +-------------------------------+------------------------------------------------------------------+
   | swr::getDomainOverview        | (SWR Shared Edition) Query the tenant resource overview.         |
   +-------------------------------+------------------------------------------------------------------+
   | swr::getDomainResourceReports | (SWR Shared Edition) Query tenant resource statistics.           |
   +-------------------------------+------------------------------------------------------------------+
   | swr:instance:get\*            | Query details about all SWR instance resources.                  |
   +-------------------------------+------------------------------------------------------------------+
   | swr:instance:list\*           | List all SWR instance resources.                                 |
   +-------------------------------+------------------------------------------------------------------+

:ref:`Table 9 <cci_03_1008__en-us_topic_0000001728689217_table753219213146>` lists the common operations supported by system-defined identity policies for CCI.

.. _cci_03_1008__en-us_topic_0000001728689217_table753219213146:

.. table:: **Table 9** Common operations supported by system-defined identity policies

   =============================== =================== =================
   Operation                       CCIFullAccessPolicy CCIReadOnlyPolicy
   =============================== =================== =================
   Creating a namespace            Y                   x
   Deleting a namespace            Y                   x
   Listing namespaces              Y                   Y
   Querying namespace details      Y                   Y
   Creating a network              Y                   x
   Deleting a network              Y                   x
   Listing networks                Y                   Y
   Querying network details        Y                   Y
   Updating a network              Y                   x
   Creating a pod                  Y                   x
   Deleting a pod                  Y                   x
   Listing pods                    Y                   Y
   Querying pod details            Y                   Y
   Updating a pod                  Y                   x
   Running commands in a pod       Y                   x
   Querying pod logs               Y                   x
   Creating a ConfigMap            Y                   x
   Deleting a ConfigMap            Y                   x
   Listing ConfigMaps              Y                   Y
   Querying ConfigMap details      Y                   Y
   Updating a ConfigMap            Y                   x
   Creating a secret               Y                   x
   Deleting a secret               Y                   x
   Listing secrets                 Y                   Y
   Querying secret details         Y                   Y
   Updating a secret               Y                   x
   Creating a Service              Y                   x
   Deleting a Service              Y                   x
   Listing Services                Y                   Y
   Querying Service details        Y                   Y
   Updating a Service              Y                   x
   Creating a Deployment           Y                   x
   Deleting a Deployment           Y                   x
   Listing Deployments             Y                   Y
   Querying Deployment details     Y                   Y
   Updating a Deployment           Y                   x
   Creating an HPA policy          Y                   x
   Deleting an HPA policy          Y                   x
   Listing HPA policies            Y                   Y
   Querying HPA policy details     Y                   Y
   Updating an HPA policy          Y                   x
   Creating a PV                   Y                   x
   Deleting a PV                   Y                   x
   Listing PVs                     Y                   Y
   Querying PV details             Y                   Y
   Updating a PV                   Y                   x
   Creating a PVC                  Y                   x
   Deleting a PVC                  Y                   x
   Listing PVCs                    Y                   Y
   Querying PVC details            Y                   Y
   Updating a PVC                  Y                   x
   Listing storage classes         Y                   Y
   Creating an image snapshot      Y                   x
   Deleting an image snapshot      Y                   x
   Listing image snapshots         Y                   Y
   Querying image snapshot details Y                   Y
   =============================== =================== =================

The following table lists the actions associated with CCI fine-grained policies.

.. table:: **Table 10** Actions associated with CCI fine-grained policies

   ================================== =============================
   Action                             Description
   ================================== =============================
   cci:namespace:create               Create a namespace.
   cci:namespace:delete               Delete a namespace.
   cci:namespace:list                 List namespaces.
   cci:namespace:get                  Query namespace details.
   cci:network:create                 Create a network.
   cci:network:delete                 Delete a network.
   cci:network:list                   List networks.
   cci:network:get                    Query network details.
   cci:network:update                 Update a network.
   cci:pod:create                     Create a pod.
   cci:pod:delete                     Delete a pod.
   cci:pod:list                       List pods.
   cci:pod:get                        Query pod details.
   cci:pod:update                     Update a pod.
   cci:pod:exec                       Run commands in a pod.
   cci:pod:getLog                     Query pod logs.
   cci:configmap:create               Create a ConfigMap.
   cci:configmap:delete               Delete a ConfigMap.
   cci:configmap:list                 List ConfigMaps.
   cci:configmap:get                  Query ConfigMap details.
   cci:configmap:update               Update a ConfigMap.
   cci:secret:create                  Create a secret.
   cci:secret:delete                  Delete a secret.
   cci:secret:list                    List secrets.
   cci:secret:get                     Query secret details.
   cci:secret:update                  Update a secret.
   cci:service:create                 Create a Service.
   cci:service:delete                 Delete a Service.
   cci:service:list                   List Services.
   cci:service:get                    Query Service details.
   cci:service:update                 Update a Service.
   cci:deployment:create              Create a Deployment.
   cci:deployment:delete              Delete a Deployment.
   cci:deployment:list                List Deployments.
   cci:deployment:get                 Query Deployment details.
   cci:deployment:update              Update a Deployment.
   cci:horizontalpodautoscaler:create Create an HPA policy.
   cci:horizontalpodautoscaler:delete Delete an HPA policy.
   cci:horizontalpodautoscaler:list   List HPA policies.
   cci:horizontalpodautoscaler:get    Query HPA policy details.
   cci:horizontalpodautoscaler:update Update an HPA policy.
   cci:persistentvolume:create        Create a PV.
   cci:persistentvolume:delete        Delete a PV.
   cci:persistentvolume:list          List PVs.
   cci:persistentvolume:get           Query PV details.
   cci:persistentvolume:update        Update a PV.
   cci:persistentvolumeclaim:create   Create a PVC.
   cci:persistentvolumeclaim:delete   Delete a PVC.
   cci:persistentvolumeclaim:list     List PVCs.
   cci:persistentvolumeclaim:get      Query PVC details.
   cci:persistentvolumeclaim:update   Update a PVC.
   cci:storageclass:list              List storage classes.
   cci:imagesnapshot:create           Create an image snapshot.
   cci:imagesnapshot:delete           Delete an image snapshot.
   cci:imagesnapshot:list             List image snapshots.
   cci:imagesnapshot:get              Query image snapshot details.
   ================================== =============================
