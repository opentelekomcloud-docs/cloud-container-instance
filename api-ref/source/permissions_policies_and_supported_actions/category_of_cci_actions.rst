:original_name: cci_02_0083.html

.. _cci_02_0083:

Category of CCI Actions
=======================

.. _cci_02_0083__table6129054123319:

.. table:: **Table 1** Namespace management actions

   +----------------------+---------------------------------------+----------------------+-------------+--------------------+
   | Permission           | API                                   | Action               | IAM Project | Enterprise Project |
   +======================+=======================================+======================+=============+====================+
   | Creating a namespace | POST /apis/cci/v2/namespaces          | CCI:namespace:create | Y           | Y                  |
   +----------------------+---------------------------------------+----------------------+-------------+--------------------+
   | Querying a namespace | GET /apis/cci/v2/namespaces/{name}    | CCI:namespace:get    | Y           | Y                  |
   +----------------------+---------------------------------------+----------------------+-------------+--------------------+
   | Listing namespaces   | GET /apis/cci/v2/namespaces           | CCI:namespace:list   | Y           | Y                  |
   +----------------------+---------------------------------------+----------------------+-------------+--------------------+
   | Deleting a namespace | DELETE /apis/cci/v2/namespaces/{name} | CCI:namespace:delete | Y           | Y                  |
   +----------------------+---------------------------------------+----------------------+-------------+--------------------+

.. _cci_02_0083__table1030954163518:

.. table:: **Table 2** Network management actions

   +---------------------------------+---------------------------------------------------------+-------------------------------+-------------+--------------------+
   | Permission                      | API                                                     | Action                        | IAM Project | Enterprise Project |
   +=================================+=========================================================+===============================+=============+====================+
   | Listing networks in a namespace | GET /apis/yangtse/v2/namespaces/{namespace}/networks    | CCI:network:List              | Y           | Y                  |
   +---------------------------------+---------------------------------------------------------+-------------------------------+-------------+--------------------+
   | Creating a network              | POST /apis/yangtse/v2/namespaces/{namespace}/networks   | -  CCI:network:Create         | Y           | Y                  |
   |                                 |                                                         | -  vpc:vpcs:create            |             |                    |
   |                                 |                                                         | -  vpc:ports:create           |             |                    |
   |                                 |                                                         | -  vpc:vpcs:get               |             |                    |
   |                                 |                                                         | -  vpc:subnets:get            |             |                    |
   |                                 |                                                         | -  vpc:publicIps:get          |             |                    |
   |                                 |                                                         | -  vpc:bandwidths:get         |             |                    |
   |                                 |                                                         | -  vpc:ports:get              |             |                    |
   |                                 |                                                         | -  vpc:peerings:get           |             |                    |
   |                                 |                                                         | -  vpc:quotas:list            |             |                    |
   |                                 |                                                         | -  vpc:privateIps:get         |             |                    |
   |                                 |                                                         | -  vpc:securityGroups:get     |             |                    |
   |                                 |                                                         | -  vpc:securityGroupRules:get |             |                    |
   |                                 |                                                         | -  vpc:networks:get           |             |                    |
   |                                 |                                                         | -  vpc:routers:get            |             |                    |
   |                                 |                                                         | -  vpc:floatingIps:get        |             |                    |
   |                                 |                                                         | -  vpc:firewallRules:get      |             |                    |
   +---------------------------------+---------------------------------------------------------+-------------------------------+-------------+--------------------+
   | Replacing a network             | PUT                                                     | -  CCI:network:Update         | Y           | Y                  |
   |                                 |                                                         | -  vpc:vpcs:update            |             |                    |
   |                                 | /apis/yangtse/v2/namespaces/{namespace}/networks/{name} | -  vpc:ports:update           |             |                    |
   +---------------------------------+---------------------------------------------------------+-------------------------------+-------------+--------------------+

.. _cci_02_0083__table529334703410:

.. table:: **Table 3** Pod management actions

   +---------------------------------+-----------------------------------------------------------+---------------------------------------+-------------+--------------------+
   | Permission                      | API                                                       | Action                                | IAM Project | Enterprise Project |
   +=================================+===========================================================+=======================================+=============+====================+
   | Listing pods in a namespace     | GET /apis/cci/v2/namespaces/{namespace}/pods              | CCI:namespaceSubResource:List         | Y           | Y                  |
   +---------------------------------+-----------------------------------------------------------+---------------------------------------+-------------+--------------------+
   | Creating a pod                  | POST /apis/cci/v2/namespaces/{namespace}/pods             | CCI:namespaceSubResource:Create       | Y           | Y                  |
   +---------------------------------+-----------------------------------------------------------+---------------------------------------+-------------+--------------------+
   | Deleting a pod                  | DELETE /apis/cci/v2/namespaces/{namespace}/pods/{name}    | CCI:namespaceSubResource:Delete       | Y           | Y                  |
   +---------------------------------+-----------------------------------------------------------+---------------------------------------+-------------+--------------------+
   | Querying a pod                  | GET /apis/cci/v2/namespaces/{namespace}/pods/{name}       | CCI:namespaceSubResource:Get          | Y           | Y                  |
   +---------------------------------+-----------------------------------------------------------+---------------------------------------+-------------+--------------------+
   | Running commands in a container | GET /apis/cci/v2/namespaces/{namespace}/pods/{name}/exec  | -  CCI:namespaceSubResource:CreateGet | Y           | Y                  |
   |                                 |                                                           | -  CCI:namespaceSubResource:Create    |             |                    |
   |                                 | POST /apis/cci/v2/namespaces/{namespace}/pods/{name}/exec |                                       |             |                    |
   +---------------------------------+-----------------------------------------------------------+---------------------------------------+-------------+--------------------+

.. _cci_02_0083__table143443429359:

.. table:: **Table 4** Deployment

   +------------------------------------+---------------------------------------------------------------+---------------------------------+-------------+--------------------+
   | Permission                         | API                                                           | Action                          | IAM Project | Enterprise Project |
   +====================================+===============================================================+=================================+=============+====================+
   | Listing Deployments in a namespace | GET /apis/cci/v2/namespaces/{namespace}/deployments           | CCI:namespaceSubResource:List   | Y           | Y                  |
   +------------------------------------+---------------------------------------------------------------+---------------------------------+-------------+--------------------+
   | Creating a Deployment              | POST /apis/cci/v2/namespaces/{namespace}/deployments          | CCI:namespaceSubResource:Create | Y           | Y                  |
   +------------------------------------+---------------------------------------------------------------+---------------------------------+-------------+--------------------+
   | Deleting a Deployment              | DELETE /apis/cci/v2/namespaces/{namespace}/deployments/{name} | CCI:namespaceSubResource:Delete | Y           | Y                  |
   +------------------------------------+---------------------------------------------------------------+---------------------------------+-------------+--------------------+
   | Querying a Deployment              | GET /apis/cci/v2/namespaces/{namespace}/deployments/{name}    | CCI:namespaceSubResource:Get    | Y           | Y                  |
   +------------------------------------+---------------------------------------------------------------+---------------------------------+-------------+--------------------+
   | Updating a Deployment              | PATCH /apis/cci/v2/namespaces/{namespace}/deployments/{name}  | CCI:namespaceSubResource:Update | Y           | Y                  |
   +------------------------------------+---------------------------------------------------------------+---------------------------------+-------------+--------------------+
   | Replacing a Deployment             | PUT /apis/cci/v2/namespaces/{namespace}/deployments/{name}    | CCI:namespaceSubResource:Update | Y           | Y                  |
   +------------------------------------+---------------------------------------------------------------+---------------------------------+-------------+--------------------+

.. _cci_02_0083__table43561539526:

.. table:: **Table 5** ReplicaSet

   +------------------------------------+-----------------------------------------------------+-------------------------------+-------------+--------------------+
   | Permission                         | API                                                 | Action                        | IAM Project | Enterprise Project |
   +====================================+=====================================================+===============================+=============+====================+
   | Listing ReplicaSets in a namespace | GET /apis/cci/v2/namespaces/{namespace}/replicasets | CCI:namespaceSubResource:List | Y           | Y                  |
   +------------------------------------+-----------------------------------------------------+-------------------------------+-------------+--------------------+

.. _cci_02_0083__table18967205317382:

.. table:: **Table 6** Service

   +---------------------------------+------------------------------------------------------------+------------------------------------+-------------+--------------------+
   | Permission                      | API                                                        | Action                             | IAM Project | Enterprise Project |
   +=================================+============================================================+====================================+=============+====================+
   | Listing Services in a namespace | GET /apis/cci/v2/namespaces/{namespace}/services           | CCI:namespaceSubResource:List      | Y           | Y                  |
   +---------------------------------+------------------------------------------------------------+------------------------------------+-------------+--------------------+
   | Creating a Service              | POST /apis/cci/v2/namespaces/{namespace}/services          | -  CCI:namespaceSubResource:Create | Y           | Y                  |
   |                                 |                                                            | -  elb:loadbalancers:create        |             |                    |
   +---------------------------------+------------------------------------------------------------+------------------------------------+-------------+--------------------+
   | Deleting a Service              | DELETE /apis/cci/v2/namespaces/{namespace}/services/{name} | CCI:namespaceSubResource:Delete    | Y           | Y                  |
   +---------------------------------+------------------------------------------------------------+------------------------------------+-------------+--------------------+
   | Replacing a Service             | PUT /apis/cci/v2/namespaces/{namespace}/services/{name}    | CCI:namespaceSubResource:Update    | Y           | Y                  |
   +---------------------------------+------------------------------------------------------------+------------------------------------+-------------+--------------------+

.. _cci_02_0083__table6471103605814:

.. table:: **Table 7** ConfigMap management actions

   +-----------------------------------+--------------------------------------------------------------+---------------------------------+-------------+--------------------+
   | Permission                        | API                                                          | Action                          | IAM Project | Enterprise Project |
   +===================================+==============================================================+=================================+=============+====================+
   | Listing ConfigMaps in a namespace | GET /apis/cci/v2/namespaces/{namespace}/configmaps           | CCI:namespaceSubResource:List   | Y           | Y                  |
   +-----------------------------------+--------------------------------------------------------------+---------------------------------+-------------+--------------------+
   | Creating a ConfigMap              | POST /apis/cci/v2/namespaces/{namespace}/configmaps          | CCI:namespaceSubResource:Create | Y           | Y                  |
   +-----------------------------------+--------------------------------------------------------------+---------------------------------+-------------+--------------------+
   | Deleting a ConfigMap              | DELETE /apis/cci/v2/namespaces/{namespace}/configmaps/{name} | CCI:namespaceSubResource:Delete | Y           | Y                  |
   +-----------------------------------+--------------------------------------------------------------+---------------------------------+-------------+--------------------+
   | Replacing a ConfigMap             | PUT /apis/cci/v2/namespaces/{namespace}/configmaps/{name}    | CCI:namespaceSubResource:Update | Y           | Y                  |
   +-----------------------------------+--------------------------------------------------------------+---------------------------------+-------------+--------------------+

.. _cci_02_0083__table8474173616588:

.. table:: **Table 8** Secret management actions

   +--------------------------------+-----------------------------------------------------------+---------------------------------+-------------+--------------------+
   | Permission                     | API                                                       | Action                          | IAM Project | Enterprise Project |
   +================================+===========================================================+=================================+=============+====================+
   | Listing secrets in a namespace | GET /apis/cci/v2/namespaces/{namespace}/secrets           | CCI:namespaceSubResource:List   | Y           | Y                  |
   +--------------------------------+-----------------------------------------------------------+---------------------------------+-------------+--------------------+
   | Creating a secret              | POST /apis/cci/v2/namespaces/{namespace}/secrets          | CCI:namespaceSubResource:Create | Y           | Y                  |
   +--------------------------------+-----------------------------------------------------------+---------------------------------+-------------+--------------------+
   | Deleting a secret              | DELETE /apis/cci/v2/namespaces/{namespace}/secrets/{name} | CCI:namespaceSubResource:Delete | Y           | Y                  |
   +--------------------------------+-----------------------------------------------------------+---------------------------------+-------------+--------------------+
   | Querying a secret              | GET /apis/cci/v2/namespaces/{namespace}/secrets/{name}    | CCI:namespaceSubResource:Get    | Y           | Y                  |
   +--------------------------------+-----------------------------------------------------------+---------------------------------+-------------+--------------------+
   | Replacing a secret             | PUT /apis/cci/v2/namespaces/{namespace}/secrets/{name}    | CCI:namespaceSubResource:Update | Y           | Y                  |
   +--------------------------------+-----------------------------------------------------------+---------------------------------+-------------+--------------------+

.. _cci_02_0083__table168391959191513:

.. table:: **Table 9** HorizontalPodAutoscaler

   +-------------------------------------------------+----------------------------------------------------------------------------+---------------------------------+-------------+--------------------+
   | Permission                                      | API                                                                        | Action                          | IAM Project | Enterprise Project |
   +=================================================+============================================================================+=================================+=============+====================+
   | Listing HorizontalPodAutoscalers in a namespace | GET /apis/cci/v2/namespaces/{namespace}/horizontalpodautoscalers           | CCI:namespaceSubResource:List   | Y           | Y                  |
   +-------------------------------------------------+----------------------------------------------------------------------------+---------------------------------+-------------+--------------------+
   | Creating a HorizontalPodAutoscaler              | POST /apis/cci/v2/namespaces/{namespace}/horizontalpodautoscalers          | CCI:namespaceSubResource:Create | Y           | Y                  |
   +-------------------------------------------------+----------------------------------------------------------------------------+---------------------------------+-------------+--------------------+
   | Deleting a HorizontalPodAutoscaler              | DELETE /apis/cci/v2/namespaces/{namespace}/horizontalpodautoscalers/{name} | CCI:namespaceSubResource:Delete | Y           | Y                  |
   +-------------------------------------------------+----------------------------------------------------------------------------+---------------------------------+-------------+--------------------+
   | Querying a HorizontalPodAutoscaler              | GET /apis/cci/v2/namespaces/{namespace}/                                   | CCI:namespaceSubResource:Get    | Y           | Y                  |
   |                                                 |                                                                            |                                 |             |                    |
   |                                                 | horizontalpodautoscalers/{name}                                            |                                 |             |                    |
   +-------------------------------------------------+----------------------------------------------------------------------------+---------------------------------+-------------+--------------------+
   | Updating a HorizontalPodAutoscaler              | PATCH                                                                      | CCI:namespaceSubResource:Update | Y           | Y                  |
   |                                                 |                                                                            |                                 |             |                    |
   |                                                 | /apis/cci/v2/namespaces/{namespace}/horizontalpodautoscalers/{name}        |                                 |             |                    |
   +-------------------------------------------------+----------------------------------------------------------------------------+---------------------------------+-------------+--------------------+
   | Replacing a HorizontalPodAutoscaler             | PUT                                                                        | CCI:namespaceSubResource:Update | Y           | Y                  |
   |                                                 |                                                                            |                                 |             |                    |
   |                                                 | /apis/cci/v2/namespaces/{namespace}/horizontalpodautoscalers/{name}        |                                 |             |                    |
   +-------------------------------------------------+----------------------------------------------------------------------------+---------------------------------+-------------+--------------------+
