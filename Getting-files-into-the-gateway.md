# Python's built-in HTTP server

You can spawn a simple HTTP server that serves files from the current directory using Python.

## Computer → Gateway
### On your computer

##### Python 3
```sh
python3 -m http.server
```

##### Python 2
```sh
python2 -m SimpleHTTPServer
```

### On the gateway
```
wget http://[computer ip address]:8000/filename
```

## Gateway → Computer

Same as above but... you need Python on the gateway! The easiest way to get it is [using a chroot](https://github.com/Nimayer/fastgate-toolkit/wiki/Set-up-a-chroot).

Submit an issue if you find a statically linked Python interpeter that bundles the HTTP server.

# Netcat
Good for small files: bundled netcat seems to have some bugs. Netcat found at `/statusapi/usr/bin/nc` seems to work best.

## Sender listens
##### Sender
```sh
cat filename | nc -l -p 50000
```

##### Receiver
```sh
nc [sender ip address] 50000 > filename
```

## Receiver listens
##### Receiver
```sh
nc -l -p 50000 > filename
```

##### Sender
```sh
cat filename | nc [receiver ip address] 50000
```