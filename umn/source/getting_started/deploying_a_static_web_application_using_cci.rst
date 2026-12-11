:original_name: cci_qs_0001.html

.. _cci_qs_0001:

Deploying a Static Web Application Using CCI
============================================

This section describes how you can use CCI to deploy a static web game application named **2048**.

The following table shows the procedure.

Procedure
---------

+------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------+
| Step                                                                                                       | Description                                                                                                                                      |
+============================================================================================================+==================================================================================================================================================+
| :ref:`Step 1: Build an Image and Push It to the SWR Image Repository <cci_qs_0001__section14954103024916>` | Build an image for the application and push the image to the image repository so that the image can be pulled when you create a workload on CCI. |
+------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------+
| :ref:`Step 2: Create a Namespace <cci_qs_0001__section15973192911526>`                                     | Create a namespace on CCI for project management.                                                                                                |
+------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------+
| :ref:`Step 3: Create VPC Endpoints <cci_qs_0001__section1370153917546>`                                    | Purchase VPC endpoints to access cloud services that use the network segment starting with 100 over the VPC.                                     |
+------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------+
| :ref:`Step 4: Create a Pod <cci_qs_0001__section132817555521>`                                             | Configure basic information and access information.                                                                                              |
+------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------+
| :ref:`Step 5: Access the Pod <cci_qs_0001__section1868484425315>`                                          | Use an EIP to access the workload.                                                                                                               |
+------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------+
| :ref:`Step 6: Clear Resources <cci_qs_0001__section198966194540>`                                          | Delete the resources promptly if you no longer need them.                                                                                        |
+------------------------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------+

.. _cci_qs_0001__section14954103024916:

Step 1: Build an Image and Push It to the SWR Image Repository
--------------------------------------------------------------

To deploy an application on CCI, you first need to build an image for the application and push the image to the image repository. Then the image can be pulled when you create a workload on CCI.

Installing the Container Engine
-------------------------------

Before pushing an image, install a container engine. The engine version must be **1.11.2** or later.

#. Create a Linux ECS with an EIP bound.

   In this example, select **1 vCPU \| 2 GiB** for the ECS flavor, **5 Mbit/s** for the bandwidth, and **Ubuntu 24.04** for the OS.

   .. note::

      You can also install the container engine on another machine without creating an ECS.

#. Go to the ECS list and click **Remote Login** to log in to the ECS.

#. Install the container engine.

   .. code-block::

      sudo apt-get update && sudo apt-get install -y docker.io
      sudo systemctl daemon-reload
      sudo systemctl restart docker
      sudo systemctl enable docker

#. After installation, run **docker -v** to verify. If the version information is displayed, the installation was successful.

   .. code-block::

      docker -v
      Docker version 29.1.3, build 29.1.3-0ubuntu324.04.2

Building an Image
-----------------

The following describes how to use a Dockerfile and the **nginx** image to build the **2048** image. Before building the image, you need to create a Dockerfile.

#. Pull the **nginx** image from the image repository as the base image.

   After running **docker pull**, multiple download status lines appear. The download may take several minutes depending on network conditions. If the last line displays **Downloaded newer image for nginx:1.23.0**, the image was pulled successfully.

   .. code-block::

      docker pull nginx:1.23.0

#. Download the **2048** static web application.

   .. code-block::

      git clone https://gitee.com/jorgensen/2048.git

#. Edit a Dockerfile.

   a. Run the following command:

      .. code-block::

         vi Dockerfile

   b. Edit the Dockerfile.

      .. code-block::

         FROM nginx:1.23.0
         COPY 2048 /usr/share/nginx/html
         EXPOSE 80

      -  **nginx:1.23.0** is the base image. Select a base image appropriate for your application type, for example, use a Java image for Java applications.
      -  **/usr/share/nginx/html** indicates the directory for storing the static web.
      -  **80** indicates the container port.

      .. note::

         For details about the Dockerfile content and format, see `Dockerfile reference <https://docs.docker.com/engine/reference/builder/>`__.

4. Build the **2048** image.

   a. Run the following command:

      .. code-block::

         docker build -t='2048' .

      The following information will be displayed after the image build is successful.


      .. figure:: /_static/images/en-us_image_0000002665910725.png
         :alt: **Figure 1** Successful image build

         **Figure 1** Successful image build

   b. Query the image.

      .. code-block::

         docker images

      If the following information is displayed, the image has been built.


      .. figure:: /_static/images/en-us_image_0000002218307445.png
         :alt: **Figure 2** Querying the image

         **Figure 2** Querying the image

Pushing the Image
-----------------

#. .. _cci_qs_0001__li1956810451203:

   Access SWR.

   a. Log in to the management console. In the service list, click **SoftWare Repository for Container**.

   b. In the navigation pane, choose **My Images**. Then click **Upload Through Client**. In the dialog box displayed, click **Temporary Login Command** and click |image1| to copy the temporary login command. Note the last part of the login command (for example, **swr.xx-xxxxx-4.xxxxxxxxxcloud.com**). This is your dedicated **image repository address**. Save it for later use.

      .. note::

         The temporary login command is valid for 24 hours. To obtain a long-term valid login command, see `Obtaining a Long-Term Valid Login Command <https://docs.otc.t-systems.com/software-repository-container/umn/image_management/obtaining_a_long-term_valid_login_command.html>`__.

   c. Run the login command on the server where the container engine is installed.

      The message "login succeeded" will be displayed after a successful login.

#. Push the image.

   a. On the server where the container engine is installed, tag the 2048 image.

      **docker tag** *[image-name:image-tag]* *[image-repository-address]*/*[organization-name]*/*[image-name:image-tag]*

      The following is an example:

      **docker tag 2048:latest {image-repository-address}/cloud-develop/2048**:**latest**

      In the command:

      -  *{image-repository-address}* indicates the SWR image repository address. For details about how to obtain the address, see :ref:`1 <cci_qs_0001__li1956810451203>`.
      -  **cloud-develop** indicates the organization name of the image. In the navigation pane of the SWR console, choose **Organizations**, then click **Create Organization** on the right. Select an existing organization or create one, and note its name.
      -  **2048:latest** indicates the image name and tag.

   b. Push the image to the image repository.

      **docker push** *[image-repository-address]*/*[organization-name]*/*[image-name:tag]*

      The following is an example:

      **docker push** **{image-repository-address}/cloud-develop/2048**:**latest**

      If the following information is displayed, the image is pushed to the image repository:

      .. code-block::

         6d6b9812c8ae: Pushed
         695da0025de6: Pushed
         fe4c16cbf7a4: Pushed
         v1: digest: sha256:eb7e3bbd8e3040efa71d9c2cacfa12a8e39c6b2ccd15eac12bdc49e0b66cee63 size: 948

      To view the pushed image, go to the SWR console and refresh the **My Images** page.

.. _cci_qs_0001__section15973192911526:

Step 2: Create a Namespace
--------------------------

-  Create the **webapp** namespace on the console.

#. Log in to the CCI console.

#. In the navigation pane, choose **Namespaces**.

#. On the **Namespaces** page, click **Create Namespace** in the upper right corner.

#. Configure basic information.

   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter                         | Description                                                                                                                                     |
   +===================================+=================================================================================================================================================+
   | Namespace Name                    | You can create different namespaces for environment isolation.                                                                                  |
   |                                   |                                                                                                                                                 |
   |                                   | -  The namespace name must be globally unique across all CCI users and cannot duplicate the namespace name of any other user.                   |
   |                                   | -  Enter 1 to 63 characters, starting and ending with a lowercase letter or digit. Only lowercase letters, digits, and hyphens (-) are allowed. |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+

#. (Optional) Specify monitoring settings.

   +----------------+----------------------------------------------------------------+
   | Parameter      | Description                                                    |
   +================+================================================================+
   | AOM (Optional) | If this option is enabled, you need to select an AOM instance. |
   +----------------+----------------------------------------------------------------+

#. Configure the network plane.

   .. table:: **Table 1** Network plane settings

      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Parameter                         | Description                                                                                                                                                                                                                                                                                                                                                       |
      +===================================+===================================================================================================================================================================================================================================================================================================================================================================+
      | VPC                               | Select the VPC where the workloads are running. If no VPC is available, create one first. The VPC cannot be changed after the namespace is created.                                                                                                                                                                                                               |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                   |
      |                                   | Recommended CIDR blocks: 10.0.0.0/8-22, 172.16.0.0/12-22, and 192.168.0.0/16-22                                                                                                                                                                                                                                                                                   |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                   |
      |                                   | .. important::                                                                                                                                                                                                                                                                                                                                                    |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                   |
      |                                   |    NOTICE:                                                                                                                                                                                                                                                                                                                                                        |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                   |
      |                                   |    -  You cannot set the VPC CIDR block and subnet CIDR block to 10.247.0.0/16 because this CIDR block is reserved for workloads. If you select this CIDR block, there may be IP address conflicts, which may result in workload creation failure or service unavailability. If you do not need to access pods through workloads, you can select this CIDR block. |
      |                                   |    -  After the namespace is created, you can choose **Namespaces** in the navigation pane and view the VPC and subnet in the **Subnet** column.                                                                                                                                                                                                                  |
      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | OBS VPCEP                         | When enabled, OBS VPC endpoints are created automatically.                                                                                                                                                                                                                                                                                                        |
      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Subnet                            | Select the subnet where the workloads are running. If no subnet is available, create one first. The subnet cannot be changed after the namespace is created.                                                                                                                                                                                                      |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                   |
      |                                   | -  A certain number of IP addresses (**10** by default) in the subnet will be warmed up for the namespace.                                                                                                                                                                                                                                                        |
      |                                   | -  You can set the number of IP addresses to be warmed up in :ref:`Advanced Settings <cci_qs_0001__cci_01_0001_li9748113803217>`.                                                                                                                                                                                                                                 |
      |                                   | -  If warming up IP addresses for the namespace is enabled, the VPC and subnet can only be deleted after the namespace is deleted.                                                                                                                                                                                                                                |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                   |
      |                                   | .. note::                                                                                                                                                                                                                                                                                                                                                         |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                   |
      |                                   |    Ensure that there are sufficient available IP addresses in the subnet. If IP addresses are insufficient, workload creation will fail.                                                                                                                                                                                                                          |
      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Security Group                    | Select a security group. If no security group is available, create one first. The security group cannot be changed after the namespace is created.                                                                                                                                                                                                                |
      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

#. .. _cci_qs_0001__cci_01_0001_li9748113803217:

   (Optional) Specify advanced settings.

   Each namespace provides an IP pool. You can specify the pool size to reduce the duration for assigning IP addresses and speed up the workload creation.

   For example, 200 pods are running routinely, and 200 IP addresses are required in the IP pool. During peak hours, the IP pool instantly scales out to provide 65,535 IP addresses. After a specified interval (for example, 23 hours), the IP addresses that exceed the pool size (65,535 - 200 = 65,335) will be recycled.

   .. table:: **Table 2** (Optional) Advanced namespace settings

      +-----------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Parameter                         | Description                                                                                                                                                                                                                                                                |
      +===================================+============================================================================================================================================================================================================================================================================+
      | IP Pool Warm-up for Namespace     | -  An IP pool is provided for each namespace, with the number of IP addresses you specify here. IP addresses will be assigned in advance to accelerate workload creation.                                                                                                  |
      |                                   | -  An IP pool can contain a maximum of 65,535 IP addresses.                                                                                                                                                                                                                |
      |                                   | -  When using general-computing pods, you are advised to configure an appropriate size for the IP pool based on service requirements to accelerate workload startup.                                                                                                       |
      |                                   | -  Configure the pre-assigned IP address count carefully. If it exceeds the available IPs in the subnet, other services will be affected.                                                                                                                                  |
      +-----------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | IP Address Recycling Interval (h) | Pre-assigned IP addresses that become idle can be recycled within the duration you specify here.                                                                                                                                                                           |
      |                                   |                                                                                                                                                                                                                                                                            |
      |                                   | .. note::                                                                                                                                                                                                                                                                  |
      |                                   |                                                                                                                                                                                                                                                                            |
      |                                   |    Recycling mechanism:                                                                                                                                                                                                                                                    |
      |                                   |                                                                                                                                                                                                                                                                            |
      |                                   |    -  Recycling time: The **yangtse.io/warm-pool-recycle-interval** field configured on the network determines when the IP addresses can be recycled. If **yangtse.io/warm-pool-recycle-interval** is set to **24**, the IP addresses can only be recycled 24 hours later. |
      |                                   |    -  Recycling rate: A maximum of 50 IP addresses can be recycled at a time. This prevents IP addresses from being repeatedly assigned or released due to fast or frequent recycling.                                                                                     |
      +-----------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

#. Click **OK**.

   You can view the created namespace and the VPC and subnet configured for it.

   By default, CCI creates an agency for users to access peripheral services in the namespace. This agency is encrypted and stored in **aksk-secret**. The encryption and decryption material is stored in **system-preset-aeskey**. These resources are managed by CCI and hidden from the console. You can view them via API, but manual configuration is not recommended.

.. _cci_qs_0001__section1370153917546:

Step 3: Create VPC Endpoints
----------------------------

VPC endpoints are required for accessing cloud services that use the network segment starting with 100.

-  To pull images from a repository of SWR Enterprise Edition, you need a VPC endpoint for accessing OBS.
-  To pull images from an SWR public image repository, you need a VPC endpoint for accessing SWR and a VPC endpoint for accessing OBS in the VPC where the workload is deployed.

#. Buy a VPC endpoint for accessing SWR.

   a. On the **VPC Endpoints** page, click **Create VPC Endpoint**.

      The **Create VPC Endpoint** page is displayed.

   b. Configure parameters as prompted. For details, see :ref:`Table 3 <cci_qs_0001__table5726658203319>`.

      .. _cci_qs_0001__table5726658203319:

      .. table:: **Table 3** SWR VPC endpoint parameters

         +-----------------------+-----------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | Parameter             | Example               | Description                                                                                                                                                                                       |
         +=======================+=======================+===================================================================================================================================================================================================+
         | Region                | None                  | Specifies the region where the VPC endpoint will be used to connect a VPC endpoint service. Select the region involved in :ref:`Step 2: Create a Namespace <cci_qs_0001__section15973192911526>`. |
         |                       |                       |                                                                                                                                                                                                   |
         |                       |                       | Resources in different regions cannot communicate with each other over a private network. Select the nearest region for lower network latency and faster access to resources.                     |
         +-----------------------+-----------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | Service Category      | Cloud services        | Select **Cloud services**.                                                                                                                                                                        |
         +-----------------------+-----------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | Service List          | None                  | This parameter is available only when you select **Cloud services** for **Service Category**.                                                                                                     |
         |                       |                       |                                                                                                                                                                                                   |
         |                       |                       | Search for **swr** and select the target SWR service name.                                                                                                                                        |
         +-----------------------+-----------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | Service Name          | None                  | This parameter is available only when you select **Find a service by name** for **Service Category**.                                                                                             |
         +-----------------------+-----------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | VPC                   | None                  | Select the VPC configured in :ref:`Step 2: Create a Namespace <cci_qs_0001__section15973192911526>`.                                                                                              |
         +-----------------------+-----------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | Tag                   | example_key1          | Specifies the tag that is used to classify and identify the VPC endpoint.                                                                                                                         |
         |                       |                       |                                                                                                                                                                                                   |
         |                       | example_value1        | The tag settings can be modified after the VPC endpoint is created                                                                                                                                |
         +-----------------------+-----------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

      .. table:: **Table 4** Tag requirements for VPC endpoints

         +-----------------------------------+--------------------------------------------------------------------------------------+
         | Parameter                         | Requirement                                                                          |
         +===================================+======================================================================================+
         | Tag key                           | -  Cannot be left blank.                                                             |
         |                                   | -  Must be unique for each resource.                                                 |
         |                                   | -  Can contain a maximum of 128 characters.                                          |
         |                                   | -  Can contain only digits, letters, hyphens (-), underscores (_), and at signs (@). |
         +-----------------------------------+--------------------------------------------------------------------------------------+
         | Tag value                         | -  Can be left blank.                                                                |
         |                                   | -  Can contain a maximum of 255 characters.                                          |
         |                                   | -  Can contain only digits, letters, hyphens (-), underscores (_), and at signs (@). |
         +-----------------------------------+--------------------------------------------------------------------------------------+

   c. Confirm the settings and click **Create Now**.

      -  If the configuration is correct, click **Submit**.
      -  If any parameter is incorrect, click **Previous** to modify it as needed and then click **Submit**.

#. Buy a VPC endpoint for accessing OBS.

   a. On the **VPC Endpoints** page, click **Create VPC Endpoint**.

      The **Create VPC Endpoint** page is displayed.

   b. Configure parameters as prompted. For details, see :ref:`Table 5 <cci_qs_0001__table3262013173412>`.

      .. _cci_qs_0001__table3262013173412:

      .. table:: **Table 5** OBS VPC endpoint parameters

         +-----------------------+------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | Parameter             | Example                | Description                                                                                                                                                                                       |
         +=======================+========================+===================================================================================================================================================================================================+
         | Region                | None                   | Specifies the region where the VPC endpoint will be used to connect a VPC endpoint service. Select the region involved in :ref:`Step 2: Create a Namespace <cci_qs_0001__section15973192911526>`. |
         |                       |                        |                                                                                                                                                                                                   |
         |                       |                        | Resources in different regions cannot communicate with each other over a private network. Select the nearest region for lower network latency and faster access to resources.                     |
         +-----------------------+------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | Service Category      | Find a service by name | Select **Find a service by name**. Submit a service ticket to obtain the OBS VPC endpoint service name. Enter the service name and click **Verify** to confirm it is correct.                     |
         +-----------------------+------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | VPC                   | None                   | Select the VPC configured in :ref:`Step 2: Create a Namespace <cci_qs_0001__section15973192911526>`.                                                                                              |
         +-----------------------+------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
         | Tag                   | example_key1           | Specifies the tag that is used to classify and identify the VPC endpoint.                                                                                                                         |
         |                       |                        |                                                                                                                                                                                                   |
         |                       | example_value1         | The tag settings can be modified after the VPC endpoint is created                                                                                                                                |
         +-----------------------+------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

      .. table:: **Table 6** Tag requirements for VPC endpoints

         +-----------------------------------+--------------------------------------------------------------------------------------+
         | Parameter                         | Requirement                                                                          |
         +===================================+======================================================================================+
         | Tag key                           | -  Cannot be left blank.                                                             |
         |                                   | -  Must be unique for each resource.                                                 |
         |                                   | -  Can contain a maximum of 128 characters.                                          |
         |                                   | -  Can contain only digits, letters, hyphens (-), underscores (_), and at signs (@). |
         +-----------------------------------+--------------------------------------------------------------------------------------+
         | Tag value                         | -  Can be left blank.                                                                |
         |                                   | -  Can contain a maximum of 255 characters.                                          |
         |                                   | -  Can contain only digits, letters, hyphens (-), underscores (_), and at signs (@). |
         +-----------------------------------+--------------------------------------------------------------------------------------+

   c. Confirm the settings and click **Create Now**.

      -  If the configuration is correct, click **Submit**.
      -  If any parameter is incorrect, click **Previous** to modify it as needed and then click **Submit**.

#. Click **Back to VPC Endpoint List** after the task is submitted.
#. View the endpoint details by clicking each endpoint ID.

.. _cci_qs_0001__section132817555521:

Step 4: Create a Pod
--------------------

-  Create a pod on the console.

   #. Log in to the CCI console.
   #. In the navigation pane, choose **Workloads**. On the **Pods** tab, click **Create from YAML**.

   3. Specify basic information. The following is an example YAML file:

      .. code-block::

         apiVersion: cci/v2
         kind: Pod
         metadata:
           labels:
             app: webapp-2048
           name: webapp-2048
           namespace: webapp
         spec:
           containers:
             - image: {image-repository-address}/cloud-develop/2048:latest # Uploaded image
               name: webapp-2048
               ports:
                 - containerPort: 80
                   protocol: TCP
               resources:
                 limits:
                   cpu: 500m
                   memory: 1Gi
                 requests:
                   cpu: 500m
                   memory: 1Gi
           dnsPolicy: Default
           imagePullSecrets:
             - name: imagepull-secret

.. _cci_qs_0001__section1868484425315:

Step 5: Access the Pod
----------------------

-  Create a Service for accessing the pod on the console.

   #. In the navigation pane, choose **Services**. On the displayed page, click **Create from YAML** on the right.

   #. Create a LoadBalancer Service. An EIP is required for the load balancer. The following is an example YAML file:

      .. code-block::

         kind: Service
         apiVersion: cci/v2
         metadata:
           name: service-2048
           namespace: webapp  # Replace it with your actual namespace.
           annotations:
             kubernetes.io/elb.class: elb
             kubernetes.io/elb.id: <elb_id> # Only dedicated load balancers require an EIP.
         spec:
           ports:
             - name: service-port
               protocol: TCP
               port: 80
               targetPort: 80
           selector:
             app: webapp-2048
           type: LoadBalancer

After the pod and Service are created, enter **http://<load-balancer-EIP>/** in your browser to access the application. If the 2048 game appears, the application is running successfully.

.. _cci_qs_0001__section198966194540:

Step 6: Clear Resources
-----------------------

-  On the CCI console, perform the following operations to clear resources:

   #. Log in to the CCI console.
   #. In the navigation pane, choose **Workloads**. Then click the **Pods** tab.
   #. Locate the pod to be deleted and click **Delete** in the **Operation** column.

      .. note::

         To delete the load balancer used by a Service, delete the Service on the CCI console, and then delete the load balancer on the ELB console.

.. |image1| image:: /_static/images/en-us_image_0000002218193005.png
