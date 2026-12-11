:original_name: cci_04_0021.html

.. _cci_04_0021:

Exposing Basic Pod Information to Containers Through Environment Variables
==========================================================================

If you want a pod to expose its basic information to the container running in the pod, you can use the Kubernetes `downward API <https://kubernetes.io/docs/tasks/inject-data-application/environment-variable-expose-pod-information/>`__ to inject environment variables. This section describes how to add environment variables to the definition of a Deployment or a pod to obtain the pod's namespace, name, UID, IP address, region, and AZ.

When CCI creates a pod and schedules it onto a node, the region and AZ information of the node is added to the pod's annotations.

In this case, the format of the pod's annotations is as follows:

.. code-block::

   apiVersion: cci/v2
   kind: Pod
   metadata:
     annotations:
       topology.kubernetes.io/region: "{{region}}"   # Region of the node
       topology.kubernetes.io/zone: "{{available-zone}}" # AZ of the node

Deployment Configuration Example
--------------------------------

The following example shows how to use environment variables to obtain basic pod information.

.. code-block::

   kind: Deployment
   apiVersion: cci/v2
   metadata:
     name: cci-downwardapi-test
     namespace: cci-test  # Enter a specific namespace.
   spec:
     replicas: 2
     selector:
       matchLabels:
         app: cci-downwardapi-test
     template:
       metadata:
         labels:
           app: cci-downwardapi-test
       spec:
         containers:
           - name: container-0
             image: 'library/euleros:latest'
             command:
               - /bin/bash
               - '-c'
               - while true; do echo hello; sleep 10; done
             env:
              - name: MY_POD_UID
                valueFrom:
                  fieldRef:
                    fieldPath: metadata.uid
              - name: MY_POD_NAME
                valueFrom:
                  fieldRef:
                    fieldPath: metadata.name
              - name: MY_POD_NAMESPACE
                valueFrom:
                  fieldRef:
                    fieldPath: metadata.namespace
              - name: MY_POD_IP
                valueFrom:
                  fieldRef:
                    fieldPath: status.podIP
              - name: REGION
                valueFrom:
                  fieldRef:
                    fieldPath: metadata.annotations['topology.kubernetes.io/region']
              - name: ZONE
                valueFrom:
                  fieldRef:
                    fieldPath: metadata.annotations['topology.kubernetes.io/zone']
             resources:
               limits:
                 cpu: 500m
                 memory: 1Gi
               requests:
                 cpu: 500m
                 memory: 1Gi

When the Deployment starts, you can view the pod information exposed to the container through environment variables.
