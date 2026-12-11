:original_name: cci_01_0069.html

.. _cci_01_0069:

SFS Turbo Volumes
=================

CCI allows you to mount SFS Turbo volumes to container paths. SFS Turbo file systems are fast, on-demand, and scalable. They are suitable for DevOps, containerized microservices, and enterprise office applications.

Constraints
-----------

-  SFS Turbo file systems are billed on a pay-per-use basis.
-  The SFS Turbo file system must be in the same VPC as the workload. If they are in different VPCs, the workload cannot use the SFS Turbo file system for persistent storage.
-  Once an SFS Turbo file system is in use, the VPC where it is deployed cannot be changed. Changing the VPC will break connectivity, and containers in CCI will lose access to the file system.
-  If an SFS Turbo file system is deleted, any containers in CCI that mount it will become unavailable.

Creating an SFS Turbo Volume Using an API
-----------------------------------------

SFS Turbo file systems can only be used by CCI containers through static PVC binding.

#. .. _cci_01_0069__li13207364504:

   Create an SFS Turbo file system.

#. Create a PV.

   a. .. _cci_01_0069__li47951343131114:

      Obtain the IAM token.

      .. code-block::

          curl -i -k -H 'Accept:application/json' -H 'Content-Type:application/json;charset=utf8' -X POST -d '{"auth": {"identity":{"methods": ["password"],"password":{"user": {"name": "$username","password": "$password","domain": {"name": "$domain"}}}},"scope": {"project":{"name": "$project"}}}}' https://iam.eu-de.otc.t-systems.com/v3/auth/tokens | grep "X-Subject-Token"|awk -F ": " '{print $2}'|sed "s/\r//"

      |image1|

   b. Call the API for creating a PV.

      .. code-block::

          curl -H "X-Auth-Token:$token" -H 'Content-Type: application/json' -X POST -d @pv.json  -k -v https://cci.eu-de.otc.t-systems.com/apis/cci/v2/persistentvolumes

      In this command, **$token** is the IAM token obtained in :ref:`2.a <cci_01_0069__li47951343131114>`, and **pv.json** is the information about the PV to be created. The following is an example:

      .. code-block::

         {
                 "apiVersion": "cci/v2",
                 "kind": "PersistentVolume",
                 "metadata": {
                     "annotations": {
                     },
                     "name": "pv-sfs-test"
                 },
                 "spec": {
                     "accessModes": [
                         "ReadWriteMany"
                     ],
                     "capacity": {
                         "storage": "500Gi"
                     },
                     "csi": {
                         "driver": "sfsturbo.csi.everest.io",
                         "fsType": "nfs",
                         "volumeHandle": "**************",
                         "volumeAttributes": {
                             "everest.io/share-export-location": "*******"
                         }
                     },
                     "persistentVolumeReclaimPolicy": "Retain",
                     "storageClassName": "csi-sfsturbo",
                     "mountOptions": [
                     ]
                 }
             }

      .. _cci_01_0069__table1897325023619:

      .. table:: **Table 1** Key parameters

         +-------------------------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | Parameter                     | Mandatory       | Type            | Description                                                                                                                                                                                                                                 |
         +===============================+=================+=================+=============================================================================================================================================================================================================================================+
         | accessModes                   | Yes             | List            | Definition: storage access mode.                                                                                                                                                                                                            |
         |                               |                 |                 |                                                                                                                                                                                                                                             |
         |                               |                 |                 | Constraints: The value must be **ReadWriteMany** for SFS Turbo volumes.                                                                                                                                                                     |
         +-------------------------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | driver                        | Yes             | String          | Definition: storage driver that the volume depends on.                                                                                                                                                                                      |
         |                               |                 |                 |                                                                                                                                                                                                                                             |
         |                               |                 |                 | Constraints: The value must be **sfsturbo.csi.everest.io**.                                                                                                                                                                                 |
         +-------------------------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | fsType                        | Yes             | String          | Definition: storage instance type.                                                                                                                                                                                                          |
         |                               |                 |                 |                                                                                                                                                                                                                                             |
         |                               |                 |                 | Constraints: The value must be **nfs**, which indicates file system volumes.                                                                                                                                                                |
         +-------------------------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | volumeHandle                  | Yes             | String          | Definition: ID of the SFS Turbo file system.                                                                                                                                                                                                |
         |                               |                 |                 |                                                                                                                                                                                                                                             |
         |                               |                 |                 | Constraints: The ID must be that of an existing SFS Turbo file system.                                                                                                                                                                      |
         +-------------------------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | persistentVolumeReclaimPolicy | Yes             | String          | Definition: PV reclaim policy.                                                                                                                                                                                                              |
         |                               |                 |                 |                                                                                                                                                                                                                                             |
         |                               |                 |                 | Constraints: Only the **Retain** policy is supported.                                                                                                                                                                                       |
         |                               |                 |                 |                                                                                                                                                                                                                                             |
         |                               |                 |                 | **Retain**: When a PVC is deleted, both the PV and underlying storage are retained. You need to manually delete these resources. After the PVC is deleted, the PV is in the **Released** state and cannot be directly bound to a PVC again. |
         +-------------------------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | storage                       | Yes             | String          | Definition: storage capacity, in Gi.                                                                                                                                                                                                        |
         |                               |                 |                 |                                                                                                                                                                                                                                             |
         |                               |                 |                 | Constraints: Set it to the size of the SFS Turbo file system.                                                                                                                                                                               |
         +-------------------------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | storageClassName              | Yes             | String          | Definition: storage class name of the SFS Turbo volume.                                                                                                                                                                                     |
         |                               |                 |                 |                                                                                                                                                                                                                                             |
         |                               |                 |                 | Constraints: The storage class name of SFS Turbo volumes is **csi-sfsturbo**.                                                                                                                                                               |
         +-------------------------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

      **volumeHandle** is the ID of the SFS Turbo file system created in :ref:`1 <cci_01_0069__li13207364504>`, and **everest.io/share-export-location** is the shared path of the SFS Turbo file system.

      The following figure shows the response to the request for creating a PV.

      |image2|

#. .. _cci_01_0069__li118811191230:

   Create a PVC.

   a. Obtain the IAM token. For details, see :ref:`2.a <cci_01_0069__li47951343131114>`.

   b. Call the API for creating a PVC and bind the created PV.

      .. code-block::

         curl -H "X-Auth-Token:$token" -H 'Content-Type: application/json' X POST -d @pvc.json  -k -v https://cci.eu-de.otc.t-systems.com/apis/cci/v2/namespaces/${namespace}/persistentvolumeclaims

      **pvc.json** indicates the information about the PVC to be created. The following is an example:

      .. code-block::

         {
                 "apiVersion": "cci/v2",
                 "kind": "PersistentVolumeClaim",
                 "metadata": {
                     "name": "pvc-sfs",
                     "annotations": {
                     }
                 },
                 "spec": {
                     "accessModes": [
                         "ReadWriteMany"
                     ],
                     "resources": {
                         "requests": {
                             "storage": "500Gi"
                         }
                     },
                     "storageClassName": "csi-sfsturbo",
                     "volumeName": "pv-sfs-test"
                 }
             }

      .. table:: **Table 2** Key parameters

         +------------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | Parameter        | Mandatory       | Type            | Description                                                                                                                                                                                       |
         +==================+=================+=================+===================================================================================================================================================================================================+
         | storage          | Yes             | String          | Definition: PVC capacity, in Gi.                                                                                                                                                                  |
         |                  |                 |                 |                                                                                                                                                                                                   |
         |                  |                 |                 | Constraints:                                                                                                                                                                                      |
         |                  |                 |                 |                                                                                                                                                                                                   |
         |                  |                 |                 | -  Set it to the size of the SFS Turbo file system.                                                                                                                                               |
         |                  |                 |                 | -  The value is the same as the capacity set for the PV in :ref:`Table 1 <cci_01_0069__table1897325023619>`.                                                                                      |
         +------------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | storageClassName | Yes             | String          | Definition: storage class name.                                                                                                                                                                   |
         |                  |                 |                 |                                                                                                                                                                                                   |
         |                  |                 |                 | Constraints: The value must be the same as the storage class name of the PV in :ref:`Table 1 <cci_01_0069__table1897325023619>`. The storage class name of SFS Turbo volumes is **csi-sfsturbo**. |
         +------------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | volumeName       | Yes             | String          | Definition: PV name.                                                                                                                                                                              |
         |                  |                 |                 |                                                                                                                                                                                                   |
         |                  |                 |                 | Constraints: The value must be the same as the PV name in :ref:`Table 1 <cci_01_0069__table1897325023619>`.                                                                                       |
         +------------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

      **volumeName** indicates the name of the PV created in :ref:`3 <cci_01_0069__li118811191230>`.

      The following figure shows the response to the request for creating a PVC. The PVC already has the PV bound.

      |image3|

Using SFS Turbo Volumes
-----------------------

For details, see :ref:`Deployments <cci_01_0011>`. Add the volume configuration to the workload YAML file.

.. code-block::

   kind: Deployment
   apiVersion: cci/v2
   metadata:
     name: nginx
     namespace: test-ns
   spec:
     replicas: 1
     selector:
       matchLabels:
         app: nginx
     template:
       metadata:
         labels:
           app: nginx
       spec:
         volumes:
           - name: my-storage
             persistentVolumeClaim:
               claimName: PVC name
         containers:
           - name: nginx
             image: nginx:latest
             resources:
               limits:
                 cpu: 500m
                 memory: 1Gi
               requests:
                 cpu: 500m
                 memory: 1Gi
             volumeMounts:
               - name: my-storage
                 mountPath: mount path of a container
             terminationMessagePath: /dev/termination-log
             terminationMessagePolicy: File
         restartPolicy: Always
         terminationGracePeriodSeconds: 30
         dnsPolicy: Default
         securityContext: {}
     strategy:
       type: RollingUpdate
       rollingUpdate:
         maxUnavailable: 25%
         maxSurge: 25%

.. note::

   -  When an SFS Turbo file system is being created, an independent VM will also be created, and this will take a long time. Therefore, you are advised to select an existing SFS Turbo volume.
   -  **subPath** is a sub-directory in the root path of the SFS Turbo file system. If there is no sub-directory, a sub-directory is automatically created in the SFS Turbo file system. Note that **subPath** must be a relative path.
   -  SFS Turbo volumes require workloads to be created via YAML.

.. |image1| image:: /_static/images/en-us_image_0000002222901506.png
.. |image2| image:: /_static/images/en-us_image_0000002223000630.png
.. |image3| image:: /_static/images/en-us_image_0000002223017932.png
