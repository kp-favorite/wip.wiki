# Cfengine

## Resources

 * http://cfengine.com/manuals/cf3-quickstart
 * https://cfengine.com/manuals/cf3-tutorial#
 * http://www.cfengine.org/manuals/cf3-reference.html

 * https://cfengine.com/forum/list.php?3
 * http://prefetch.net/blog/index.php/category/cfengine/


## Installation

I'm using Ubuntu 12.04. 

NOTE: Make sure you don't miss the `sudo` command. The command will run as user ubuntu otherwise and use input files from the .cfagent folder in the home directory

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



## Start daemons

Example files are shipped with the installation:

```

more /usr/share/doc/cfengine3/README.Debian 

ls /usr/share/doc/cfengine3/examples/

sudo cp /usr/share/doc/cfengine3/examples/* /etc/cfengine3/

sudo nano /etc/cfengine3/site.cf

sudo vi /etc/default/cfengine3
...
RUN_CFMONITORD=1
RUN_CFSERVERD=1
RUN_CFEXECD=1

sudo /etc/init.d/cfengine3 start

ps -ef | grep cf

sudo cf-agent --verbose 
```

### Troubleshooting

```
sudo cf-agent --verbose 
...
cf3> SERIOUS SECURITY ALERT: path race exploited in recursion to/from /var/lib/cfengine3/inputs. Not safe for agent to continue - aborting
```

Found this: https://bugs.launchpad.net/ubuntu/+source/cfengine3/+bug/646777

```
ls -al /var/lib/cfengine3/inputs

# Update the config file and replace /var/lib/cfengine3/inputs with /etc/cfengine3
sudo nano /etc/cfengine3/update.cf



```

## Setup policy server (also in the master/policy server)

The commercial edition seams to be necessary for this to work:

<pre>
sudo cf-agent --verbose --bootstrap --policy-server 'IP-adress'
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


### Another try: Start daemons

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