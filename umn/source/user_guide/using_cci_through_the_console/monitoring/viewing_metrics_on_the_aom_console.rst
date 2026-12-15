:original_name: cci_01_0155.html

.. _cci_01_0155:

Viewing Metrics on the AOM Console
==================================

A Prometheus instance for cloud services can be used to monitor multiple metrics of CCI. For more metrics, go to the AOM console to query all metrics or use PromQL statements to query all CCI metrics.

Constraints
-----------

Only one Prometheus instance for cloud services can be created in an enterprise project.

.. _cci_01_0155__section16652133611528:

Step 1: Create a Prometheus Instance
------------------------------------

#. Log in to the AOM console.
#. In the navigation pane, choose **Prometheus Monitoring** > **Instances**. On the displayed page, click **Add Prometheus Instance**.
#. Set the instance name, enterprise project, and instance type.

   .. note::

      If the CCE Cloud Bursting Engine for CCI add-on is being used or required, the CCE cluster also needs this Prometheus instance, with the instance type set to **Prometheus for CCE**.

#. Click **OK**.

Step 2: Connect Metrics on the CCI Console
------------------------------------------

#. Go to the CCI console.
#. Select the target namespace, click **Edit** in the **Operation** column, and then enable **AOM (Optional)**.
#. Select the AOM prometheus instance. For details about how to create an instance, see :ref:`Step 1: Create a Prometheus Instance <cci_01_0155__section16652133611528>`.
#. Click **OK**.

Step 3: View Metrics on the AOM Console
---------------------------------------

You can view all metrics and aggregated metrics on the AOM console.

Viewing All Metrics
-------------------

#. Log in to the AOM console.

#. In the navigation pane, choose **Metric Browsing**.

#. On the **Metric Sources** tab, select the Prometheus instance created in :ref:`Step 1: Create a Prometheus Instance <cci_01_0155__section16652133611528>`.

#. On the **Interaction** tab, click the metric text box.

#. Select **CCI** on the right and select related common metrics.

#. View metrics.

Querying Aggregated Metrics Using PromQL Statements
---------------------------------------------------

#. Log in to the AOM console.
#. In the navigation pane, choose **Metric Browsing**.
#. On the **Metric Sources** tab, select the Prometheus instance created in :ref:`Step 1: Create a Prometheus Instance <cci_01_0155__section16652133611528>`.

4. On the **PromQL** tab, enter a PromQL statement in the search box and click |image1|. You can query metrics such as CPU usage, memory usage, disk usage, disk read/write rate, network transmission error rate, network packet loss rate, and network transmit/receive rate by referring to :ref:`Querying Aggregated Metrics Using PromQL Statements <cci_01_0157>`. The metrics can be queried by Deployment, pod, or container.

   The following is an example statement for querying the CPU usage of all pods:

   .. code-block::

      sum(rate(container_cpu_usage_seconds_total{cluster="cci", image!=""}[5m])) by (pod, namespace) / (sum(container_spec_cpu_quota{cluster="cci", image!=""}/100000) by (pod, namespace)) * 100

.. |image1| image:: /_static/images/en-us_image_0000002453332709.png
