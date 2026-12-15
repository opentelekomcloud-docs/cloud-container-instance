:original_name: cci_04_0003.html

.. _cci_04_0003:

Reporting Logs to LTS
=====================

Scenario
--------

Log Tank Service (LTS) analyzes and processes massive amounts of log data to maximize the availability and performance of cloud services and applications. CCI reports logs of containers in each pod to LTS.

Creating a Deployment on the Console to Interconnect with LTS
-------------------------------------------------------------

#. Log in to the CCI console.

#. In the left navigation pane, choose **Workloads**. On the **Deployments** tab, click **Create Deployment**.

#. Complete basic settings.

#. Add containers. A pod generally contains one or more containers created from different images. If your application needs to run on multiple containers in a pod, click **Add Container** and then select an image each time when you need another container.

#. Select an upgrade policy.

#. Click **Create Deployment**.

   In the workload list, if the workload status changes to **Running**, the workload is created. You can click the workload name to view the details and refresh the page to view the real-time workload status.

#. Wait until the workload enters the running status and click **View Log** in the **Operation** column to view the logs reported by the pod.

Creating a Deployment Using YAML to Interconnect with LTS
---------------------------------------------------------

#. Log in to the LTS console and create a log group.

#. Create a log stream in the created log group.

#. Log in to the CCI console.

#. In the navigation pane, choose **Workloads**. On the **Deployments** tab, click **Create from YAML**.

#. Edit the YAML file.

   If you use this function for the first time, do not use regular expression matching. You can use it as required later.

   .. code-block::

      apiVersion: cci/v2
      kind: Deployment
      metadata:
        name: test
      spec:
        replicas: 1
        selector:
          matchLabels:
            app: test
        template:
          metadata:
            annotations:
              logconf.k8s.io/fluent-bit-log-type: lts      # Where logs are reported
              logconfigs.logging.openvessel.io: "{\"default-config\":{\"container_files\":{\"container-0\":\"stdout.log;\/root\/out.log;\/data\/emptydir-volume\/*.log\"},\"lts-log-info\":{\"349b50f7-f6ba-4768-86f9-e7f84ab677c0\":\"8a9e0589-c3b5-4ed1-b8cd-1e8a54612d0e\"}}}"  # Log reporting configuration
            labels:
              app: test
          spec:
            containers:
            - image: centos:latest
              command: ['sh', '-c', "while true; do echo hello; touch /root/out.log; echo hello >> /root/out.log; touch /data/emptydir-volume/emptydir.log; echo hello >> /data/emptydir-volume/emptydir.log; sleep 10; done"]     # Command used to simulate log writing
              volumeMounts:
              - name: emptydir-volume
                mountPath: /data/emptydir-volume
              - name: emptydir-memory-volume
                mountPath: /data/emptydir-memory-volume
              name: container-0  # The container name (container-0) must be the same as the one in logconfigs.logging.openvessel.io.
              resources:
                limits:
                  cpu: 100m
                  memory: 100Mi
                requests:
                  cpu: 100m
                  memory: 100Mi
            volumes:
            - name: emptydir-volume
              emptyDir: {}
            - name: emptydir-memory-volume
              emptyDir:
                sizeLimit: 1Gi
                medium: Memory
        strategy:
          type: RollingUpdate
          rollingUpdate:
            maxSurge: 1
            maxUnavailable: 0

   In **annotations**, **logconfigs.logging.openvessel.io** specifies configuration items for log reporting, and the configuration items are in JSON format. The following describes each configuration item:

   .. code-block::

      {
          "default-config": { // Configuration name. You can change it as needed.
              "container_files": { // You can set the log collection paths of multiple containers. stdout.log indicates standard output. /root/out.log indicates the text logs in rootfs (volumes included). /data/emptydir-xxx/*.log indicates the directories in rootfs (volumes included).
                  "container-0": "stdout.log;/root/out.log;/data/emptydir-volume/*.log",
                  ...
              },
              "lts-log-info": { // Only one log group and one log stream are allowed.
                  "f938a11a-678e-4631-80a0-3667be1280f7": "a248c18b-61ed-4de2-8f7f-c042b78bb0fd" // Log group ID and log stream ID in the format of {log-group-ID}:{log-stream-ID}
              }
          },
          "other-config": { // Other settings
              ...
          }
      }

#. Wait until the workload enters the running status and click **View Log** in the **Operation** column to view the logs reported by the pod.
