## About
#### Source: https://nmap.org/

Nmap is a tool that maps out networks. It attempts to detect hosts on a network and then fingerprint the operating system, firewall, services, and their versions. It can be used on large networks or on a single host. 

## Usage

See `man nmap` for detailed documentation.

### Examples

#### 1. `nmap -sC -sV -p- 10.0.0.1` 
    * Run default scripts and version detection on all ports, with the target host `10.0.0.1`
    * Example output: 
    ```
    $ nmap -sC -sV -p- 10.0.0.49
    Starting Nmap 7.70 ( https://nmap.org ) at 2019-12-01 16:19 MST
    Nmap scan report for 10.0.0.49
    Host is up (0.0086s latency).
    Not shown: 65532 closed ports
    PORT      STATE SERVICE VERSION
    22/tcp    open  ssh     OpenSSH 8.1 (protocol 2.0)
    32400/tcp open  http    Plex Media Server httpd
    | http-auth:
    | HTTP/1.1 401 Unauthorized\x0D
    |_  Server returned status 401 but no WWW-Authenticate header.
    |_http-cors: HEAD GET POST PUT DELETE OPTIONS
    |_http-title: Unauthorized
    32469/tcp open  upnp    Platinum UPnP 1.0.5.13 (UPnP/1.0 DLNADOC/1.50)

    Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
    Nmap done: 1 IP address (1 host up) scanned in 30.25 seconds
    ```

#### 2. `nmap -O -Pn -oA scan 10.0.0.0/24`
    * Run OS detection, skip host discovery, and output to the three major formats with the name 'scan' (`scan.xml`, `scan.gnmap`, `scan.nmap`) with 256 target hosts from `10.0.0.0` to `10.0.0.255`
    * Example output (truncated):
    ```
    $ nmap -O -Pn -oA scan 10.0.0.0/24
    Starting Nmap 7.70 ( https://nmap.org ) at 2019-12-01 16:33 MST
    Nmap scan report for 10.0.0.49
    Host is up (0.0037s latency).
    Not shown: 999 closed ports
    PORT   STATE SERVICE
    22/tcp open  ssh
    MAC Address: DC:A6:32:03:DF:26 (Unknown)
    No exact OS matches for host (If you know what OS is running on it, see https://nmap.org/submit/ ).
    TCP/IP fingerprint:
    OS:SCAN(V=7.70%E=4%D=12/1%OT=22%CT=1%CU=31705%PV=Y%DS=1%DC=D%G=Y%M=DCA632%T
    OS:M=5DE44EDC%P=x86_64-apple-darwin18.0.0)SEQ(SP=105%GCD=1%ISR=104%TI=Z%CI=
    OS:Z%II=I%TS=A)OPS(O1=M5B4ST11NW7%O2=M5B4ST11NW7%O3=M5B4NNT11NW7%O4=M5B4ST1
    OS:1NW7%O5=M5B4ST11NW7%O6=M5B4ST11)WIN(W1=7120%W2=7120%W3=7120%W4=7120%W5=7
    OS:120%W6=7120)ECN(R=Y%DF=Y%T=40%W=7210%O=M5B4NNSNW7%CC=Y%Q=)T1(R=Y%DF=Y%T=
    OS:40%S=O%A=S+%F=AS%RD=0%Q=)T2(R=N)T3(R=N)T4(R=Y%DF=Y%T=40%W=0%S=A%A=Z%F=R%
    OS:O=%RD=0%Q=)T5(R=Y%DF=Y%T=40%W=0%S=Z%A=S+%F=AR%O=%RD=0%Q=)T6(R=Y%DF=Y%T=4
    OS:0%W=0%S=A%A=Z%F=R%O=%RD=0%Q=)T7(R=N)U1(R=Y%DF=N%T=40%IPL=164%UN=0%RIPL=G
    OS:%RID=G%RIPCK=G%RUCK=G%RUD=G)IE(R=Y%DFI=N%T=40%CD=S)

    Network Distance: 1 hop

    Nmap scan report for 10.0.0.68
    Host is up (0.017s latency).
    All 1000 scanned ports on 10.0.0.68 are closed
    MAC Address: 7C:38:AD:4F:2B:5B (Unknown)
    Too many fingerprints match this host to give specific OS details
    Network Distance: 1 hop
    ...
    ```

## Resources

### nmap-bootstrap-xsl
#### Source: https://github.com/honze-net/nmap-bootstrap-xsl

Looking at raw scan data can be difficult, especially when scanning a large network. Nmap provides a stylesheet option that opens the door for output that is easier to navigate and easier on the eyes. `nmap-bootstrap-xsl` is an Nmap stylesheet that outputs a beautiful HTML file. However, it does sometimes omit important information so be sure to check the raw output when scan data is critical.

#### Usage
1. Include `--stylesheet https://raw.githubusercontent.com/honze-net/nmap-bootstrap-xsl/master/nmap-bootstrap.xsl` option when running a scan
2. Convert the XML output from a previous scan by downloading `nmap-boostrap.xsl` and running `xsltproc -o scan.html nmap-bootstrap.xsl scan.xml`
