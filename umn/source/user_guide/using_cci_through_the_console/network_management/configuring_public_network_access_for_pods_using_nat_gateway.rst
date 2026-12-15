:original_name: cci_01_0065.html

.. _cci_01_0065:

Configuring Public Network Access for Pods (Using NAT Gateway)
==============================================================

You can use NAT Gateway to enable containers in a VPC to access the public network. NAT Gateway provides source network address translation (SNAT), which translates private IP addresses to an EIP, providing secure and efficient access to the public network. :ref:`Figure 1 <cci_01_0065__fig34611314153619>` shows how SNAT works. SNAT makes it unnecessary to bind an EIP to each pod in a VPC. SNAT supports a large number of concurrent connections, so it is a good fit for applications involving a large number of requests and connections.

.. _cci_01_0065__fig34611314153619:

.. figure:: /_static/images/en-us_image_0000002457144781.png
   :alt: **Figure 1** SNAT

   **Figure 1** SNAT

To enable pods to access the public network, take the following steps:

#. Assign an EIP.

   a. Log in to the EIP console.
   b. On the **EIPs** page, click **Assign** **EIP**.
   c. Configure the parameters. For details, see `Assigning an EIP <https://docs.otc.t-systems.com/virtual-private-cloud/umn/getting_started/configuring_a_vpc_for_ecss_that_access_the_internet_using_eips/step_3_assign_an_eip_and_bind_it_to_an_ecs.html#assigning-an-eip>`__.

#. Create a NAT gateway. For details, see `Create a NAT Gateway <https://docs.otc.t-systems.com/nat-gateway/umn/getting_started/using_snat_to_access_the_internet/step_2_create_a_nat_gateway.html>`__.

   a. Log in to the NAT Gateway console.
   b. Click **Create Public NAT Gateway**.
   c. Configure the parameters.

      .. note::

         Select the VPC and subnet you have configured for the :ref:`namespace <cci_01_0002>` where the pods are located.

#. Configure an SNAT rule and bind the EIP to the subnet. For details, see `Adding an SNAT Rule <https://docs.otc.t-systems.com/nat-gateway/umn/getting_started/using_snat_to_access_the_internet/step_3_add_an_snat_rule.html>`__.

   a. Click the name of the created NAT gateway to add the SNAT rule.
   b. On the **SNAT Rules** tab, click **Add SNAT Rule**.
   c. Configure the parameters.

   .. note::

      Select the subnet you have configured for the :ref:`namespace <cci_01_0002>` where the pods are located.

   After the SNAT rule is configured, containers can access the public network.
