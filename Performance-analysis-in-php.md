xdebug has profiler for performance analysis, I though I'd test this. I have a Elastic Beanstalk server running in AWS. Amazon Linux seams to be CentOS/Redhat based soo packages are installed using yum.


```
[ec2-user@ip-10-234-213-53: ~] $ yum search xdebug
Loaded plugins: fastestmirror, priorities, security, update-motd
Loading mirror speeds from cached hostfile
 * amzn-main: packages.eu-west-1.amazonaws.com
 * amzn-updates: packages.eu-west-1.amazonaws.com
============================================= N/S Matched: xdebug =============================================
php-pecl-xdebug.x86_64 : PECL package for debugging PHP scripts

  Name and summary matches only, use "search all" for everything.

```

xdebug is available as a PECL package so itcan probably be installed with PECL as well:
```
[ec2-user@ip-10-234-213-53: ~] $ pecl search xdebug
WARNING: channel "pecl.php.net" has updated its protocols, use "pecl channel-update pecl.php.net" to update
Retrieving data...0%
Matched packages, channel pecl.php.net:
=======================================
Package Stable/(Latest) Local
xdebug  2.2.1 (stable)  2.1.2 Provides functions for function traces and profiling
```


I'll install with PECL:
```
sudo pecl install xdebug
```



