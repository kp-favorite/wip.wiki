# A first basic configuration

## Initial setup

Copied from: http://watson-wilson.ca/2011/05/cfengine-3-cookbook-begins.html

Put this into /etc/cfengine3/promises.cf:

```
#######################
# promises.cf
#######################

body common control {

        bundlesequence => {
            "server",
        };


    any::
        inputs => {
            "cfengine_stdlib.cf",
            "cf-serverd.cf",
        };
}

body agent control {
# Do not rely on DNS
    skipidentify => "true";
}
```

Put this into /etc/cfengine3/cf-serverd.cf 
```
body server control {
# Do not use DNS
    skipverify => { ".*" };
    allowconnects => { "*" };     # Should be a IP-adress or net, 192.168.0.15 etc.
    maxconnections => "5";
    trustkeysfrom => { "*" };     # Should be a IP-adress or net, 192.168.0.15 etc.

    cfruncommand =>
            "${sys.workdir}/bin/cf-agent";
    allowusers => { "root" };

}

# ensure server is running.
bundle agent server {
    processes:

        "cf-serverd"
            restart_class => "start_cfserverd";

    commands:

        start_cfserverd::
            "${sys.workdir}/bin/cf-serverd";
}


bundle server access_rules {
    access:
        "/var/lib/cfengine3/masterfiles/"   # Needs to be changed according to distro
            admit => { "*" };               # Should be a IP-adress or net, 192.168.0.15 etc.

        # All policy hosts to 'push'.
        "${sys.workdir}/bin/cf-agent"
            admit => { "*" };               # Should be a IP-adress or net, 192.168.0.15 etc.
}

body runagent control {
    hosts => {
        "*"                               # Should be a IP-adress or net, 192.168.0.15 etc.
    };
}

```

## Hello world

Put his in /home/ubuntu/promises.cf
```
body common control {

    bundlesequence => {
        "recipe",
    };

    inputs => {
        "cfengine_stdlib.cf",
    };
}

bundle agent recipe {

# Recipe promise here
reports:
  cfengine_3::
      "Hello world!";
}
```

Make intial setup for the ubuntu user and execute:
```
# Need a keypair, only needs to be done once per user
cf-key

# Need to copy binaries
cp /var/lib/cfengine3/bin/cf-* ~/.cfagent/bin

# Fix permissions
chmod go-rwx promisis.cf 

# Make include file readble for everyone
sudo -s 'chmod a+r /etc/cfengine3/cfengine_stdlib.cf'

# Copy include file and make it mine
sh -c 'cp /etc/cfengine3/cfengine_stdlib.cf .'
sudo sh -c 'chown ubuntu cfengine_stdlib.cf'

# Validate file
cf-promises -f ~/promisis.cf 

# Hello world!
cf-agent -Kv -f ~/promisis.cf
```

The output looks like this:

```
...
cf3>     .........................................................
cf3>     Promise handle: 
cf3>     Promise made by: Hello world!
cf3>     .........................................................
cf3> 
cf3> Report: Hello world!
cf3> R: Hello world!
cf3> 
cf3>      +  Private classes augmented:
cf3> 
cf3>      -  Private classes diminished:
...
cf3> Outcome of version (not specified) (agent-0): Promises observed to be kept 0%, Promises repaired 100%, Promises not repaired 0%
cf3> Estimated system complexity as touched objects = 0, for 1 promises
cf3>  -> Writing last-seen observations
cf3>  -> Keyring is empty
cf3>  -> No lock purging scheduled
```

## Set timezone

The timezone for the server can be set with the command `dpkg-reconfigure tzdata`. It is also possible to set the timezone noninteractive.


```
sudo sh -c 'echo "Europe/Stockholm" > /etc/timezone'  
sudo sh -c 'dpkg-reconfigure -f noninteractive tzdata'
```

## Install webmin


Make promises out of this:

```
sudo nano /etc/apt/sources.list

deb http://download.webmin.com/download/repository sarge contrib
deb http://webmin.mirror.somersettechsolutions.co.uk/repository sarge contrib


cd /root
wget http://www.webmin.com/jcameron-key.asc
apt-key add jcameron-key.asc

apt-get update
apt-get install webmin
```


## pull git repository periodically

* https://cfengine.com/manuals/cf3-Reference#Familiiarizing-yourself
* http://cfengine.com/manuals/st-schedule#Commands-promises
* http://cfengine.com/manuals/cf3-Reference#Function-splayclass

Login to the server and:
```
cd && cd .ssh
ssh-keygen -t rsa -C "your_email@youremail.com"
# Add SSH key to github (or whatever git host you are using)
ssh -T git@github.com
```

```
body common control

{
bundlesequence  => { "example" };
}

###########################################################

bundle agent example

{     
classes:

  "my_result" expression => splayclass("$(sys.host)$(sys.ipv4)","daily");

reports:

  my_result::

    "Load balanced class activated";

}

bundle agent testbundle

{
vars:

  "size" int => "46k";
  "rand" int => randomint("33","$(size)");

commands:

  "/bin/echo"
     args => "Hello world - $(size)/$(rand)",
     contain => standard,
     classes => cdefine("followup","alert");

  followup::

     "/bin/ls"
       contain => standard;

reports:

  alert::

     "What happened?";

}

######################################################################

body contain standard

{
exec_owner => "mark";
useshell => "true";
}

######################################################################

body classes cdefine(class,alert)

{
promise_repaired => { "$(class)" };
repair_failed => { "$(alert)" };
}
```


## Run cf-agent at random intervals

Run cf-agent at random interval no longer than maximum 10 minutes:

```
body executor control
{
splaytime => "10";              # Minutes
}
```
