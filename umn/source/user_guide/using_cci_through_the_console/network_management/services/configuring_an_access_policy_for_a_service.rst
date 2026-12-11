:original_name: cci_01_0120.html

.. _cci_01_0120:

Configuring an Access Policy for a Service
==========================================

Overview
--------

You can add IP addresses to a trustlist or blocklist to control access to a load balancer associated with the Service.

-  Trustlist: Only the IP addresses in the trustlist can access the load balancer.
-  Blocklist: IP addresses in the blocklist are not allowed to access the load balancer.

Prerequisites
-------------

IP address groups have been created on the ELB console.

Configuring an Access policy
----------------------------

#. Log in to the CCI console.

#. In the navigation pane, choose **Services**. On the right of the page, click **Create from YAML**.

#. Import or create a YAML file. For details about the parameters, see :ref:`Table 1 <cci_01_0120__table463010421402>`.

   The following are example files in different formats:

   -  Resource description in the **Service.yaml** file

      .. code-block::

         apiVersion: cci/v2
         kind: Service
         metadata:
           name: kubectl-test
           namespace: kubectl
           annotations:
             kubernetes.io/elb.class: elb
             kubernetes.io/elb.id: "1234567890" # Load balancer ID. Only dedicated load balancers are supported.
             kubernetes.io/elb.acl-id: "<your_acl_id>"               # ID of your ELB IP address group
             kubernetes.io/elb.acl-type: "white"                   # Trustlist for access control
         spec:
           selector:
             app: kubectl-test
           ports:
             - name: service-0
               targetPort: 80   # Container port
               port: 12222      # Access port
               protocol: TCP    # Protocol used to access the workload
           type: LoadBalancer

   -  **Service.json** resource description (For field details, see the preceding YAML file.)

      .. code-block::

         {
             "apiVersion": "cci/v2",
             "kind": "Service",
             "metadata": {
                 "name": "kubectl-test",
                 "namespace": "kubectl",
                 "annotations": {
                                 "kubernetes.io/elb.class": "elb",
                     "kubernetes.io/elb.id": "1234567890",
                                 "kubernetes.io/elb.acl-id": "<your_acl_id>",
                                 "kubernetes.io/elb.acl-type": "white"
                 }
             },
             "spec": {
                 "selector": {
                     "app": "kubectl-test"
                 },
                         "type": "LoadBalancer",
                         "ports": [
                     {
                         "name": "service-0",
                         "targetPort": 80,
                         "port": 12222,
                         "protocol": "TCP"
                     }
                 ]
             }
         }

#. Click **OK**. Access the workload through the load balancer's IP address and port in the format of *<IP-address>:<port>*.

   -  If a trustlist is used for access control, only the IP addresses in the trustlist can access the load balancer.
   -  If a blocklist is used for access control, the IP addresses in the blocklist cannot access the load balancer.

.. _cci_01_0120__table463010421402:

.. table:: **Table 1** Annotations for ELB access control

   +----------------------------+-----------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter                  | Type                  | Description                                                                                                                                                                                                                                  |
   +============================+=======================+==============================================================================================================================================================================================================================================+
   | kubernetes.io/elb.acl-id   | String                | -  If this parameter is not specified, CCI does not modify access control settings on ELB.                                                                                                                                                   |
   |                            |                       |                                                                                                                                                                                                                                              |
   |                            |                       | -  If this parameter is set to the IP address group ID of the load balancer, access control is enabled, and you need to configure an IP address blocklist or trustlist for the load balancer.                                                |
   |                            |                       |                                                                                                                                                                                                                                              |
   |                            |                       | -  You can enter a maximum of five IP address group IDs separated by commas (,).                                                                                                                                                             |
   |                            |                       |                                                                                                                                                                                                                                              |
   |                            |                       | -  To obtain an IP address group ID, take the following steps:                                                                                                                                                                               |
   |                            |                       |                                                                                                                                                                                                                                              |
   |                            |                       |    Log in to the console. In the **Service List**, choose **Networking** > **Elastic Load Balance**. On the **Network Console**, choose **Elastic Load Balance** > **IP Address Groups** and copy the **ID** of the target IP address group. |
   +----------------------------+-----------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | kubernetes.io/elb.acl-type | String                | This parameter is mandatory when you configure an IP address blocklist or trustlist for a load balancer.                                                                                                                                     |
   |                            |                       |                                                                                                                                                                                                                                              |
   |                            |                       | -  **black**: indicates the blocklist. IP addresses in the selected IP address groups cannot access the load balancer.                                                                                                                       |
   |                            |                       | -  **white**: indicates the trustlist. Only IP addresses in the selected IP address groups can access the load balancer.                                                                                                                     |
   |                            |                       |                                                                                                                                                                                                                                              |
   |                            |                       | If **kubernetes.io/elb.acl-id** is specified but **kubernetes.io/elb.acl-type** is not, the trustlist is used by default.                                                                                                                    |
   +----------------------------+-----------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
