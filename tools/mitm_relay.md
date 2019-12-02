## About
#### Source: https://github.com/jrmdev/mitm_relay 

Proxying HTTP is fairly straightforward with Burp, but what about other protocols? mitm_relay wraps non-HTTP protocols in fake HTTP information so it can be proxied through Burp and supports both SSL and STARTTLS. Multiple relays can be set up at the same time and proxying is completely optional.

## Usage

See `python mitm_relay.py -h` for usage information. Instructions for correct setup of certificates can be found under the  *Certificates* header on the Github page.

### Examples

#### 1. `python mitm_relay.py -r tcp:1337:google.com:443 -p localhost:8080 -c server.pem -k server.key` 
* Relay all incoming TCP traffic on port `1337` to `google.com` on port `443` after proxying it through Burp.
* Example output: 
```
$ python mitm_relay.py -r tcp:1337:google.com:443 -p localhost:8080 -c server.pem -k server.key

[!] Client cert/key not provided.
[+] Webserver listening on ('127.0.0.1', 49999)
[+] Relay listening on tcp 1337 -> google.com:443
[+] New client: ('127.0.0.1', 59630) -> google.com:443
C >> S [ 127.0.0.1:59630 >> 172.217.2.14:443 ] [ Mon 02 Dec 02:18:07 ] [ 24 ]
testing, testing, 1 2 3


S >> C [ 172.217.2.14:443 >> 127.0.0.1:59630 ] [ Mon 02 Dec 02:18:08 ] [ 7 ]
00000000:  15 03 01 00 02 02 46                              |......F|


[!] [Errno 54] Connection reset by peer
[+] Client disconnected ('127.0.0.1', 59630)
Exiting...
```
