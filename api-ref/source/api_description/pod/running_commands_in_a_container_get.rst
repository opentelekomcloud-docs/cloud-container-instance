:original_name: connectNamespacedPodExec.html

.. _connectNamespacedPodExec:

Running Commands in a Container (GET)
=====================================

Function
--------

This API is used to run commands in a container of a pod in a namespace.

The exec API cannot be debugged using curl or Postman. You are advised to use ccictl to debug the API.

Calling Method
--------------

For details, see :ref:`Calling APIs <cci_02_0009>`.

URI
---

GET /apis/cci/v2/namespaces/{namespace}/pods/{name}/exec

.. table:: **Table 1** Path Parameters

   +-----------+-----------+--------+------------------------------------------------------------+
   | Parameter | Mandatory | Type   | Description                                                |
   +===========+===========+========+============================================================+
   | name      | Yes       | String | name of the PodExecOptions                                 |
   +-----------+-----------+--------+------------------------------------------------------------+
   | namespace | Yes       | String | object name and auth scope, such as for teams and projects |
   +-----------+-----------+--------+------------------------------------------------------------+

.. table:: **Table 2** Query Parameters

   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                           |
   +=================+=================+=================+=======================================================================+
   | command         | No              | String          | Command to be run in the container. The first element is the command, |
   |                 |                 |                 |                                                                       |
   |                 |                 |                 | and the subsequent elements are the arguments.                        |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------+
   | container       | No              | String          | Name of the container in which to execute the command. If the Pod     |
   |                 |                 |                 |                                                                       |
   |                 |                 |                 | has only one container, this can be omitted.                          |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------+
   | stderr          | No              | Boolean         | Whether to pass the standard error stream from the container to       |
   |                 |                 |                 |                                                                       |
   |                 |                 |                 | the client.                                                           |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------+
   | stdin           | No              | Boolean         | Whether to pass the standard input stream from the client to the      |
   |                 |                 |                 |                                                                       |
   |                 |                 |                 | container.                                                            |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------+
   | stdout          | No              | Boolean         | Whether to pass the standard output stream from the container to      |
   |                 |                 |                 |                                                                       |
   |                 |                 |                 | the client.                                                           |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------+
   | tty             | No              | Boolean         | Whether to allocate a pseudo-TTY.                                     |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------+

Request Parameters
------------------

.. table:: **Table 3** Request header parameters

   +--------------+-----------+--------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter    | Mandatory | Type   | Description                                                                                                                                                                           |
   +==============+===========+========+=======================================================================================================================================================================================+
   | X-Auth-Token | Yes       | String | Requests for calling an API can be authenticated using either a token or an AK/SK pair. If token authentication is used, this parameter is mandatory and must be set to a user token. |
   +--------------+-----------+--------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

Response Parameters
-------------------

None

Example Requests
----------------

None

Example Responses
-----------------

None

Status Codes
------------

=========== ====================
Status Code Description
=========== ====================
101         Switching Protocols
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
