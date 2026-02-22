## Router

When installed on a router, NextDNS can apply different profiles based on the LAN client by using conditional configuration parameters. The `-profile` parameter can be specified several times with different profile IDs and conditions. Conditions can be subnet prefixes, IPs or MAC addresses.

If, for instance, we want:
* Clients in the `10.0.4.0/24` subnet to have the `12345` profile
* The host with the `00:1c:42:2e:60:4a` MAC address to have the `67890`
  profile
* The rest of the network to have the `abcdef` profile

The install command would be as follow:

```
sudo nextdns config set \
    -profile 10.0.4.0/24=12345 \
    -profile 00:1c:42:2e:60:4a=67890 \
    -profile abcdef
sudo nextdns restart
```

Note: the `-setup-router` will auto-detect the type of router and apply the
appropriate changes to integrate with it.

## Host

When running on the local machine, a profile can be selected based on the active user. This works on macOS, Windows and Linux (systemd-logind) only.

If for instance, we want:
* Profile `12345` when user `bob` is logged and active
* Profile `67890` when user `alice` is logged and active
* Profile `abcdef` when no user is logged and active

The install command would be as follow:
```
sudo nextdns config set \
    -profile @bob=12345 \
    -profile @alice=67890 \
    -profile abcdef
sudo nextdns restart
```

The default profile is used when no user is currently logged in on the machine.