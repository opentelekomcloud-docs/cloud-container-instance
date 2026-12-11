:original_name: cci_01_0085.html

.. _cci_01_0085:

Viewing a Trace
===============

Scenarios
---------

Once enabled, CTS starts recording operations on CCI resources. CTS stores records of the latest seven days.

Procedure
---------

#. Log in to the CTS console.
#. By default, **Trace List** is selected in the navigation pane. In the time range drop-down list on the **Trace List** page, select a desired query time range: **Last 1 hour**, **Last 1 day**, or **Last 1 week**. You can also select **Custom** to specify a custom time range within the last seven days.
#. On the **Trace List** page, use filters to query traces. You can combine one or more filters and then press **Enter**. Set basic information as follows:

   -  **Cloud Service**: indicates the name and abbreviation of a cloud service. Select **CCI**.
   -  **Trace Name**: indicates the name of a trace. For example, createPod indicates creating a CCI pod.
   -  **Resource Name**: indicates the name of the cloud resource involved in a trace. Set it to the CCI pod name.

      .. note::

         To obtain the CCI pod name, log in to the CCI console, choose **Workloads** in the navigation pane, click the **Pods** tab, and then view the pod name.

   -  **Operator**: Select one or more operators from the drop-down list.
   -  **Trace Status**: Select **normal**, **warning**, or **incident**.

      -  **normal**: The operation succeeded.
      -  **warning**: The operation failed.
      -  **incident**: The operation caused a fault that is more serious than a normal failure, for example, causing other faults.

#. Click the trace name to view its details.

Querying CCI Pod Creation or Deletion Using CTS
-----------------------------------------------

You can query CCI pod operation events by trace name (for example, createPod or deletePod) and resource name (CCI pod name).

#. Log in to the CTS console.

#. On the **Trace List** page, set filters to query operations.

   For example, if you want to know when a CCI pod was created or deleted, query all operations of this pod as follows:

   a. Set the time range.

   b. In the filter text box, select **Resource Name**, enter the CCI pod name, and press **Enter**.

      .. note::

         To obtain the CCI pod name, log in to the CCI console, choose **Workloads** in the navigation pane, click the **Pods** tab, and then view the pod name.

   c. In the filter text box, select **Trace Name**, and press **Enter**.

      **Trace Name** indicates the operation. For example, createPod indicates creating a CCI pod, and deletePod indicates deleting a CCI pod.
