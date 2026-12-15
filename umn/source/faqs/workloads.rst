:original_name: cci_faq_0003.html

.. _cci_faq_0003:

Workloads
=========

Why Can't the Service Performance Meet the Expectation?
-------------------------------------------------------

The underlying resources of CCI are shared by multiple tenants. To ensure service stability, there is traffic control on the underlying resources such as disk I/O. For containers, the read and write operations on the **rootfs** directory and the standard output of workload logs are limited. If the service performance does not meet your expectations, identify the cause from the following:

-  **Cause 1: Service containers print a large number of log files to stdout streams.**

   CCI limits the forwarding traffic of standard output. If there are more than 1 MB of service logs per second, a log volume should be used to report logs to Application Operations Management (AOM). For details, see :ref:`Log Management <cci_01_0037>`. Alternatively, you can output logs to an SFS Turbo volume and use sidecar containers to run an open-source component such as Fluent Bit to report logs to your self-managed log centers. If a large number of logs are printed to stdout streams, the service performance may be affected due to the limit.

-  **Cause 2: Service containers have high I/O read and write operations on the rootfs disk.**

   CCI limits the I/O of the container's system disk (**rootfs**). If a process may have high disk I/O operations (bandwidth > 6 Mbit/s, IOPS > 1,000) or is sensitive to the disk I/O performance, do not execute it in **rootfs**. For example, frequently printing logs to **rootfs** may cause frequent read and write operations on it. You can place files that are not frequently read and written and service-related configuration files in **rootfs**. For high I/O file operations, select log volumes or FlexVolume (created or deleted with the pod), or persistent SFS Turbo volumes based on your service requirements. High I/O operations in **rootfs** may affect the service performance due to the disk I/O limit.

Rectify the fault in a timely manner to prevent the service performance from being affected.

How Do I Set the Quantity of Pods?
----------------------------------

-  You can set the number of pods when creating a workload.

   -  When creating a workload using YAML, you can directly set the number of pods.

   -  When creating a workload on the console, you can specify the number of pods.

-  After a workload is created, click **Edit YAML** and modify **replicas**.

How Do I Set Probes for a Workload?
-----------------------------------

CCI supports liveness, readiness, and startup probes. You can set them when creating a workload. For details, see :ref:`Setting Health Check Parameters <cci_01_0013>`.

How Do I Configure an Auto Scaling Policy?
------------------------------------------

CCI supports custom auto scaling policies. For details, see :ref:`Scaling a Workload <cci_01_0015>`.

What Do I Do If the Container Created from the Sample Image Fails to Run?
-------------------------------------------------------------------------

If you have enabled SWR but have not pushed any image to SWR, SWR will build an image named **sample**. However, this image cannot run. You are advised to use an image on the **Open Source Images** tab to create a workload.

How Do I View the Pods After I Delete a Deployment by Calling the API?
----------------------------------------------------------------------

The value of the **propagationPolicy** field in the API request for deleting a Deployment indicates whether pods are deleted along with the Deployment. This field can be set to **Foreground** or **Background**.

Does CCI Support Container Startup in Privileged Mode?
------------------------------------------------------

Currently, CCI does not support the privileged mode.

In other scenarios, you should use security contexts for fine-grained permissions control, thereby ensuring the security and reliability of the container running environment.

Why Does the Anti-Affinity Policy of Pods Across Deployments Not Take Effect in CCI?
------------------------------------------------------------------------------------

CCI does not support hard anti-affinity of pods across Deployments.

If you want to schedule pods of different Deployments to different AZs, you can use node anti-affinity.

Why Does Pod Affinity Not Take Effect in CCI?
---------------------------------------------

CCI does not support pod affinity. Only pod anti-affinity is supported.
