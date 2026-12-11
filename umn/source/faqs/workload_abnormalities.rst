:original_name: cci_faq_0002.html

.. _cci_faq_0002:

Workload Abnormalities
======================

What Should I Do If There Is a Workload Abnormality?
----------------------------------------------------

If a workload is in the abnormal state, check the events first.

Log in to the CCI console. In the navigation pane on the left, choose **Workloads**. Click the name of the abnormal workload. On the details page that is displayed, view the latest event.

Image Pull Failure
------------------

If there is an event on the workload details page indicating that the image failed to be pulled, check the following items to locate the fault:

-  Check item 1: **imagePullSecret** is not specified when you create a workload.

   For example, when creating a Deployment named **nginx**, check whether the YAML file contains the **imagePullSecrets** field, which indicates the secret name during image pull.

   To pull an image from SWR, set this field to **imagepull-secret**.

   .. code-block::

      apiVersion: cci/v2
      kind: Deployment
      metadata:
        name: nginx
        namespace: nginx-ns
      spec:
        replicas: 1
        selector:
          matchLabels:
            app: nginx
        strategy:
          type: RollingUpdate
        template:
          metadata:
            labels:
              app: nginx
          spec:
            containers:
            - image: nginx:alpine
              imagePullPolicy: Always
              name: nginx
            imagePullSecrets:
              - name: imagepull-secret

-  Check item 2: The image address is incorrect.

   CCI allows you to create workloads by using images pulled from SWR.

   SWR images can be obtained using the image pull command. After an image is pushed, you can obtain its address.

-  Check item 3: IAM users do not have sufficient permissions to pull images.

   If you have enabled Enterprise Project Management Service (EPS), you need to use your account to assign IAM users the permissions to access SWR so that the IAM users can pull private images in your account.

   You can assign permissions to IAM users in either of the following ways:

   -  Assign permissions on the details page of an image. With granted permissions, IAM users can read, edit, and manage this image. For details, see `Granting Permissions for a Specific Image <https://docs.otc.t-systems.com/software-repository-container/umn/user_permissions.html>`__.
   -  Assign permissions on the details page of an organization. With granted permissions, IAM users can read, edit, and manage all images in the organization. For details, see `Granting Permissions for an Organization <https://docs.otc.t-systems.com/software-repository-container/umn/user_permissions.html>`__.

-  Check item 4: The Docker version used for image packaging is outdated.

   The image failed to be pulled, and the following error information is displayed:

   .. code-block::

      failed to pull and unpack image "****": failed to unpack image on snapshotter devmapper: failed to extract layer
      sha256:xxxxxx: failed to get reader from content store: content digest sha256:xxxxxx: not found

   **Cause**: The Docker version used to build the image is outdated (earlier than v1.10). Some image packaging standards are no longer supported by the community.

   **Solution**: Use Docker v1.11 or later to rebuild the image and push it to SWR, upgrade the workload image tag and pull it again.

-  Check item 5: VPC endpoints are not configured.

   If the OBS SDK or domain name needs to be invoked in the container during workload creation, you need to purchase a VPC endpoint for accessing OBS.

   For details, see :ref:`Creating VPC Endpoints <cci_01_0005__section1370153917546>`.

   **Solution**: If you use a repository of SWR Enterprise Edition, configure a VPC endpoint for OBS and create the workload again. If you use an SWR public image repository, configure two VPC endpoints (one for OBS and one for SWR) and create the workload again.

Container Restart Failure
-------------------------

If there is an event on the workload details page indicating that the container failed to restart, perform the following operations to locate the fault:

-  Check item 1: Check whether there are port conflicts.

   #. Click the abnormal workload.

   #. Locate the pod where the container failed to start and click **View YAML** to check whether the container port conflicts with that of another container.

      |image1|

      **Solution**: Create the workload again and configure a correct port. Ensure that the port does not conflict with other ports.

-  Check item 2: Check whether the workload is abnormal.

   Check whether the workload startup command is correctly executed or there is a workload fault.

   **Solution**: Create the workload again and configure a correct startup command.

-  Check item 3: Check whether the workload health check failed.

   If a liveness probe is configured for the workload and the number of health check failures exceeds the failure threshold, the container will be restarted. On the workload details page, if Kubernetes events contain "Liveness probe failed: ……", the health check fails.

   **Solution**: Reconfigure the health check.

What Should I Do If the Message "all nodes are unavailable" Is Displayed in a Pod Event?
----------------------------------------------------------------------------------------

This is a message for normal scheduling when CCI dynamically requests resources.

-  **Normal**: This message is displayed during the initial startup of the pod (usually within dozens of seconds). The message means that the scheduler is preparing compute resources for you in real time. After the resources are ready, the pod status changes to **Running**. No action is required.
-  **Configuration exception**: If the pod remains in the **Pending** state for a long time (for example, more than 3 minutes) and an error is reported, the CPU and memory you configure (for example, the resource requests) do not meet the specifications supported by CCI. Check and adjust the resource specifications in the YAML file.

What Should I Do If the Message "network has no available port or maybe port is acquiring" Is Displayed During Pod Creation?
----------------------------------------------------------------------------------------------------------------------------

This is a message for a normal intermediate state when the pod is waiting for the network resource (such as a network interface or IP port).

-  **Normal**: This message means that CCI is dynamically requesting and configuring a network interface for the pod. This is a normal phase during pod creation and does not affect services. Generally, the pod can start up after the network resource is ready. No action is required.
-  **Exception**: If the pod remains in this state for a long time (for example, more than 3 minutes) and cannot start up, check whether the VPC subnet selected for the pod has available IP addresses.

Other Check Items
-----------------

If the workload is abnormal, the application running in the container may fail to start. In this case, you can manually run the startup command and locate and rectify the fault based on the error message. Take the following steps:

#. Configure the startup command shown in the figure for the workload. In this way, the application will not be started after the pod is started, and no operation will be performed.

   .. note::

      Before running the startup command, ensure that the **/bin/bash** command in the image is available.

#. After the pod is started, locate the pod and click **View Terminal** in the **Operation** column. Then select the corresponding container, manually run the startup command, and locate and rectify the fault based on the error message.

.. |image1| image:: /_static/images/en-us_image_0000002254855193.png
