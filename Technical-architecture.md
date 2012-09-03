[[wiki]]

h1. Technical Architecture


h2. Overview

h3. Server farm

The architecture is built around three layers:
# A load balancer
# Application server cluster - running apache and PHP where scaling is performed by automatically launching and terminating new instances
# Database server cluster - a Master/Slave cluster running MySQL

These servers make up a server farm.

h3. Environments

vTiger environments are created in the server farm. For each environment is a MySQL user and database created in the MySQL server. Each environment also has a separate vTiger installation on the application server cluster.

There is a set of vTiger environments used for development, test and production:
# Sandbox environment - used for "playing around". This environment is "reset" when needed
# Development environment - used for development and unit testing of new functionality
# Test environment - used for system and acceptance testing
# Production environment - each client has a separate environment

It is possible to create temporary environments (vTiger installation + MySQL database) by copying an existing environment. 


h2. Logins

h3. Logins for development and sandbox environments

Create an account of your own using the admin account.

http://gom-dev.gizurcloud.com
http://gom-dev.gizurcloud.com/portal
vtiger admin account: admin / st4vaDas3ecE

portal user: test@gziur.com / access mail at mail.gizur.com with  password c2zaSP5c)
Portal users are easily created with new contacts

ftp:
* server: int-gc1-dev-server2.developer1.gizurcloud.com
* user: ftp-dev
* password: DyjX7z3cqYiX


https://gom-sbx.gizurcloud.com/
https://gom-sbx.gizurcloud.com/portal
vtiger admin account: admin / st4vaDas3ecE


h3. Logins for test and qa environments

Create an account of your own using the admin account.

https://gom-test.gizurcloud.com
https://gom-test.gizurcloud.com/portal
vtiger admin account: admin / 3ruhawruReSp


https://gom-qa.gizurcloud.com
https://gom-qa.gizurcloud.com/portal
vtiger admin account: admin / 3ruhawruReSp



h2. Architecture details

[[Execution Architecture]]
[[Operations Architecture]]
[[Development Architecture]]


[[Performance tuning]]