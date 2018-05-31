MySQL is a popular database management system used for web and server applications. This guide will introduce how to install, configure and manage MySQL on a Linode running Ubuntu 14.04 LTS (Trusty Tahr).
Note:

This guide is written for a non-root user. Commands that require elevated privileges are prefixed with sudo. If you’re not familiar with the sudo command, you can check our Users and Groups guide.

[MySQL installation guide](https://www.linode.com/docs/databases/mysql/install-mysql-on-ubuntu-14-04/)

***

**importing .sql file:**

mysql> use db_name;

mysql> source filename.sql;