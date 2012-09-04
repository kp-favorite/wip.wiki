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

## Set timezone

The timezone for the server can be set with the command `dpkg-reconfigure tzdata`. It is also possible to set the timezone noninteractive.


```
sudo sh -c 'echo "Europe/Stockholm" > /etc/timezone'  
sudo sh -c 'dpkg-reconfigure -f noninteractive tzdata'
```