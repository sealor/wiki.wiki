# HTTP(S) tunnel to proxy with ROT1 encoding

Server:
```
socat -d tcp4-l:8082,fork,reuseaddr 'system:"stdbuf -o0 -i0 tr za-y ab-z | socat - tcp4:127.0.0.1:3128"'
```

Client:
```
socat -d tcp4-l:8082,fork 'system:"stdbuf -i0 -o0 tr ab-z za-y | socat - tcp4:server.de:8082"'
curl --proxy 127.0.0.1:8082 https://github.com
```

# DNS tunnel

Server:
```
socat -d tcp4-l:8081,reuseaddr,fork udp4-sendto:8.8.8.8:53
```

Client:
```
socat -d udp4-l:53,reuseaddr,fork tcp4:server.de:8081
echo nameserver 127.0.0.1 > /etc/resolv.conf
```