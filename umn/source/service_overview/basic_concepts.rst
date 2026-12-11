:original_name: cci_03_1005.html

.. _cci_03_1005:

Basic Concepts
==============

CCI provides Kubernetes-like APIs based on the Kubernetes ecosystem and allows you to create associated resources through the console or APIs. Before using CCI, familiarize yourself with the basic concepts to better understand the service.

Image
-----

An image is a special file system that provides the programs, libraries, resources, and configuration files required for running a container. It also contains configuration parameters, for example, anonymous volumes, environment variables, and users. An image does not contain any dynamic data, and its content will not be changed after creation.

Container
---------

The relationship between an image and a container is similar to that between a class and an instance in object-oriented programming. Images are static, while containers are running entities of images. A container can be created, started, stopped, deleted, and suspended.

Namespace
---------

**What Is a Namespace?**

A namespace is a logical isolation mechanism that partitions a single Kubernetes cluster into multiple independent virtual clusters. It resolves naming conflicts and resource contention when multiple teams or environments share the same compute infrastructure. Its core value lies in resource visibility control and granular capacity quota management. When you have a large number of projects and personnel, you can define namespaces based on project attributes, such as production, testing, and development.

**Why Do We Need Namespaces?**

As cloud-native deployments scale, enterprises frequently consolidate development, testing, and production environments onto shared infrastructure. Without isolation, this creates critical risks: Team A may inadvertently modify or delete Team B's workloads. Services with identical names in different environments conflict. A non-production workload with traffic spikes can exhaust cluster quotas, degrading critical production services. Namespaces mitigate these risks by providing logically isolated execution environments with controlled resource boundaries.

**What Are the Key Advantages?**

-  **Name and visibility isolation**: Each namespace maintains an independent scope. A pod named **frontend** in namespace A is fully distinct from a pod named **frontend** in namespace B.
-  **Resource quota enforcement**: ResourceQuota objects bound to namespaces enforce hard limits on CPU, memory, and object counts, preventing resource exhaustion by misbehaving or low-priority workloads.

**Namespace Applications**

-  **Multi-environment lifecycle management**: Operations teams can use namespaces to create isolated development, testing, and production environments within the same infrastructure, ensuring clean phase separation.
-  **Multi-tenant and department cost allocation**: Large enterprises can isolate resource pools by department, enforcing security boundaries and enabling accurate resource usage tracking for chargeback.

**How Namespaces Work**

Namespaces operate through the Kubernetes API server, which filters and isolates object metadata. When a user queries or operates on resources, the request is scoped to a specific namespace, either explicitly specified or resolved from a default context. The system validates the user's permissions on that namespace before processing the request. For creation operations, the admission controller verifies that sufficient CPU and memory quotas remain. If quotas are exhausted, the request is rejected. This mechanism ensures orderly resource consumption across the cluster.

**Namespace Operations and Features**

When creating a namespace on the CCI console, you must associate it with a specific VPC and subnet. In CCI, namespaces not only logically isolate application definitions and quotas, but also leverage VPC capabilities to achieve robust underlying network isolation. You can manage CIDR block allocation and CPU/memory limits for each namespace on the CCI namespace management page.

Pod
---

**What Is a Pod?**

A pod is the smallest deployable unit of computing that you can create and manage. A pod is a group of one or more containers, with shared storage resources, a unique IP address, and a specification for how to run the containers.


.. figure:: /_static/images/en-us_image_0197841641.png
   :alt: **Figure 1** Pod

   **Figure 1** Pod

Pods can be used in either of the following ways:

-  One pod that runs a single container: This is the most common use case. You can think of a pod as a wrapper around a single container, and the pod can be managed directly rather than the container.
-  One pod runs multiple containers that need to work together.

Generally, pods are not created directly but are created through workloads, for example, Deployments. A workload can have multiple pods and enjoy replica management, rolling upgrade, and self-healing. Generally, pods are created from a pod template.

**Why Do We Need Pods?**

Modern cloud-native applications often require multiple auxiliary processes to deliver complex services. Packing the main application, log collection, and traffic proxy into a single container bloats the image and violates the single-responsibility principle. Deploying processes separately complicates network communication and shared storage configuration. Pods solve this by binding closely related containers into a single schedulable unit, ensuring decoupled containerization with efficient collaboration.

**What Are the Advantages?**

-  **Unified lifecycle**: All containers in a pod are created and destroyed together. Sidecars and the main service container always run on the same node.
-  **Shared network namespace**: All containers in a pod share the same IP address and port space, enabling high-performance localhost communication without network overhead.
-  **Shared storage volumes**: A volume defined at the pod level can be mounted by all containers, enabling low-latency data exchange.

**Pod Applications**

-  **Sidecar log collection**: Operations teams can deploy an Nginx container alongside a Log Tank Service (LTS) collector in the same pod. This colocation enables low-latency log extraction from the web service and centralized forwarding to the logging backend.
-  **Service mesh**: In the microservice architecture, pods enable non-intrusive injection of network proxies (for example, Envoy) as sidecars, implementing traffic governance and security controls without modifying application code.

**How a Pod Works**

A pod's lifecycle begins when the Kubernetes API server receives a user-submitted YAML configuration file. In CCI, the scheduler allocates the underlying compute resources required to run the pod. Once resources are assigned, the system first launches a Pause container, which serves as the pod's root container. This container initializes the pod's network namespace and mounts the foundational storage volumes that will be shared across all subsequent containers. Following this initialization, the system starts any defined init containers and the main service containers in sequence. These application containers are automatically attached to the network and storage environment established by the Pause container. Once all containers are running, they collaborate to deliver the unified service defined in the pod specification.

**Pod Features and Operations**

In CCI, pods are fully managed, no underlying VM provisioning is required. When creating a pod, you can mount high-performance SFS Turbo or OBS parallel file systems as pod-level volumes via console or API. In addition, CCI allows you to allocate VPC network interfaces directly to pods for efficient, secure network communication.

Init Container
--------------

An init container is a type of container that starts and exits before the application containers start in a pod. If there are multiple init containers, they will be started in the defined sequence. The data generated in the init containers can be used by the application containers because storage volumes in a pod are shared.

Init containers are designed to perform initialization tasks and can be used in multiple resources, such as Deployments and jobs.

For details, see `Init Containers <https://kubernetes.io/docs/concepts/workloads/pods/init-containers/>`__.

Label
-----

A label is a key-value pair attached to an object and is used to transfer user-defined attributes.

Labels are often used to select objects that meet conditions from a group of objects. Labels are currently the most important node grouping method.

For example, you may create labels (**tier=frontend**, **app=myapp**) to mark frontend pods and labels (**tier=backend**, **app=myapp**) to mark backend pods. You can then use selectors to select pods with specific labels and use Services to access these pods or run Deployments inside these pods.

For details, see `Labels <https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/>`__.


.. figure:: /_static/images/en-us_image_0197831172.png
   :alt: **Figure 2** Pods organized with labels

   **Figure 2** Pods organized with labels

Deployment
----------

**What Is a Deployment?**

A Deployment is a Kubernetes controller that manages the desired state of pod replicas. It automates application lifecycle operations, including scaling, rolling updates, and fault recovery, that are slow and error-prone when performed manually. Its core value lies in ensuring a specified number of pods run continuously and stably, while supporting seamless rolling releases at the service level. Deployments are a standard workload resource in Kubernetes.

A Deployment can contain one or more pods. Each pod has the same role, and the system automatically distributes requests to the pods of a Deployment. Multiple pods in the same Deployment can share storage by mounting the same volume (such as a PVC). Whether storage is shared depends on the configured volume type and access mode.

When using a Deployment, you only need to describe your desired pod status. The Deployment will help you change the pod status to the target status.

For details, see `Deployments <https://kubernetes.io/docs/concepts/workloads/controllers/deployment/>`__.

**Why Do We Need Deployments?**

Enterprises typically run multiple identical application instances to ensure high availability. However, hardware failures or network disruptions can cause instances to crash, and replacing all instances simultaneously during version upgrades introduces service downtime. Deployments provide a declarative automation mechanism that recovers failed pods automatically and enables zero-downtime version upgrades.

**What Are the Key Advantages?**

-  **Self-healing**: If a pod becomes unhealthy or is deleted unexpectedly, the controller detects the discrepancy and launches a new pod to maintain the desired replica count.
-  **Rolling updates**: Pods are replaced incrementally according to a configurable strategy (for example, 25% at a time). If the new version fails validation, you can roll back to the previous stable version with a single operation.
-  **Flexible scaling**: You can manually adjust the number of pods to match service demand, or integrate HPA to automate resource scaling based on real-time metrics.

**Deployment Applications**

-  **High-traffic web services and API gateways**: When handling massive user traffic, Deployments enable multi-replica deployment with built-in load balancing, ensuring high-concurrency request processing and eliminating single points of failure.
-  **Microservice continuous delivery**: When development teams release new features frequently, Deployments provide rolling update capabilities that enable smooth version transitions without affecting user experience.

**How a Deployment Works**

Architecturally, Deployments do not manage pods directly. Instead, they delegate this to ReplicaSets, which they create and orchestrate. The core mechanism is declarative state reconciliation. When a user submits a desired state, for example, three replicas of an Nginx application, the cluster control plane continuously evaluates the running state against this specification through a control loop. If the actual pod count falls below the desired count due to a failure, the controller instructs the scheduler to create a replacement pod. During an upgrade, the controller creates a new ReplicaSet for the updated version and gradually scales it out while scaling in the old ReplicaSet according to the configured strategy. This autonomous reconciliation enables the system to maintain availability without manual intervention.

**Deployment Features and Operations**

In CCI, you can create and manage Deployments on the **Workloads** > **Deployments** page. The graphical wizard requires only the container image path, CPU and memory limits, replica count, and network access policies. CCI then automates the deployment. To upgrade a workload, simply update the image tag on the console. CCI handles the rolling update automatically.

Service
-------

Pods are mortal. They can be created and destroyed. Once destroyed, they cannot be resurrected. Pod controllers create and destroy pods dynamically (for example, during scaling or rolling upgrades). Each pod obtains its own IP address, but the IP address is not always stable or dependable. This leads to a problem: if a group of pods (backends) provides services to another group of pods (frontends) inside a cluster, how do those frontends find out and connect to the corresponding backends?

A Service is a method of exposing a network application running in a pod or a group of pods as a network service. Each Service object defines a logical set of endpoints (usually pods) and policies for accessing these pods.

Consider an image processing backend that is running with three pod replicas as an example. These replicas are interchangeable. This means the frontend does not need to know which replica it calls. The pods in the backend may change, and the frontend does not need to be aware of that or keep track of the backend status. A Service enables this decoupling.

For details, see `Service <https://kubernetes.io/docs/concepts/services-networking/service/>`__.

ConfigMap
---------

A ConfigMap is used to store configuration data in key-value pairs or in configuration files. ConfigMaps are similar to secrets, but they can store non-confidential data using strings.

For details, see `ConfigMaps <https://kubernetes.io/docs/concepts/configuration/configmap/>`__.

Secret
------

A secret is an object for storing sensitive data such as authentication information, certificates, and private keys. Secrets can be used as environment variables or in other ways when a container is started.

For details, see `Secrets <https://kubernetes.io/docs/concepts/configuration/secret/>`__.
