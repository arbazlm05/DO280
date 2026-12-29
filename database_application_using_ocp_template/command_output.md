# Story-05: Create a Database application from OpenShift template

- Create a Database application from OpenShift template
- Access the created DB and see the database
------------------

# Commands -->

oc new-project arbaz-db-template
oc get template -n openshift | grep mysql
oc describe template mysql-ephemeral -n openshift
oc process --parameters mysql-ephemeral -n openshift
oc new-app --template=mysql-ephemeral -p MYSQL_USER=userdb1 -p MYSQL_PASSWORD=userdb123 -p MYSQL_DATABASE=employee_database
oc get pod
oc rsh mysql-1-gz4qz
  --> mysql -u userdb1 -p
  --> show databases;
  --> exit
------------------

# Outputs -->

[root@myocp database_application_using_ocp_template]# oc get template -n openshift | grep mysql
cakephp-mysql-example                         An example CakePHP application with a MySQL database. For more information ab...   21 (4 blank)      8
cakephp-mysql-persistent                      An example CakePHP application with a MySQL database. For more information ab...   22 (4 blank)      9
dancer-mysql-example                          An example Dancer application with a MySQL database. For more information abo...   18 (5 blank)      8
dancer-mysql-persistent                       An example Dancer application with a MySQL database. For more information abo...   19 (5 blank)      9
mysql-ephemeral                               MySQL database service, without persistent storage. For more information abou...   8 (3 generated)   3
mysql-ephemeral-shashi                        MySQL database service, without persistent storage. For more information abou...   8 (3 generated)   3
mysql-persistent                              MySQL database service, with persistent storage. For more information about u...   9 (3 generated)   4
[root@myocp database_application_using_ocp_template]#
[root@myocp database_application_using_ocp_template]# oc process --parameters mysql-ephemeral -n openshift
NAME                    DESCRIPTION                                                             GENERATOR           VALUE
MEMORY_LIMIT            Maximum amount of memory the container can use.                                             512Mi
NAMESPACE               The OpenShift Namespace where the ImageStream resides.                                      openshift
DATABASE_SERVICE_NAME   The name of the OpenShift Service exposed for the database.                                 mysql
MYSQL_USER              Username for MySQL user that will be used for accessing the database.   expression          user[A-Z0-9]{3}
MYSQL_PASSWORD          Password for the MySQL connection user.                                 expression          [a-zA-Z0-9]{16}
MYSQL_ROOT_PASSWORD     Password for the MySQL root user.                                       expression          [a-zA-Z0-9]{16}
MYSQL_DATABASE          Name of the MySQL database accessed.                                                        sampledb
MYSQL_VERSION           Version of MySQL image to be used (8.0-el7, 8.0-el8, or latest).                            8.0-el8
[root@myocp database_application_using_ocp_template]#
[root@myocp database_application_using_ocp_template]# oc new-app --template=mysql-ephemeral -p MYSQL_USER=userdb1 -p MYSQL_PASSWORD=userdb123 -p MYSQL_DATABASE=employee_database
[root@myocp database_application_using_ocp_template]#
[root@myocp database_application_using_ocp_template]# oc get pod
NAME             READY   STATUS      RESTARTS   AGE
mysql-1-deploy   0/1     Completed   0          92s
mysql-1-n48f8    1/1     Running     0          91s
[root@myocp database_application_using_ocp_template]#
[root@myocp database_application_using_ocp_template]#
[root@myocp database_application_using_ocp_template]# oc rsh mysql-1-n48f8
sh-4.4$
sh-4.4$ mysql -u userdb1 -p
Enter password:
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 54
Server version: 8.0.45 Source distribution

Copyright (c) 2000, 2026, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| employee_database  |
| information_schema |
| performance_schema |
+--------------------+
3 rows in set (0.00 sec)

mysql> exit
Bye
sh-4.4$ exit
exit
[root@myocp database_application_using_ocp_template]#
