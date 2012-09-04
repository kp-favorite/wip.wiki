# A first basic configuration

## Set timezone

The timezone for the server can be set with the command `dpkg-reconfigure tzdata`. It is also possible to set the timezone noninteractive.


```
sudo sh -c 'echo "Europe/Stockholm" > /etc/timezone'  
sudo sh -c 'dpkg-reconfigure -f noninteractive tzdata'
```
