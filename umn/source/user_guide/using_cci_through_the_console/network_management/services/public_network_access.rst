:original_name: cci_01_0020.html

.. _cci_01_0020:

Public Network Access
=====================

Overview
--------

Workloads can be accessed over the public network. For this to work, you need to create a Service of the LoadBalancer type and configure a public network load balancer in the same VPC as the workload.

Constraints
-----------

-  The load balancer must be in the same VPC as the workload.
-  You should familiarize yourself with the constraints on EIPs.
-  Only dedicated load balancers can be associated with the Services, and each load balancer must have an EIP bound.

Creating a Service for an Existing Workload
-------------------------------------------

You can create a Service for a workload after it is created. Creating a Service has no impact on the workload. Once created, the Service can be used by the workload for network access immediately.

#. Log in to the CCI console.

#. In the navigation pane, choose **Services**. On the right of the page, click **Create from YAML**.

#. Import or create a YAML file.

   The following are example files in different formats:

   -  Resource description in the **Service.yaml** file

      .. code-block::

         apiVersion: cci/v2
         kind: Service
         metadata:
           name: service-1
           namespace: hyctest
           annotations:
             kubernetes.io/elb.class: elb
             kubernetes.io/elb.id: "123456789"                             # Load balancer ID. Only dedicated load balancers are supported.
             kubernetes.io/elb.protocol-port: "http:80,https:81"           # Load balancer's protocols and ports. The ports must be the same as those in spec.ports.
             kubernetes.io/elb.cert-id: "123456789"                        # ID of the ELB certificate
             kubernetes.io/elb.l7-keepalive-timeout: "0"                   # Idle timeout of the Layer 7 listener
             kubernetes.io/elb.l4-keepalive-timeout: "10"                  # Idle timeout of the Layer 4 listener
         spec:
           ports:
             - name: service-1
               protocol: TCP
               port: 80        # Access port
               targetPort: 80   # Container port
             - name: service-2
               protocol: TCP
               port: 81
               targetPort: 81
             - name: service-3
               protocol: TCP
               port: 82
               targetPort: 82
             - name: service-4
               protocol: UDP
               port: 83
               targetPort: 83
           selector:
             app: a
           type: LoadBalancer

   -  **Service.json** resource description (For field details, see the preceding YAML file.)

      .. code-block::

         {
                 "apiVersion": "cci/v2",
             "kind": "Service",
         "metadata": {
                 "name": "service-1",
                 "namespace": "hyctest",
                 "annotations": {
                     "kubernetes.io/elb.class": "elb",
                         "kubernetes.io/elb.id": "123456789",
                     "kubernetes.io/elb.protocol-port": "http:80,https:81",
                     "kubernetes.io/elb.cert-id": "123456789",
                     "kubernetes.io/elb.l7-keepalive-timeout": "0",
                     "kubernetes.io/elb.l4-keepalive-timeout": "10"
                 }
             },
             "spec": {
                 "ports": [
                     {
                         "name": "service-1",
                         "protocol": "TCP",
                         "port": 80,
                         "targetPort": 80
                     },
                     {
                         "name": "service-2",
                         "protocol": "TCP",
                         "port": 81,
                         "targetPort": 81
                     },
                     {
                         "name": "service-3",
                         "protocol": "TCP",
                         "port": 82,
                         "targetPort": 82
                     },
                     {
                         "name": "service-4",
                         "protocol": "UDP",
                         "port": 83,
                         "targetPort": 83
                     }
                 ],
                 "selector": {
                     "app": "a"
                 },
                 "type": "LoadBalancer"
             }
         }

#. Click **OK**. Access the workload through the load balancer's EIP and port in the format of *<EIP>:<port>*.

What If a Workload Cannot Be Accessed over the Public Network?
--------------------------------------------------------------

-  A workload can only be accessed over the public network when it is in the running state. If your workload is abnormal or not ready, it cannot be accessed over the public network.
-  It may take one to three minutes from the time when the workload was created to the time for it to be ready for access from the public network. During this time period, the network routes have not yet been configured. As a result, the workload cannot be accessed over the public network.
-  If a workload is inaccessible 3 minutes after it is created and there is no alarm event, a possible cause is that the container port is not being listened on. You need to use the image to check whether the container port is being listened on. If the container port is being listened on, the access failure may be caused by the load balancer. In this case, you need to check the load balancer.

Updating a Service
------------------

After a Service is created, you can update its access port.

#. Log in to the CCI console.

#. In the navigation pane, choose **Services**. On the **Services** page, select the target namespace, locate the Service, and click **Edit YAML** in the **Operation** column.

#. Only the access port can be modified.

   **spec.ports[i].port** indicates the access port. The port number ranges from **1** to **65535**.

   .. note::

      After a Service of the LoadBalancer type is created, the listener's protocol cannot be changed (for example, the protocol cannot be changed from TCP to UDP or from HTTP to HTTPS). To change the protocol, you need to delete the Service and create another one.

#. Click **OK**. The Service will be updated for the workload.
