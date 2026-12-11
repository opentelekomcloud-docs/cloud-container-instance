:original_name: cci_01_0059.html

.. _cci_01_0059:

Web Terminal
============

The web terminal allows you to log in to a running container through the console in interactive mode. This provides a convenient way to run commands, view the environment, and quickly troubleshoot container issues.

Constraints
-----------

-  By default, sh is used for login, so containers must support sh.
-  You can only log in to running containers using the terminal.
-  To exit the terminal, you need to enter **exit**, or the sh process will not be terminated.

Connecting to the Container Using the Terminal
----------------------------------------------

#. Log in to the CCI console. In the navigation pane, choose **Container Groups**.

#. Locate the target pod and click **View Terminal** in the **Operation** column.

   If **#** is displayed, the login is successful.
