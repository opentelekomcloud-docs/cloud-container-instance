:original_name: cci_01_0035.html

.. _cci_01_0035:

Secrets
=======

Secrets are objects that you can use to store sensitive data such as authentication information, certificates, and private keys. You can load a secret to a container as an environment variable when the container is started or mount a secret to a container as a file.

.. note::

   It is recommended that you encrypt the uploaded secrets.

Creating a Secret
-----------------

You can create a secret in the following ways:

Creating a Secret Using the Console
-----------------------------------

#. Log in to the CCI console.
#. In the navigation pane, choose **Configuration Center**.
#. Click the **Secrets** tab.
#. Click **Create Secret**.
#. Configure parameters.

   .. table:: **Table 1** Parameters for creating a secret

      +-----------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Parameter                         | Description                                                                                                                                                                                                                                  |
      +===================================+==============================================================================================================================================================================================================================================+
      | Name                              | Name of the secret you create, which must be unique.                                                                                                                                                                                         |
      +-----------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Namespace                         | Namespace to which the secret belongs.                                                                                                                                                                                                       |
      +-----------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Description (Optional)            | Description of the secret.                                                                                                                                                                                                                   |
      +-----------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Secret Type                       | Type of the secret.                                                                                                                                                                                                                          |
      |                                   |                                                                                                                                                                                                                                              |
      |                                   | -  **Opaque**: a general-purpose secret.                                                                                                                                                                                                     |
      |                                   | -  **kubernetes.io/dockerconfigjson**: a secret that stores the authentication information required for pulling images from a private repository.                                                                                            |
      |                                   | -  **kubernetes.io/tls**: a Kubernetes TLS secret, which is used to store the certificate required by Layer 7 LoadBalancer Services.                                                                                                         |
      |                                   | -  **cci/secure-opaque**: a secret for parallel file system access keys. The system encrypts keys automatically. Keys cannot be decrypted after creation.                                                                                    |
      +-----------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Data                              | Workload secret data can be used in containers.                                                                                                                                                                                              |
      |                                   |                                                                                                                                                                                                                                              |
      |                                   | -  If **Secret Type** is set to **Opaque** or **secure-opaque**, click **Add**. In the side panel for configuring key-value pairs, you can select **Auto Base64 Encoding**.                                                                  |
      |                                   |                                                                                                                                                                                                                                              |
      |                                   |    **Key**: Enter 1 to 63 characters. Only digits, letters, periods (.), hyphens (-), and underscores (_) are allowed. A key cannot start with two periods (..).                                                                             |
      |                                   |                                                                                                                                                                                                                                              |
      |                                   | -  If **Secret Type** is set to **kubernetes.io/dockerconfigjson**, click **Add**, and enter the username and password for logging in to the private image repository.                                                                       |
      |                                   |                                                                                                                                                                                                                                              |
      |                                   | -  If **Secret Type** is set to **kubernetes.io/tls**, upload the certificate file and private key file.                                                                                                                                     |
      |                                   |                                                                                                                                                                                                                                              |
      |                                   |    .. note::                                                                                                                                                                                                                                 |
      |                                   |                                                                                                                                                                                                                                              |
      |                                   |       -  A certificate is a self-signed or CA-signed credential used for identity authentication.                                                                                                                                            |
      |                                   |       -  A certificate request is a request to sign a private key.                                                                                                                                                                           |
      +-----------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Labels (Optional)                 | Labels of the secret. Click **Add** and enter key-value pairs. The key and value must contain 1 to 63 characters that start and end with a letter or digit. Only letters, digits, hyphens (-), underscores (_), and periods (.) are allowed. |
      +-----------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

.. _cci_01_0035__section18512531861:

Creating a Secret Using YAML
----------------------------

#. Log in to the CCI console.

#. In the navigation pane, choose **Configuration Center**.

#. Select a namespace and click the **Secrets** tab.

#. Click **Create from YAML** in the upper left corner and edit the YAML file. For details about the YAML file, see :ref:`YAML format <cci_01_0035__li6120118172019>`.

   .. note::

      CCI supports both JSON and YAML, and the file size cannot exceed 1 MiB.

#. Click **OK**.

   You can view the newly created secret in the secret list.

Using a Secret
--------------

After a secret is created, you can mount it to a container for storage during pod creation. For example, mount a secret named **aksk-secret** to a container and set the storage volume name to **volume2**.

Secret File Format
------------------

-  .. _cci_01_0035__li6120118172019:

   Resource description in the **secret.yaml** file

   For example, you can use a secret to obtain the following key-value pairs and encrypt them for an application:

   key1: value1

   key2: value2

   The **secret.yaml** file is defined as below. Base64 encoding is required for the value of each key. For details about the Base64 encoding method, see :ref:`Base64 Encoding <cci_01_0035__section175000605919>`.

   .. code-block::

      apiVersion: cci/v2
      kind: Secret
      metadata:
        name: mysecret           # Secret name
      data:
        key1: dmFsdWUx    # Base64 encoding required
        key2: dmFsdWUy    # Base64 encoding required
      type: Opaque         # The type must be Opaque.

-  Resource description in the **secret.json** file

   The following is the file content:

   .. code-block::

      {
          "apiVersion": "cci/v2",
          "kind": "Secret",
          "metadata": {
              "name": "mysecret"
          },
          "data": {
              "key1": "dmFsdWUx",
              "key2": "dmFsdWUy"
          },
          "type": "Opaque"
      }

.. _cci_01_0035__section175000605919:

Base64 Encoding
---------------

To perform Base64 encoding on a character string, run the **echo -n** *{content-to-be-encoded}* **\| base64** command.

.. code-block::

   root@ubuntu:~# echo -n "3306" | base64
   MzMwNg==
