# Cfengine

## Resources

 * http://cfengine.com/manuals/cf3-quickstart
 * https://cfengine.com/manuals/cf3-tutorial#
 * https://cfengine.com/manuals/cf3-solutions/
 * http://www.cfengine.org/manuals/cf3-reference.html

 * https://cfengine.com/forum/list.php?3
 * http://prefetch.net/blog/index.php/category/cfengine/

 * http://watson-wilson.ca/2011/05/cfengine-3-cookbook-begins.html
 * http://www.verticalsysadmin.com/cfengine/beginning_examples/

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

sudo cf-agent --verbose
...
cf3> Outcome of version (not specified) (agent-0): Promises observed to be kept 56%, Promises repaired 44%, Promises not repaired 0%
```

Now it seams to work better. I have no clue with the exmample files we copied actually do though...


## Setup policy server (also in the master/policy server)

The commercial edition seams to be necessary for this to work:

<pre>
sudo cf-agent --verbose --bootstrap --policy-server 'IP-adress'
</pre>

## Schedule jobs to run every 5 minutes

<pre>
sudo crontab -e
0,5,10,15,20,25,30,35,40,45,50,55 * * * * /usr/sbin/cf-execd -F <PATH>
</pre>



# Getting started with configurations

The learning curve for cfengine seams rather steep. I started with reading this crash course: https://cfengine.com/manuals/cf3-Reference#A-simple-crash-course

You should now be familiar with these concepts:

 1. promiser-type
 1. associations - are used by the promiser-type
 1. promiser - the abstract object making the promise
 1. promisee - the abstract object to whom the promise is made


Generalized syntax:

```
type:
     
        classes::
     
         "promiser" -> { "promisee1", "promisee2", ... }
     
            attribute_1 => value_1,
            attribute_2 => value_2,
            ...
            attribute_n => value_n;
```

You should also have learned the best practices when writing promises:
```
    comment => "Update the configuration from a master server",
    handle     => "update_policy",

    depends_on => {"serve_updates"},

```

Show availande classes:
```
sudo cf-promises -v
```

Types of hosts:

 * cf-agent - Keeps promisis in common and agent
 * execd - Runs agent and also keeps promisis in common
 * monitord - keeps promisis in common and monitor
 * serverd - Keeps promisis in common and server
 * cf-report - print reports from the cfengine database, keeps promisis in common

Now take a look at this: https://cfengine.com/manuals/cf3-solutions/


# A first basic configuration

## Set timezone

The timezone for the server can be set with the command `dpkg-reconfigure tzdata`. It is also possible to set the timezone noninteractive.


```
sudo sh -c 'echo "Europe/Stockholm" > /etc/timezone'  
sudo sh -c 'dpkg-reconfigure -f noninteractive tzdata'
```


