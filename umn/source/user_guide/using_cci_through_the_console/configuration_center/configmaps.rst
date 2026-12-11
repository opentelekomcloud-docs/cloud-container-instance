:original_name: cci_01_0034.html

.. _cci_01_0034:

ConfigMaps
==========

ConfigMaps are objects that you can use to store the configurations required by applications. After you create a ConfigMap, you can use it as a file in a containerized application.

Creating a ConfigMap
--------------------

You can create a ConfigMap in the following ways:

Creating a ConfigMap Using the Console
--------------------------------------

#. Log in to the CCI console.
#. In the navigation pane, choose **Configuration Center**.
#. Click the **ConfigMaps** tab.
#. Click **Create ConfigMap** and configure parameters.

   .. table:: **Table 1** Parameters for creating a ConfigMap

      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Parameter                         | Description                                                                                                                                                                                                                                     |
      +===================================+=================================================================================================================================================================================================================================================+
      | Name                              | Name of the ConfigMap you create, which must be unique in a namespace.                                                                                                                                                                          |
      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Namespace                         | Namespace to which the ConfigMap belongs.                                                                                                                                                                                                       |
      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Description (Optional)            | Description of the ConfigMap.                                                                                                                                                                                                                   |
      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | ConfigMap Data                    | Data of the ConfigMap. Click **Add** and enter key-value pairs.                                                                                                                                                                                 |
      |                                   |                                                                                                                                                                                                                                                 |
      |                                   | -  **Key**: Enter 1 to 63 characters. Only digits, letters, periods (.), hyphens (-), and underscores (_) are allowed. A key cannot start with two periods (..).                                                                                |
      |                                   | -  **Value**: The value can be in string, JSON, or YAML format.                                                                                                                                                                                 |
      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Labels (Optional)                 | Labels of the ConfigMap. Click **Add** and enter key-value pairs. The key and value must contain 1 to 63 characters that start and end with a letter or digit. Only letters, digits, hyphens (-), underscores (_), and periods (.) are allowed. |
      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

#. Click **OK**.

.. _cci_01_0034__section18512531861:

Creating a ConfigMap Using YAML
-------------------------------

#. Log in to the CCI console.
#. In the navigation pane, choose **Configuration Center**.
#. Select a namespace and click the **ConfigMaps** tab.
#. Click **Create from YAML** in the upper left corner and edit the YAML file. For details about the YAML file, see :ref:`YAML format <cci_01_0034__li9270139193311>`.

   .. note::

      CCI supports both JSON and YAML, and the file size cannot exceed 1 MiB.

#. Click **OK**.

Using a ConfigMap
-----------------

After a ConfigMap is created, you can mount it to a container for storage during pod creation. For example, mount a ConfigMap named **system-preset-aeskey** to a container and set the storage volume name to **volume1**.

ConfigMap File Format
---------------------

A ConfigMap resource file must be in either JSON or YAML format, and the file size cannot exceed 1 MiB.

-  .. _cci_01_0034__li9270139193311:

   YAML format

   Example **configmap.yaml** file

   .. code-block::

      apiVersion: cci/v2
      kind: ConfigMap
      metadata:
        name: configmap-example
      data:
        key1: value1
        key2: value2

-  JSON format

   Example **configmap.json** file

   .. code-block::

      {
          "apiVersion": "cci/v2",
          "kind": "ConfigMap",
          "metadata": {
              "name": "configmap-example"
          },
          "data": {
              "key1": "value1",
              "key2": "value2"
          }
      }

Other Operations
----------------

You can also perform the following operations as needed.

+---------------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| If You Want to...                     | Then...                                                                                                                                                                                      |
+=======================================+==============================================================================================================================================================================================+
| Update a ConfigMap                    | Click **Update** or **Edit YAML** in the **Operation** column.                                                                                                                               |
+---------------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| View ConfigMap details                | Click **View ConfigMap Data** in the **Operation** column.                                                                                                                                   |
+---------------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| Delete a ConfigMap                    | Click **Delete** in the **Operation** column. To delete ConfigMaps in batches, select the target ConfigMaps and click **Delete** in the upper left corner. Confirm the deletion as prompted. |
+---------------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| Export ConfigMap data to a local path | Click **Export** in the upper left corner. Select the ConfigMaps to export, or export all ConfigMaps as needed.                                                                              |
+---------------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
