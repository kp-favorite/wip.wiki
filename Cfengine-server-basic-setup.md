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
    allowconnects => { "192.168.0.15" };
    maxconnections => "5";
    trustkeysfrom => { "192.168.0.15" };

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
        "/var/cf-masterfiles/"
            admit => { "192.168.0.15" };

        # All policy hosts to 'push'.
        "${sys.workdir}/bin/cf-agent"
            admit => { "192.168.0.15" };
}

body runagent control {
    hosts => {
        "192.168.0.15"
    };
}

```

## Set timezone

The timezone for the server can be set with the command `dpkg-reconfigure tzdata`. It is also possible to set the timezone noninteractive.


```
sudo sh -c 'echo "Europe/Stockholm" > /etc/timezone'  
sudo sh -c 'dpkg-reconfigure -f noninteractive tzdata'
```