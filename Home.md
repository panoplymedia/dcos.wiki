Welcome to the dcos wiki!


# Navstar Failing
    sudo systemctl stop dcos-navstar
    sudo rm -rf /var/lib/dcos/navstar
    sudo systemctl start dcos-navstar

Error looks to be in `/var/lib/dcos/navstar/mnesia/kv2.DCD`