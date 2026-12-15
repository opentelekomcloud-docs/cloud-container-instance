:original_name: cci_01_0156.html

.. _cci_01_0156:

Using the AOM Dashboard to Display CCI Metrics
==============================================

AOM can display multiple metrics on the same screen in a visualized manner. You can add key resource metrics to the dashboard and monitor them in real time.

Constraints
-----------

Only one Prometheus instance for cloud services can be created in an enterprise project.

.. _cci_01_0156__section16652133611528:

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
#. Select the AOM prometheus instance. For details about how to create an instance, see :ref:`Step 1: Create a Prometheus Instance <cci_01_0156__section16652133611528>`.
#. Click **OK**.

Step 3: Create a Dashboard
--------------------------

#. Log in to the AOM console.
#. In the navigation pane, choose **Dashboard** > **Dashboard**. Click **Create Dashboard**, configure parameters, and click **OK**.

3. Click the name of the created dashboard to go to its details page.

4. Click **Add Chart**, enter the title, select **PromQL**, :ref:`add a PromQL statement <cci_01_0157>`, and click **Save**. For details about CCI dashboard metrics, see :ref:`Table 1 <cci_01_0156__table1457152410712>`.

   The following is an example statement for querying the CPU usage of all pods:

   .. code-block::

      sum(rate(container_cpu_usage_seconds_total{cluster="cci", image!=""}[5m])) by (pod, namespace) / (sum(container_spec_cpu_quota{cluster="cci", image!=""}/100000) by (pod, namespace)) * 100

   .. _cci_01_0156__table1457152410712:

   .. table:: **Table 1** Dashboard metrics

      ========== =============== ============ ========================
      Dimension  Category        Metric Name  Definition
      ========== =============== ============ ========================
      Deployment CPU metrics     CPU Usage    CPU usage
      \                          Used CPU     Used vCPUs
      \          Memory metrics  Memory Usage Memory usage
      \                          Used Memory  Used memory
      \          Network metrics Network Rate Network rate
      \                          Packet Loss  Network packet loss rate
      Pod        CPU metrics     CPU Usage    CPU usage
      \                          Used CPU     Used vCPUs
      \          Memory metrics  Memory Usage Memory usage
      \                          Used Memory  Used memory
      \          Network metrics Network Rate Network rate
      Container  CPU             CPU Usage    CPU usage
      \          Memory metrics  Memory Usage Memory usage
      ========== =============== ============ ========================

5. View the metrics on the AOM 2.0 dashboard.
