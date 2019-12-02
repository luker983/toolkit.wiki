## About
#### Source: https://github.com/OJ/gobuster 

Gobuster is a multithreaded Go utility for the brute-force discovery of web-based resources. Many web servers accidentally expose pages that are not meant to be seen and could leave the system vulnerable. Gobuster will attempt to find exposed pages based on a provided wordlist to find as many exposed resources as possible. One thing to note is that Gobuster does not do recursive search. 

## Usage

See `gobuster help` for detailed documentation.

### Examples

#### 1. `gobuster dir -u http://example.com -w wordlist.txt` 
    * Look for all top-level pages at URL `http://example.com` with names that match an entry in `wordlist.txt`.
    * Example output: 
    ```
    $ gobuster dir -u https://luker983.github.io -w /usr/share/wordlists/dirb/common.txt
    ===============================================================
    Gobuster v3.0.1
    by OJ Reeves (@TheColonial) & Christian Mehlmauer (@_FireFart_)
    ===============================================================
    [+] Url:            https://luker983.github.io
    [+] Threads:        10
    [+] Wordlist:       /usr/share/wordlists/dirb/common.txt
    [+] Status codes:   200,204,301,302,307,401,403
    [+] User Agent:     gobuster/3.0.1
    [+] Timeout:        10s
    ===============================================================
    2019/12/01 19:29:00 Starting gobuster
    ===============================================================
    /404 (Status: 200)
    /about (Status: 301)
    /assets (Status: 301)
    /contents (Status: 301)
    /feed (Status: 200)
    /images (Status: 301)
    /index (Status: 200)
    /index.html (Status: 200)
    /pdfs (Status: 301)
    /robots.txt (Status: 200)
    /sitemap (Status: 200)
    /sitemap.xml (Status: 200)
    ===============================================================
    2019/12/01 19:29:58 Finished
    ===============================================================
    ```
