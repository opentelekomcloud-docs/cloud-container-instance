:original_name: cci_01_0011.html

.. _cci_01_0011:

Deployments
===========

A Deployment is a service-oriented encapsulation of pods. A Deployment may manage one or more pods. These pods have the same role, and requests are distributed across the pods. Multiple pods of the same Deployment can share storage by mounting the same volume (such as a PVC). Whether storage can be shared depends on the volume type and access mode configured.

:ref:`Pods <cci_01_0057__section75255539102>` are the smallest deployable units. CCI provides controllers to manage pods. Controllers can create and manage pods, and provide replica management, rolling upgrade, and self-healing capabilities. The most commonly used controller is Deployment. A Deployment contains one or more pod replicas that share the same role. Requests are distributed across these replicas.

A Deployment integrates a lot of functions, including rollout deployment, rolling upgrade, replica creation, and restoration of online jobs. To some extent, you can use Deployments to realize unattended rollout, which greatly reduces operation risks and improves rollout efficiency.


.. figure:: /_static/images/en-us_image_0198439521.png
   :alt: **Figure 1** Deployment

   **Figure 1** Deployment

Creating a Deployment on the Console
------------------------------------

To access cloud services, such as pulling images from SWR, accessing OBS, or calling cloud service APIs, CCI workloads must use a VPC endpoint.

#. Log in to the CCI console.

#. In the navigation pane, choose **Workloads**. On the **Deployments** tab, click **Create Deployment**.

#. Complete basic settings.

   +-----------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter                         | Description                                                                                                                                                                                                                                                                                                                                                        |
   +===================================+====================================================================================================================================================================================================================================================================================================================================================================+
   | Workload Name                     | Enter 1 to 63 characters, starting and ending with a lowercase letter or digit. Only lowercase letters, digits, hyphens (-), and periods (.) are allowed. Do not enter consecutive periods or place a hyphen before or after a period. The workload name cannot be changed after the workload is created. If you need to change the name, create another workload. |
   +-----------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Namespace                         | Select a namespace. If no namespaces are available, create one by following the steps provided in :ref:`Creating a Namespace <cci_01_0001>`.                                                                                                                                                                                                                       |
   +-----------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | CPU Architecture                  | x86                                                                                                                                                                                                                                                                                                                                                                |
   +-----------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Pod Type                          | General-computing                                                                                                                                                                                                                                                                                                                                                  |
   +-----------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | vCPUs                             | Select a value from **0.25** to **64**.                                                                                                                                                                                                                                                                                                                            |
   +-----------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Memory                            | Select the memory based on the selected vCPUs.                                                                                                                                                                                                                                                                                                                     |
   +-----------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Data Storage (Optional)           | Only emptyDir volumes, ConfigMaps, and secrets are supported. Add a volume to the pod and then mount the volume to the specified container.                                                                                                                                                                                                                        |
   |                                   |                                                                                                                                                                                                                                                                                                                                                                    |
   |                                   | Click **Add Volume**, select a volume type, and enter a volume name.                                                                                                                                                                                                                                                                                               |
   |                                   |                                                                                                                                                                                                                                                                                                                                                                    |
   |                                   | -  **emptyDir volume**: By default, CCI provides 30 GiB of free storage space, which is shared by emptyDir volumes and the system disk.                                                                                                                                                                                                                            |
   |                                   | -  **ConfigMap**: Select a ConfigMap. If no ConfigMaps are available, create one first. For details, see :ref:`Creating a ConfigMap <cci_01_0034__section18512531861>`.                                                                                                                                                                                            |
   |                                   | -  **Secret**: Select a secret. If no secrets are available, create one first. For details, see :ref:`Creating a Secret <cci_01_0035__section18512531861>`.                                                                                                                                                                                                        |
   +-----------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Pods                              | Specify the number of pods. A workload can have one or more pods. A pod can have one or more containers with the same flavor. Configure multiple pods for a workload if you want higher reliability. If one pod becomes faulty, the workload can still run normally.                                                                                               |
   +-----------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

#. Add containers. A pod generally contains one or more containers created from different images. If your application needs to run on multiple containers in a pod, click **Add Container** and then select an image each time when you need another container.

   a. Click **Add Container**.
   b. Specify basic information.

      .. table:: **Table 1** Basic parameters

         +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | Parameter                         | Description                                                                                                                                                                                                                                                                                                                                                       |
         +===================================+===================================================================================================================================================================================================================================================================================================================================================================+
         | Container Name                    | Enter 1 to 63 characters, starting and ending with a lowercase letter or digit. Only lowercase letters, digits, and hyphens (-) are allowed.                                                                                                                                                                                                                      |
         +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | Image                             | Select an image.                                                                                                                                                                                                                                                                                                                                                  |
         |                                   |                                                                                                                                                                                                                                                                                                                                                                   |
         |                                   | .. important::                                                                                                                                                                                                                                                                                                                                                    |
         |                                   |                                                                                                                                                                                                                                                                                                                                                                   |
         |                                   |    NOTICE:                                                                                                                                                                                                                                                                                                                                                        |
         |                                   |    If different containers in a pod listen to the same port, there will be port conflicts, and the pod may fail to start. For example, if a container created from the **nginx** image (which listens to port 80) has been added to a pod, there will be a port conflict when another container created from an HTTP image in the pod tries to listen to port 80. |
         |                                   |                                                                                                                                                                                                                                                                                                                                                                   |
         |                                   | -  **My Images**: images you have pushed to SWR.                                                                                                                                                                                                                                                                                                                  |
         |                                   |                                                                                                                                                                                                                                                                                                                                                                   |
         |                                   |    .. note::                                                                                                                                                                                                                                                                                                                                                      |
         |                                   |                                                                                                                                                                                                                                                                                                                                                                   |
         |                                   |       -  If you are an IAM user, you must obtain permissions before you can use the private images in the account. For details on how to obtain permissions, see :ref:`Uploading Images <cci_01_0005__section1593133403517>`.                                                                                                                                     |
         |                                   |       -  Currently, CCI does not support third-party image repositories.                                                                                                                                                                                                                                                                                          |
         |                                   |       -  A single layer of a decompressed image cannot exceed 20 GiB.                                                                                                                                                                                                                                                                                             |
         |                                   |                                                                                                                                                                                                                                                                                                                                                                   |
         |                                   | -  **Shared Images**: images shared by others through SWR.                                                                                                                                                                                                                                                                                                        |
         |                                   | -  **Open Source Images**: public images in the image center.                                                                                                                                                                                                                                                                                                     |
         +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | Image Tag                         | Select a tag.                                                                                                                                                                                                                                                                                                                                                     |
         +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | vCPUs                             | The value cannot be less than 0 or greater than the remaining quota.                                                                                                                                                                                                                                                                                              |
         +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | Memory (GiB)                      | The value cannot be less than 0 or greater than the remaining quota.                                                                                                                                                                                                                                                                                              |
         +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

   c. (Optional) Specify advanced settings.

   -  **Lifecycle**: Lifecycle scripts specify actions that applications take when a lifecycle event occurs. For details, see :ref:`Lifecycle <cci_01_0110>`.

   -  **Health Check**: Container health can be checked regularly when the container is running. For details, see :ref:`Health Check <cci_01_0013>`.

   -  **Environment Variables**: You can manually set environment variables or add variable references. Environment variables provide flexibility in configuring workloads. The environment variables for which you have assigned values during container creation will take effect upon container startup. This saves you the trouble of rebuilding the container image.

      To manually set variables, enter the variable name and value.

      To reference variables, set the variable name, reference type, and referenced value for each variable. The following variables can be referenced: **PodIP** (pod IP address), **PodName** (pod name), and **Secret**. For details about how to reference a secret, see :ref:`Secrets <cci_01_0035>`.

   -  **Data Storage**: Volumes can be mounted to containers for data access in the containers.

   -  **Security Settings**: Users who run containers can be configured.

#. Select an upgrade policy.

   -  **Upgrade Policy**: **Rolling upgrade** and **Replace** are available.

      -  **Rolling upgrade**: New pods gradually replace old ones, and service traffic is evenly distributed to both old and new pods to maintain service continuity.

         **Max Unavailable Pods**: Maximum number of unavailable pods allowed in a rolling upgrade. If the number is equal to the total number of pods, services may be interrupted. (Minimum number of alive pods = The total number of pods - Maximum number of unavailable pods)

      -  **Replace**: Old pods are deleted, and then new pods are created. Services are interrupted during the upgrade.

#. Select a scheduling policy.

   **AZ Policy**: Configure an AZ policy to control pod scheduling across AZs.

   -  **Not configured**: No AZ scheduling policy is applied. Pods are scheduled across all AZs based on the default policy.
   -  **AZ hard affinity**: Pods are forcibly scheduled to the selected AZs. After you select the target AZs, pods are scheduled only to these AZs. If resources in the selected AZs are insufficient, the pods remain in the **Pending** state.
   -  **AZ hard anti-affinity**: Pods are not forcibly excluded from the selected AZs. After you select the target AZs, pods are not scheduled to these AZs but to other AZs.

#. **Optional:** To deliver container logs to LTS for centralized management, select **Ingest Logs to LTS** and complete the configuration by referring to :ref:`Table 2 <cci_01_0011__table51861638155810>`. For details about the constraints, see :ref:`Log Collection <cci_01_0037>`.

   .. _cci_01_0011__table51861638155810:

   .. table:: **Table 2** Interconnection with LTS

      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Parameter                         | Description                                                                                                                                                                                                                                                                                                                                                 |
      +===================================+=============================================================================================================================================================================================================================================================================================================================================================+
      | Log Group                         | Select the logical group that the logs belong to. You can select an existing log group or click **Create Log Group** to create one.                                                                                                                                                                                                                         |
      |                                   |                                                                                                                                                                                                                                                                                                                                                             |
      |                                   | .. note::                                                                                                                                                                                                                                                                                                                                                   |
      |                                   |                                                                                                                                                                                                                                                                                                                                                             |
      |                                   |    The log group name cannot be the same as the current or original name of an existing log group. The log group name cannot start with a period or underscore, or end with a period. Only letters, digits, underscores (_), hyphens (-), and periods (.) are allowed.                                                                                      |
      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Log Stream                        | Select a log stream (basic unit of log storage) in the log group. You can select an existing log stream or click **Create Log Stream** to create one.                                                                                                                                                                                                       |
      |                                   |                                                                                                                                                                                                                                                                                                                                                             |
      |                                   | .. note::                                                                                                                                                                                                                                                                                                                                                   |
      |                                   |                                                                                                                                                                                                                                                                                                                                                             |
      |                                   |    The log stream name cannot start with a period or underscore, or end with a period. Only letters, digits, underscores (_), hyphens (-), and periods (.) are allowed.                                                                                                                                                                                     |
      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Policy Name                       | Enter a custom name for the log collection policy, which is used to identify the log collection rule.                                                                                                                                                                                                                                                       |
      |                                   |                                                                                                                                                                                                                                                                                                                                                             |
      |                                   | .. note::                                                                                                                                                                                                                                                                                                                                                   |
      |                                   |                                                                                                                                                                                                                                                                                                                                                             |
      |                                   |    The policy name can contain a maximum of 63 characters and must start and end with a letter or digit. Only lowercase letters, digits, and hyphens (-) are allowed.                                                                                                                                                                                       |
      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Log Type                          | -  **Container standard output**: Collect logs that are printed to the standard output or standard error stream when containers are running.                                                                                                                                                                                                                |
      |                                   | -  **Container file logs**: Collect the content of a specified log file in a container.                                                                                                                                                                                                                                                                     |
      |                                   |                                                                                                                                                                                                                                                                                                                                                             |
      |                                   |    .. note::                                                                                                                                                                                                                                                                                                                                                |
      |                                   |                                                                                                                                                                                                                                                                                                                                                             |
      |                                   |       -  You can add a maximum of 20 log directories.                                                                                                                                                                                                                                                                                                       |
      |                                   |       -  Each path must be an absolute path. If there are duplicate paths, only the logs of one log directory can be collected.                                                                                                                                                                                                                             |
      |                                   |       -  Log files in .gz, .tar, or .zip format are not supported.                                                                                                                                                                                                                                                                                          |
      |                                   |       -  A maximum of three levels of directories can be matched using wildcards. The level-1 directory does not support wildcards. The directory name and file name must be complete names and support asterisks (*) and question marks (?) as wildcards. An asterisk (*) can match multiple characters. A question mark (?) can match only one character. |
      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Log Format                        | -  **Single-line text**: Each log entry contains only one line of text. The newline character \\n marks the start of a new log.                                                                                                                                                                                                                             |
      |                                   | -  **Multi-line text**: Each log may span multiple lines of text and is matched for the first line by using a regular expression. To print multi-line logs, you need to enter the log matching format.                                                                                                                                                      |
      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

#. Click **Create Workload**.

   In the workload list, if the workload status changes to **Running**, the workload is created. You can click the workload name to view the details and refresh the page to view the real-time workload status.

Creating a Deployment Using YAML
--------------------------------

#. Log in to the CCI console.

2. In the navigation pane, choose **Workloads**. On the **Deployments** tab, click **Create from YAML**.

3. Import or add a YAML file and click **OK** to create a Deployment.

   The following are example files in different formats:

   -  Resource description in the **deployment.yaml** file

      .. code-block::

         apiVersion: cci/v2
         kind: Deployment
         metadata:
           annotations:
             description: ''
           labels: {}
           name: nginx
         spec:
           replicas: 2
           selector:
             matchLabels:
               app: nginx
           template:
             metadata:
               annotations:
                 vm.cci.io/pod-size-specs: 2.00_4.0
                 resource.cci.io/pod-size-specs: 2.00_4.0
                 metrics.alpha.kubernetes.io/custom-endpoints: '[{api:'''',path:'''',port:'''',names:''''}]'
                 log.stdoutcollection.kubernetes.io: '{"collectionContainers": ["container-0"]}'
               labels:
                 app: nginx
             spec:
               containers:
                 - image: library/nginx:stable-alpine-perl
                   name: container-0
                   resources:
                     limits:
                       cpu: 2000m
                       memory: 4096Mi
                     requests:
                       cpu: 2000m
                       memory: 4096Mi
                   command: []
                   lifecycle: {}
               dnsPolicy: ''
               imagePullSecrets:
                 - name: imagepull-secret
               dnsConfig: {}
           minReadySeconds: 0
           strategy:
             type: RollingUpdate
             rollingUpdate:
               maxSurge: 0
               maxUnavailable: 1

   -  Resource description in the **deployment.json** file

      .. code-block::

         {
             "apiVersion": "cci/v2",
             "kind": "Deployment",
             "metadata": {
                 "annotations": {
                     "description": ""
                 },
                 "labels": {},
                 "name": "nginx"
             },
             "spec": {
                 "replicas": 2,
                 "selector": {
                     "matchLabels": {
                         "app": "nginx"
                     }
                 },
                 "template": {
                     "metadata": {
                         "annotations": {
                             "vm.cci.io/pod-size-specs": "2.00_4.0",
                             "resource.cci.io/pod-size-specs": "2.00_4.0",
                             "metrics.alpha.kubernetes.io/custom-endpoints": "[{api:'',path:'',port:'',names:''}]",
                             "log.stdoutcollection.kubernetes.io": "{\"collectionContainers\": [\"container-0\"]}"
                         },
                         "labels": {
                             "app": "nginx"
                         }
                     },
                     "spec": {
                         "containers": [
                             {
                                 "image": "library/nginx:stable-alpine-perl",
                                 "name": "container-0",
                                 "resources": {
                                     "limits": {
                                         "cpu": "2000m",
                                         "memory": "4096Mi"
                                     },
                                     "requests": {
                                         "cpu": "2000m",
                                         "memory": "4096Mi"
                                     }
                                 },
                                 "command": [],
                                 "lifecycle": {}
                             }
                         ],
                         "dnsPolicy": "",
                         "imagePullSecrets": [
                             {
                                 "name": "imagepull-secret"
                             }
                         ],
                         "dnsConfig": {}
                     }
                 },
                 "minReadySeconds": 0,
                 "strategy": {
                     "type": "RollingUpdate",
                     "rollingUpdate": {
                         "maxSurge": 0,
                         "maxUnavailable": 1
                     }
                 }
             }
         }

Updating a Deployment
---------------------

#. Log in to the CCI console.
#. In the navigation pane, choose **Workloads**. On the **Deployments** tab, locate the target Deployment and click **Edit YAML** in the **Operation** column.
#. Edit the YAML file and click **OK** to update the Deployment.

Deleting a Pod
--------------

You can manually delete pods. Because pods are controlled by a controller, a new pod will be created immediately after you delete a pod. Manual pod deletion is useful when an upgrade fails halfway or when service processes need to be restarted.

Deleting a Deployment
---------------------

#. Log in to the CCI console.
#. In the navigation pane, choose **Workloads**. On the **Deployments** tab, locate the target Deployment and click **Delete** in the **Operation** column.
