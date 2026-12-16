:original_name: readCciFeatureGates.html

.. _readCciFeatureGates:

Querying Feature Gates
======================

Function
--------

This API is used to query detailed information about feature gates.

Calling Method
--------------

For details, see :ref:`Calling APIs <cci_02_0009>`.

URI
---

GET /v1/{project_id}/feature-gates

.. table:: **Table 1** Path Parameters

   ========== ========= ====== =========================
   Parameter  Mandatory Type   Description
   ========== ========= ====== =========================
   project_id Yes       String Specifies the project ID.
   ========== ========= ====== =========================

Request Parameters
------------------

.. table:: **Table 2** Request header parameters

   +--------------+-----------+--------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter    | Mandatory | Type   | Description                                                                                                                                                                           |
   +==============+===========+========+=======================================================================================================================================================================================+
   | X-Auth-Token | Yes       | String | Requests for calling an API can be authenticated using either a token or an AK/SK pair. If token authentication is used, this parameter is mandatory and must be set to a user token. |
   +--------------+-----------+--------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

Response Parameters
-------------------

**Status code: 200**

.. table:: **Table 3** Response body parameters

   +-----------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------+
   | Parameter | Type                                                                                                                                                                                                  | Description                                            |
   +===========+=======================================================================================================================================================================================================+========================================================+
   | [items]   | Array of :ref:`io.cci.huaweicloud.api.pkg.apis.versioned.featuregates.v1.FeatureGates <readccifeaturegates__response_io.cci.huaweicloud.api.pkg.apis.versioned.featuregates.v1.featuregates>` objects | FeatureGates contains information about feature gates. |
   +-----------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------------------------------------------------+

.. _readccifeaturegates__response_io.cci.huaweicloud.api.pkg.apis.versioned.featuregates.v1.featuregates:

.. table:: **Table 4** io.cci.huaweicloud.api.pkg.apis.versioned.featuregates.v1.FeatureGates

   +-------------+---------+------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter   | Type    | Description                                                                                                                              |
   +=============+=========+==========================================================================================================================================+
   | deprecated  | Boolean | Deprecated means the feature will be deprecated. Default doed not return this field. If the feature is about to deprecated, return true. |
   +-------------+---------+------------------------------------------------------------------------------------------------------------------------------------------+
   | description | String  | The description of feature.                                                                                                              |
   +-------------+---------+------------------------------------------------------------------------------------------------------------------------------------------+
   | feature     | String  | Feature name.                                                                                                                            |
   +-------------+---------+------------------------------------------------------------------------------------------------------------------------------------------+
   | type        | String  | Types of feature values, including "boolean", "int", "list", "string".                                                                   |
   +-------------+---------+------------------------------------------------------------------------------------------------------------------------------------------+
   | value       | String  | Feature value.                                                                                                                           |
   +-------------+---------+------------------------------------------------------------------------------------------------------------------------------------------+

Example Requests
----------------

None

Example Responses
-----------------

**Status code: 200**

.. code-block::

   [ {
     "description" : "List of resources to be sold.",
     "feature" : "sale_policy_list",
     "type" : "list",
     "value" : "[\"general-computing\"]"
   } ]

Status Codes
------------

=========== ====================
Status Code Description
=========== ====================
200         OK
400         BadRequest
401         Unauthorized
403         Forbidden
404         NotFound
405         MethodNotAllowed
406         NotAcceptable
409         Conflict
415         UnsupportedMediaType
422         Invalid
429         TooManyRequests
500         InternalError
503         ServiceUnavailable
504         ServerTimeout
=========== ====================
