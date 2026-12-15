:original_name: cci_03_1006.html

.. _cci_03_1006:

Related Services
================

CCI needs to be interconnected with other cloud services and requires permissions to access these cloud services.

-  **SoftWare Repository for Container (SWR)**

   SWR provides easy, secure, and reliable management of container images throughout their lifecycles, facilitating quick deployment of containerized services.

   You can create workloads using SWR images.

-  **Virtual Private Cloud (VPC)**

   VPC allows you to isolate online resources with virtual private networks. You can configure a CIDR block for a VPC, create subnets in a VPC, and configure security groups, assign EIPs, and allocate bandwidth for instances in a VPC.

   When creating a namespace, you must associate it with a VPC. All containers to be created in the namespace will run in this VPC.

-  **Elastic Load Balance (ELB)**

   ELB automatically distributes incoming traffic to multiple backend servers to balance the loads. It enhances an application's fault tolerance and capabilities of providing services externally.

   An elastic load balancer allows access to containers from an external network.

-  **Application Operations Management (AOM)**

   AOM is a one-stop platform for O&M personnel to monitor application and resource operating statuses in real time. By analyzing dozens of metrics, alarms, and logs, you can quickly locate root causes to ensure services run normally.

   AOM collects basic metrics of containers running in CCI, facilitating resource monitoring.

-  **Scalable File Service Turbo (SFS Turbo)**

   SFS Turbo provides high-performance file storage (NAS) that can be scalable to 320 TB. It can provide high availability and durability for workloads dealing with massive small files and applications that require low latency and high IOPS.

   You can mount file systems to containers for persistent storage when creating workloads.

-  **Log Tank Service (LTS)**

   LTS is a log platform that features high performance, cost effectiveness, rich functions, and high availability. It provides multiple modes to ingest massive logs to LTS. It is integrated with log search, SQL analysis, and log processing engines.

   LTS helps collect container logs and dumps log files so that you can view and search for logs later.

-  **Cloud Trace Service (CTS)**

   CTS records operations on your cloud resources, allowing you to query, audit, and backtrack resource operation requests initiated from the management console or open APIs as well as responses to those requests.
