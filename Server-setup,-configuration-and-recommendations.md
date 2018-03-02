### Introduction

This document will cover our recommendations on how to set up and configure a Linux server to host the attorney form builder (AFB) application.

## Server requirements
For hosting the application for the developers, a CentOS 7 virtual machine (VM) has been setup, hosted by Digital Ocean (DO). We have been using their $5/mo plan, which provides 1 GiB of RAM, one virtual CPU core and 25 GiB of SSD-based storage. These specifications should be fine for a small number of users, say around 10-20 concurrent users making and filling out forms at once, but after that the RAM may need to be increased and later on potentially the CPU count--with Digital Ocean it is very easy to scale up a VM, and if more mass storage is needed DO has several very inexpensive storage options. CentOS 7 is used for the operating system, as it is a stable, enterprise-type server environment well suited for such hosting tasks. Digital ocean has some [excellent documentation](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-centos-7) available on best practices on how to set up, configure and do some initial security hardening on a new CentOS server. 

## Software requirements
AFB is built on NodeJS, and runs on the [Express web server](https://expressjs.com/). Additionally, it uses MariaDB to implement database functionality, and again DO has very good [documentation](https://www.digitalocean.com/community/tutorials/how-to-install-mariadb-on-centos-7) how how to set up and secure a database that can be used for AFB.

## Enhanced server security
It is recommended by the developers that a few extra measures should be implemented, namely:
1. [Fail2Ban](https://www.digitalocean.com/community/tutorials/how-to-protect-ssh-with-fail2ban-on-centos-7) offers protection from the thousands and thousands of automated, brute-force attacks that all public-facing web servers are subject to. It does this by, based off of how it is configured, either temporarily or permanently banning IP addresses that fail login authentication more than *n* times. 
2. As mentioned in the DO CentOS [starting documentation](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-centos-7), it is wise to change the SSH port to something that is not the default value of 22. 
3. To protect the webserver and customer privacy, the web server should have a SSL certificate installed, which will have the effect of encrypting web traffic between the server and the end user. Documentation how to set this up with a free service can be found [here](https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-centos-7)
