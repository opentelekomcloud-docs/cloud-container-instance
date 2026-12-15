:original_name: cci_01_0037.html

.. _cci_01_0037:

Log Collection
==============

CCI works with LTS to collect application logs and reports these logs to LTS so that you can use them for troubleshooting.

Log Collection Reliability
--------------------------

The log system's main purpose is to record all stages of data for service components, including startup, initialization, exit, runtime details, and exceptions. It is primarily employed in O&M scenarios for tasks like checking component status and analyzing fault causes.

Standard streams (stdout and stderr) and local log files use non-persistent storage. However, data integrity may be compromised due to the following risks:

-  Log rotation and compression potentially deleting old files
-  Temporary storage volumes being cleared when Kubernetes pods end
-  Automatic OS cleanup triggered by limited node storage space

While the Cloud Native Log Collection add-on employs techniques like multi-level buffering, priority queues, and resumable uploads to enhance log collection reliability, logs could still be lost in the following situations:

-  The service log throughput surpasses the collector's processing capacity.
-  The service pod is terminated and immediately reclaimed by the container runtime.
-  The log collector pod experiences exceptions.

The following lists some recommended best practices for cloud native log management. You can review and implement them thoughtfully.

-  Use dedicated, high-reliable streams to record critical service data (for example, financial transactions) and store the data in persistent storage.
-  Avoid storing sensitive information like customer details, payment credentials, and session tokens in logs.

Constraints
-----------

-  Logs cannot be collected from symbolic links in a container. Logs cannot be collected from the directory that a specified system, device, cgroup, or tmpfs is mounted to.
-  A single-line log that exceeds 250 KB will not be collected.
-  Regular expression match is only supported when a full path with a complete file name is specified.
-  Logs whose file name length exceeds 190 bytes cannot be collected. For log files whose names contain 180 to 190 bytes, only the first file can be collected.
-  After a pod is started, the log collection configuration cannot be updated. If the configuration is updated, the pod must be restarted for the configuration to take effect.
-  In a single pod, no more than 2,000 log files can be collected by all log collection policies.
-  In a single pod, up to 20,000 single-line logs can be collected per second, up to 2,000 multi-line logs can be collected per second, and the log size cannot exceed 10 MiB per second. Service quality cannot be ensured if any of these limits is exceeded.
-  To better collect logs, reserve sufficient vCPUs and memory for the pod. Reserve at least 200-MiB memory for pod log collection. Reserve 10-MiB memory each time an additional log collection policy is associated. Reserve 0.03 vCPUs for every 1,000 lines per second.
-  When a container is stopped, if log collection is delayed due to network latency or high resource usage, some logs generated before the container is stopped may be lost.
-  Logs of init containers cannot be collected.
-  If your pod uses an external public image (for example, **centos**), ensure that a NAT gateway has been configured or an EIP is bound to the current namespace. Otherwise, the image cannot be pulled.

.. _cci_01_0037__section94021043183410:

Step 1 Create a Log Group
-------------------------

#. Log in to the management console and choose **Management & Deployment** > **Log Tank Service**.

#. On the **Log Management** page, click **Create Log Group**.

#. On the displayed page, set log group parameters by referring to :ref:`Table 1 <cci_01_0037__en-us_topic_0000001125775239_table9217134717322>`.

   .. _cci_01_0037__en-us_topic_0000001125775239_table9217134717322:

   .. table:: **Table 1** Log group parameters

      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Parameter                         | Description                                                                                                                                                                                                                                                 |
      +===================================+=============================================================================================================================================================================================================================================================+
      | Log Group Name                    | A log group is the basic unit for LTS to manage logs. It is used to classify log streams. If there are too many logs to collect, separate logs into different log groups based on log types, and name log groups in an easily identifiable way.             |
      |                                   |                                                                                                                                                                                                                                                             |
      |                                   | LTS automatically generates a default log group name. You are advised to customize one based on your service. You can also change it after the log group is created. The naming rules are as follows:                                                       |
      |                                   |                                                                                                                                                                                                                                                             |
      |                                   | -  Enter 1 to 64 characters, including only letters, digits, hyphens (-), underscores (_), and periods (.). Do not start with a period or underscore or end with a period.                                                                                  |
      |                                   | -  Each log group name must be unique.                                                                                                                                                                                                                      |
      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Enterprise Project Name           | Enterprise projects allow you to manage cloud resources and users by project.                                                                                                                                                                               |
      |                                   |                                                                                                                                                                                                                                                             |
      |                                   | By default, the **default** enterprise project is used. You are advised to select an enterprise project that fits your service needs. To see all available options, click **View Enterprise Projects**.                                                     |
      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Log Retention (Days)              | Specify the log retention period for the log group, that is, how many days the logs will be stored in LTS after being reported to LTS.                                                                                                                      |
      |                                   |                                                                                                                                                                                                                                                             |
      |                                   | By default, logs are retained for 30 days. You can set the retention period to one to 365 days.                                                                                                                                                             |
      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Tag                               | Tag the log group as required. Click **Add Tags** and enter a tag key and value. If you enable **Apply to Log Stream**, the tag will be applied to all log streams in the log group. To add more tags, repeat this step. A maximum of 20 tags can be added. |
      |                                   |                                                                                                                                                                                                                                                             |
      |                                   | **Tag key restrictions:**                                                                                                                                                                                                                                   |
      |                                   |                                                                                                                                                                                                                                                             |
      |                                   | -  A tag key can contain letters, digits, spaces, and special characters ``(_.:=+-@),`` but cannot start or end with a space or start with **\_sys\_**.                                                                                                     |
      |                                   | -  A tag key can contain up to 128 characters.                                                                                                                                                                                                              |
      |                                   | -  Each tag key must be unique.                                                                                                                                                                                                                             |
      |                                   |                                                                                                                                                                                                                                                             |
      |                                   | **Tag value restrictions:**                                                                                                                                                                                                                                 |
      |                                   |                                                                                                                                                                                                                                                             |
      |                                   | -  A tag value can contain letters, digits, spaces, and the following special characters: \_.:=+-@                                                                                                                                                          |
      |                                   | -  A tag value can contain up to 255 characters.                                                                                                                                                                                                            |
      |                                   |                                                                                                                                                                                                                                                             |
      |                                   | **Deleting a tag:**                                                                                                                                                                                                                                         |
      |                                   |                                                                                                                                                                                                                                                             |
      |                                   | Click **Delete** in the **Operation** column of the tag.                                                                                                                                                                                                    |
      |                                   |                                                                                                                                                                                                                                                             |
      |                                   | .. warning::                                                                                                                                                                                                                                                |
      |                                   |                                                                                                                                                                                                                                                             |
      |                                   |    Deleted tags cannot be recovered.                                                                                                                                                                                                                        |
      |                                   |                                                                                                                                                                                                                                                             |
      |                                   |    If a tag is used by a transfer task, you need to modify the task configuration after deleting the tag.                                                                                                                                                   |
      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Remark                            | Enter remarks. The value contains up to 1,024 characters.                                                                                                                                                                                                   |
      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

#. Click **OK**. The created log group will be displayed in the log group list.

   -  In the log group list, view information such as the log group name, tags, and log streams.
   -  Click the log group name to access the log details page.

.. _cci_01_0037__section136881142195317:

Step 2 Create a Log Stream
--------------------------

#. On the LTS console, click |image1| next to the log group name.
#. In the upper left corner of the displayed page, click **Create Log Stream** and then enter a log stream name. The log stream name:

   -  Can contain Only letters, digits, underscores (_), hyphens (-), and periods (.) and cannot start with a period or underscore, or end with a period.
   -  Can contain 1 to 64 characters.

   .. note::

      Collected logs are sent to the created log stream. If there are a large number of logs, you can create multiple log streams and name them for quick log search.

#. Select an enterprise project. You can click **View Enterprise Projects** to view all enterprise projects.
#. If you enable **Log Retention Duration** on this page, you can set the log retention duration specifically for the log stream. If you disable it, the log stream will inherit the log retention setting of the log group.
#. Set the tag in the *Key*\ =\ *Value* format, for example, a=b.
#. Enter remarks. A maximum of 1,024 characters are allowed.
#. Click **OK**. In the log stream list, you can view information such as the log stream name and operations.

   .. note::

      Logs cannot be downloaded from log streams on the LTS console. You need to transfer logs to Object Storage Service (OBS) and download them from the OBS console.

.. _cci_01_0037__section6623842234:

Step 3 Obtain the Log Group ID and Log Stream ID
------------------------------------------------

#. On the LTS console, navigate to the **Log Management** page.
#. Select the log group created in :ref:`Step 1 Create a Log Group <cci_01_0037__section94021043183410>` and click **More** > **Details** in the **Operation** column.
#. Copy the log group ID.
#. Click |image2| on the left of the log group name.
#. Select the log stream created in :ref:`Step 2 Create a Log Stream <cci_01_0037__section136881142195317>` and click **Details** in the **Operation** column.
#. Copy the log stream ID.

Step 4 Create a Deployment on the CCI Console
---------------------------------------------

#. Log in to the CCI console.

#. In the navigation pane, choose **Workloads**. Then click the **Deployments** tab.
#. Click **Create from YAML** to create a Deployment using :ref:`YAML <cci_01_0037__li39731224111614>` or :ref:`JSON <cci_01_0037__li1244323119166>`.

   .. note::

      When using YAML, delete the comments of the parameters in the **logconfigs.logging.openvessel.io** field.

   -  .. _cci_01_0037__li39731224111614:

      Method 1: Using YAML to create a Deployment

      **Basic YAML** (this can be directly used):

      .. code-block::

         apiVersion: cci/v2
         kind: Deployment
         metadata:
           name: log-simplified-demo
           namespace: default  # Namespace
         spec:
           replicas: 1
           selector:
             matchLabels:
               app: log-simplified-demo
           template:
             metadata:
               labels:
                 app: log-simplified-demo
               annotations:
                 logconf.k8s.io/fluent-bit-log-type: lts      # (Mandatory) LTS is used to collect logs.
                 logconfigs.logging.openvessel.io: |
                   {
                       "log-setting-01": {
                           "container_files": {
                               "container-0": "stdout.log;/root/out.log;/tmp/*/*.log"  #stdout.log indicates that the standard output logs. /root/out.log indicates that the out.log log file in the /root directory. /tmp/*/*.log indicates all log files with the .log extension in any folder in the /tmp directory.
                           },
                           "lts-log-info": {
                               "<log-group-ID>": "<log-stream-ID>" # Replace <log-group-ID> and <log-stream-ID> with those obtained in Step 3 <cci_01_0037__section6623842234>.
                           }
                       }
                   }
             spec:
               containers:
                 - name: container-0
                   image: nginx:alpine
                   imagePullPolicy: IfNotPresent
                   resources:
                     requests:
                       cpu: 500m
                       memory: 1024Mi
                     limits:
                       cpu: 500m
                       memory: 1024Mi
                   # Simulate log output.
                   command: ["/bin/sh", "-c"]
                   args:
                     - while true; do echo "$(date) - [INFO] - Keeping it simple."; sleep 2; done

      **Advanced YAML** (regular expression matching needs to be configured):

      .. code-block::

         apiVersion: cci/v2
         kind: Deployment
         metadata:
           annotations:
             description: ''
           labels: {}
           name: test
           namespace: default  # Namespace
         spec:
           replicas: 1
           selector:
             matchLabels:
               app: test
           template:
             metadata:
               annotations:
                 logconf.k8s.io/fluent-bit-log-type: lts      # (Mandatory) LTS is used to collect logs.
                 logconfigs.logging.openvessel.io: |
                   {
                     "default-config": {# You can set log collection paths for multiple containers. (stdout.log indicates standard output logs. /root/out.log indicates the out.log file in the /root directory. /data/emptydir-volume/*.log indicates all the log files with the .log extension in the /data/emptydir-volume directory.)
                       "container_files": {
                         "container-0": "stdout.log;/root/out.log;/data/emptydir-volume/*.log",
                         "container-1": "/root/standard.log"
                       },
                       "regulation": "", # Regular expression for matching multi-line logs. For details, see Regular expression matching rules.
                       "lts-log-info": {    # Only one log group and log stream can be set for a single lts-log-info.
                          "<log-group-ID>": "<log-stream-ID>"  # Replace <log-group-ID> and <log-stream-ID> with those obtained in Step 3 <cci_01_0037__section6623842234>.
                       }
                     },
                     "multi-config": {
                       "container_files": {
                         "container-0": "/root/multi.log",
                         "container-1": "stdout.log;/root/out.log;/data/emptydir-memory-volume/*.log"
                       },
                       "regulation": "/(?<log>\\d+-\\d+-\\d+ \\d+:\\d+:\\d+.*)/",# Regular expression used to match multi-line logs. For details, see Regular expression matching rules.
                       "lts-log-info": {    # Only one log group and log stream can be set for a single lts-log-info.
                          "<log-group-ID>": "<log-stream-ID>"  # Replace <log-group-ID> and <log-stream-ID> with those obtained in Step 3 <cci_01_0037__section6623842234>.
                       }
                     }
                   }
                 resource.cci.io/pod-size-specs: 2.00_8.0
               labels:
                 app: test
                 sys_enterprise_project_id: "0"
             spec:
               containers:
               - image: swr.***.com/paas_cci/vk-webhook:8.16.0
                 imagePullPolicy: IfNotPresent
                 command: ['sh', '-c', "while true; do echo hello; touch /root/out.log; echo hello >> /root/out.log; touch /data/emptydir-volume/emptydir.log; echo hello >> /data/emptydir-volume/emptydir.log; sleep 10; done"]
                 lifecycle: {}
                 volumeMounts:
                 - name: emptydir-volume
                   mountPath: /data/emptydir-volume
                 - name: emptydir-memory-volume
                   mountPath: /data/emptydir-memory-volume
                 name: container-0
                 resources:
                   limits:
                     cpu: 100m
                     memory: 100Mi
                   requests:
                     cpu: 100m
                     memory: 100Mi
                 terminationMessagePath: /dev/termination-log
                 terminationMessagePolicy: File
               - image: swr.***.com/paas_cci/vk-webhook:8.16.0
                 imagePullPolicy: IfNotPresent
                 command: ['sh', '-c', "while true; do echo hello; touch /root/out.log; echo hello >> /root/out.log; touch /data/emptydir-memory-volume/emptydir-memory.log; echo $(date +'%Y-%m-%d %H:%M:%S.%3N') hello >> /data/emptydir-memory-volume/emptydir-memory.log; echo hello >> /data/emptydir-memory-volume/emptydir-memory.log; sleep 10; done"]
                 lifecycle: {}
                 volumeMounts:
                 - name: emptydir-volume
                   mountPath: /data/emptydir-volume
                 - name: emptydir-memory-volume
                   mountPath: /data/emptydir-memory-volume
                 name: container-1
                 resources:
                   limits:
                     cpu: 100m
                     memory: 100Mi
                   requests:
                     cpu: 100m
                     memory: 100Mi
                 terminationMessagePath: /dev/termination-log
                 terminationMessagePolicy: File
               dnsPolicy: Default
               volumes:
               - name: emptydir-volume
                 emptyDir: {}
               - name: emptydir-memory-volume
                 emptyDir:
                   sizeLimit: 1Gi
                   medium: Memory
               enableServiceLinks: false
               restartPolicy: Always
               schedulerName: volcano
               securityContext: {}
               terminationGracePeriodSeconds: 30
           minReadySeconds: 0
           strategy:
             type: RollingUpdate
             rollingUpdate:
               maxSurge: 0
               maxUnavailable: 1

      .. table:: **Table 2** Key parameters

         +------------------------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------------------------------------------------+
         | Parameter                          | Mandatory       | Type            | Description                                                                                                                                           |
         +====================================+=================+=================+=======================================================================================================================================================+
         | logconf.k8s.io/fluent-bit-log-type | Yes             | String          | -  Description: log collection mode.                                                                                                                  |
         |                                    |                 |                 | -  Constraint: This parameter is mandatory.                                                                                                           |
         |                                    |                 |                 | -  Value: **lts**                                                                                                                                     |
         +------------------------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------------------------------------------------+
         | logconfigs.logging.openvessel.io   | Yes             | String          | -  Description: log collection configuration.                                                                                                         |
         |                                    |                 |                 | -  Constraint: If there are multiple log collection configurations, only the first (in alphabetical order) log collection configuration is displayed. |
         +------------------------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------------------------------------------------+

   -  .. _cci_01_0037__li1244323119166:

      Method 2: Using JSON to create a Deployment

      **Basic JSON** (this can be directly used):

      .. code-block::

         {
             "default-config": {
                 "container_files": {
                     "container-0": "stdout.log;/root/out.log;/data/emptydir-volume/*.log"   # stdout.log indicates the standard output logs. /root/out.log indicates the out.log file in the /root directory. /data/emptydir-volume/*.log indicates all .log files in the /data/emptydir-volume directory.
                 },
                 "lts-log-info": {
                     "<log-group-ID>": "<log-stream-ID>" // Replace <log-group-ID> and <log-stream-ID> with those obtained in Step 3 <cci_01_0037__section6623842234>.
                 }
             }
         }

      **Advanced JSON** (regular expression matching needs to be configured):

      .. code-block::

         {
             "default-config": {
                 "container_files": { // You can set log collection paths for multiple containers. (stdout.log indicates standard output logs. /root/out.log indicates the out.log file in the /root directory. /data/emptydir-volume/*.log indicates all .log files in the /data/emptydir-volume directory.)
                     "container-0": "stdout.log;/root/out.log;/data/emptydir-volume/*.log",
                     "container-1": "stdout.log"
                 },
                 "regulation": "", // Regular expression for matching multi-line logs. For details, see Regular expression matching rules.
                 "lts-log-info": { // Only one log group and log stream can be set for a single lts-log-info
                     "<log-group-ID>": "<log-stream-ID>"  // Replace <log-group-ID> and <log-stream-ID> with those obtained in Step 3 <cci_01_0037__section6623842234>.
                 }
             },
             "multi-config": {
         "container_files": { // You can set log collection paths for multiple containers. (stdout.log indicates standard output logs. /root/out.log indicates the out.log file in the /root directory. /data/emptydir-volume/*.log indicates  all .log files in the /data/emptydir-volume directory.)
                     "container-0": "stdout.log;/root/out.log;/data/emptydir-memory-volume/*.log"
                 },
                 "regulation": "/(?<log>\\d+-\\d+-\\d+ \\d+:\\d+:\\d+.*)/",  // Regular expression for matching multi-line logs. For details, see Regular expression matching rules.
                 "lts-log-info": { // Only one log group and log stream can be set for a single lts-log-info
                     "<log-group-ID>": "<log-stream-ID>"  // Replace <log-group-ID> and <log-stream-ID> with those obtained in Step 3 <cci_01_0037__section6623842234>.
                 }
             }
         }

   .. caution::

      When you are creating a workload using YAML or JSON, you need to add the log group ID and log stream ID obtained in :ref:`Step 3 Obtain the Log Group ID and Log Stream ID <cci_01_0037__section6623842234>` to the **lts-log-info** parameter, for example, **\\"lts-log-info\\":**\ *{\\"log-group-ID\\":\\"log-stream-ID\\}*

      -  Replace *log-group-ID* with the log group ID obtained in :ref:`Step 3 Obtain the Log Group ID and Log Stream ID <cci_01_0037__section6623842234>`.
      -  Replace *log-stream-ID* with the log stream ID obtained in :ref:`Step 3 Obtain the Log Group ID and Log Stream ID <cci_01_0037__section6623842234>`.

3. Click **OK**.
4. Click the created Deployment to view its status.

Step 5 Check Log Reporting
--------------------------

#. Log in to the CCI console.
#. In the navigation pane, choose **Workloads**. Then click the **Deployments** tab.
#. Locate the target Deployment and click **View Log** in the **Operation** column.
#. On the log details page, view the logs.

.. |image1| image:: /_static/images/en-us_image_0000001911901677.png
.. |image2| image:: /_static/images/en-us_image_0000001911851089.png
