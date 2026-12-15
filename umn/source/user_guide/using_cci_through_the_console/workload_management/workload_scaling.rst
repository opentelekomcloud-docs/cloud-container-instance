:original_name: cci_01_0015.html

.. _cci_01_0015:

Workload Scaling
================

Workload scaling allows you to flexibly adjust the number of pods based on changes in service requests. You can choose manual scaling for immediate effect, or configure auto scaling based on alarm policies such as resource usage. This enables the system to automatically scale in or out, helping you handle traffic spikes and optimize resource costs.

-  Auto scaling: triggered by metrics. After the configuration is complete, pods can be automatically added or deleted as the resources change over time.
-  Manual scaling: After the configuration is complete, pods can be added or deleted immediately.

Constraints
-----------

-  Auto scaling is only supported for Deployments.

Auto Scaling
------------

For details about how to configure auto scaling, see :ref:`HPA <cci_01_0118>`.

Manual Scaling
--------------

#. Log in to the CCI console.
#. In the navigation pane, choose **Workloads**. On the **Deployments** tab, locate the target Deployment and click **Edit YAML** in the **Operation** column.
#. Change the value of **spec.replicas**, for example, to **3**, and click **OK**.
#. On the **Pods** tab, view the new pods that are being created. When the statuses of all added pods change to **Running**, the scaling is complete.
