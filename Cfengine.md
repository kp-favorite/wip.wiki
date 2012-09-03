# Cfengine

* http://cfengine.com/manuals/cf3-quickstart
* https://cfengine.com/manuals/cf3-tutorial#

<pre>
sudo apt-get install cfengine3

sudo ls /etc/cfengine3/
ls /var/lib/cfengine3/

sudo nano /var/lib/cfengine3/inputs/hello.cf
body common control  
{
bundlesequence => { "test" };
}

bundle agent test
{
reports:
  cfengine_3::
      "Hello world!";
}

# Fix permission
sudo chmod og-rwx /var/lib/cfengine3/inputs/hello.cf 

# Should not show anything
sudo cf-promises -f /var/lib/cfengine3/inputs/hello.cf

# Should print Hello world
sudo cf-agent -f /var/lib/cfengine3/inputs/hello.cf 
</pre>



## Setup policy server (also in the master/policy server)

<pre>
sudo cf-agent --bootstrap --policy-server 'IP-adress'
</pre>

### Troubleshooting

```
ubuntu@ip-10-229-78-246:~$ sudo cf-agent --bootstrap --policy-server localhost
There is no readable input file at ./failsafe.cf
 !!! System error for stat: "No such file or directory"
cf-agent was not able to get confirmation of promises from cf-promises, so going to failsafe
Can't stat file "/var/lib/cfengine3/inputs/failsafe.cf" for parsing
 !!! System error for stat: "No such file or directory"
```

Found this link:

 * http://prefetch.net/blog/index.php/2010/07/02/cfengine-3-tutorial-part-4-client-failsafe-cf-and-update-cf/
 * http://prefetch.net/blog/index.php/category/cfengine/



Start daemons

* http://givemeit.com/content/cfengine3-ubuntu

<pre>
cd /etc/cfengine3
sudo mv hello.cf promises.cf

sudo vi /etc/default/cfengine3

sudo /etc/init.d/cfengine3 start

ps -ef | grep cf

cf-agent --verbose 

sudo crontab -e
0,5,10,15,20,25,30,35,40,45,50,55 * * * * /usr/sbin/cf-execd -F <PATH>
</pre>



# Getting started 

The learning curve for cfengine seams rather steep. 

 * https://cfengine.com/manuals/cf3-solutions/