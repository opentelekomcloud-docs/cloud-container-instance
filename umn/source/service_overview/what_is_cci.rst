:original_name: cci_03_1001.html

.. _cci_03_1001:

What Is CCI?
============

Overview
--------

Cloud Container Instance (CCI) is a serverless container engine that allows you to run containers without creating or managing server clusters.

Traditionally, to run containerized workloads, you need to create a server cluster first. In the serverless model, a cloud provider runs servers and dynamically allocates resources so that you can build and run applications without having to worry about server statuses. This model helps you improve development efficiency and reduce IT costs.

.. note::

   CCI is in the beta phase. To use the service, contact customer service.

The serverless architecture of CCI allows you to deploy and run containerized workloads via the console or API.


.. figure:: /_static/images/en-us_image_0000002219803578.png
   :alt: **Figure 1** Using CCI

   **Figure 1** Using CCI

Functions
---------

**One-Stop Container Lifecycle Management**

CCI allows you to run containers without creating or managing server clusters. In the serverless architecture, you can deploy and run containerized workloads via the console or API.

**Different Ways for Network Access**

Network access and load balancing at Layer 4 are available to meet scenario-specific needs.

**Persistent Storage Volumes**

CCI allows data to be stored in cloud storage. Currently, SFS Turbo can be used for persistent storage.

**Ultra-fast Auto Scaling**

CCI allows you to define scaling policies and can complete auto scaling in seconds. In addition, these policies can be combined flexibly to handle traffic bursts during peak hours.

**Comprehensive Container Monitoring**

The resources consumed by containers are monitored, such as the CPU usage and memory usage, from which you can view the container status in real time.

Architecture
------------

CCI is a serverless container service. CCI's converged resource pool integrates network and storage services, allowing you to easily deploy and run containerized workloads through the console or APIs.

-  CCI works with network and storage services of the cloud platform to provide robust network and storage performance.
-  The QingTian architecture fueled by hardware-software synergy brings excellent performance and user experience.
-  Virtualization provides security isolation and works with in-house hardware virtualization acceleration technologies and custom container OSs to allow you to create high-performance pods for running workloads.
-  With unified resource management and workload scheduling, you do not need to manage clusters.
-  Capabilities, such as quick workload deployment, elastic load balancing, and fast auto scaling, help iterate services quickly.
