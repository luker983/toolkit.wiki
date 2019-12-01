## Description
#### Source: https://nmap.org/

Nmap is a tool that maps out networks. It attempts to detect hosts on a network and then fingerprint the operating system, firewall, services, and their versions. It can be used on large networks or on a single host. 

## Usage

### Common Options

1. `nmap -sC -sV -p- 10.0.0.1` 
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
