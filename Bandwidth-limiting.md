The "boost"/"stop" web panel features actually call `/usr/sbin/boost_util.sh` to do their job. It looks like doing it manually is a lot more reliable.

## Limit device bandwidth
To ~1 Mbps in my test
```sh
/usr/sbin/boost_util.sh stop 1 [ip address]  # enable
/usr/sbin/boost_util.sh stop 0 [ip address]  # disable
```

## Prioritize device bandwidth
```sh
/usr/sbin/boost_util.sh boost 1 [ip address]  # enable
/usr/sbin/boost_util.sh boost 0 [ip address]  # disable
```

## Apply new rules (maybe)
`status.cgi` from the web UI calls a program after these settings are applied:
```sh
/usr/sbin/send_event_tr69 HostCFG
```
I'm not sure if it's actually needed.