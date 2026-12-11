:original_name: cci_03_1007.html

.. _cci_03_1007:

Notes and Constraints
=====================

This section describes the notes and constraints on using CCI.

Image Pull Constraints
----------------------

VPC endpoints are required to pull images from SWR. Currently, VPC endpoints cannot be created automatically. Therefore, before using CCI, you need to manually create VPC endpoints. If there are no VPC endpoints, an error message will be displayed, indicating that the image fails to be pulled when you create a pod or Deployment.

You need the following VPC endpoints:

-  To pull images from a repository of SWR Enterprise Edition, you need to purchase a VPC endpoint for OBS.
-  To pull images from the SWR public image repository, you need to purchase a VPC endpoint for SWR and a VPC endpoint for OBS. For details, see :ref:`Purchasing VPC Endpoints <cci_01_0005__section1370153917546>`.

   .. note::

      CCI is deployed in multiple clusters based on VPCs. The default route tables of some clusters already contain routes to the CIDR blocks of internal services such as OBS. When pods are scheduled to these clusters, they can directly access OBS to pull images. In this case, images can be pulled successfully even if no VPC endpoint is created. However, pod scheduling locations cannot be guaranteed. To ensure that all pods can pull images stably, you still need to create the corresponding VPC endpoint as required.

Constraints on Pod Specifications
---------------------------------

The following table lists the pod specifications.

.. table:: **Table 1** Supported pod specifications

   =============== ============================
   Container vCPUs Container Memory (GiB)
   =============== ============================
   0.25            0.5, 1, and 2
   0.5             0.5, 1, 2, 3, and 4
   1               1 to 8 (increment: 1 GiB)
   2               2 to 16 (increment: 1 GiB)
   4               4 to 32 (increment: 1 GiB)
   8               8 to 64 (increment: 4 GiB)
   16              16 to 128 (increment: 8 GiB)
   32              32, 64, 128, and 256
   48              96, 192, and 384
   64              128, 256, and 512
   =============== ============================

.. note::

   For pods running on CCI, the OS and CCI occupy some underlying resources. In some extreme scenarios, the actual memory usage of a pod may not reach the memory in the pod specifications. If you need to use all resources defined in the specifications, CCI allows you to reserve system overhead. For details, see :ref:`Increasing the Reserved System Overhead <cci_01_1145>`.

Constraints on Pod Storage Space
--------------------------------

If no EVS disk is mounted, application data is stored in container's rootfs. The following table lists the default storage space of each pod.

.. table:: **Table 2** Default storage space of each pod

   ===================== =============
   Pod Type              Storage Space
   ===================== =============
   General-computing pod 30 GiB
   ===================== =============

.. note::

   As the OS and CCI occupy some underlying resources, the disk usage cannot reach the default storage space in actual use. In addition, the larger the pod specifications you select, the more the system resources are occupied. By default, if the ephemeral storage of a pod exceeds 20 GiB, you can expand the pod storage as needed. For details, see :ref:`Adding Ephemeral Storage Capacity <cci_04_0016>`.

Constraints on Services
-----------------------

-  For Services of the LoadBalancer type, only dedicated load balancers are available. If a Service of the LoadBalancer type is used, the pods can only have IPv4 IP addresses. IPv6 addresses are not supported.
-  After a Service of the LoadBalancer type is created, the listener's protocol cannot be changed (for example, the protocol cannot be changed from TCP to UDP or from HTTP to HTTPS). To change the protocol, you need to delete the Service and create another one.
