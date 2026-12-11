:original_name: cci_01_0077.html

.. _cci_01_0077:

CCI Custom Policies
===================

You can create custom policies to supplement the system-defined policies of CCI.

To create a custom policy, choose either visual editor or JSON.

-  Visual editor: Select cloud services, actions, resources, and request conditions. This does not require knowledge of policy syntax.
-  JSON: Create a policy in the JSON format from scratch or based on an existing policy.

For details, see Creating a Custom Policy. The following section provides examples of common CCI custom policies.

Example Custom Policies
-----------------------

-  Example 1: Updating a namespace

   .. code-block::

      {
          "Version": "1.1",
          "Statement": [
              {
                  "Effect": "Allow",
                  "Action": [
                      "cci:namespace:update"
                  ]
              }
          ]
      }

-  Example 2: Denying namespace deletion

   A policy with only "Deny" permissions must be used in conjunction with other policies for it to take effect. If you assign both "Allow" and "Deny" to a user, the "Deny" permissions take precedence over the "Allow" permissions.

   .. note::

      When you create a "Deny" policy, the fine-grained authentication applies only to the user's direct operations. For example, if you create a "Deny" policy for **cci:pod:create**, the user cannot create pods. However, if the user has the **cci:deployment:create** permissions, the user can create pods for the Deployment.

   The following method can be used if you need to assign permissions of the **CCIFullAccess** policy to a user but you want to prevent the user from deleting namespaces (**cci:namespace:delete**). Create a custom policy for denying namespace deletion, and attach both policies to the group that the user belongs to. Then, the user can perform all operations on CCI except deleting namespaces. The following is an example of a "Deny" policy:

   .. code-block::

      {
          "Version": "1.1",
          "Statement": [
              {
                  "Action": [
                      "cci:namespace:delete"
                  ],
                  "Effect": "Deny"
              }
          ]
      }

-  Example 3: Defining permissions for multiple actions in a policy

   A custom policy can contain multiple actions of one service or the actions of multiple services that are of the global or project-level type. The following is an example policy containing actions of multiple services:

   .. code-block::

      {
          "Version": "1.1",
          "Statement": [
              {
                  "Action": [
                      "ecs:cloudServers:resize",
                      "ecs:cloudServers:delete",
                      "ims:images:list",
                      "ims:serverImages:create"
                  ],
                  "Effect": "Allow"
              }
          ]
      }
