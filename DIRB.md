## About
#### Source: http://dirb.sourceforge.net/ 

DIRB scans a target for web-based resources. Many web servers accidentally expose pages that are not meant to be seen and could leave the system vulnerable. DIRB will attempt to find exposed pages based on a provided wordlist to find as many exposed resources as possible. It has the advantage of being able to do recursive searches, but is not multithreaded. 

## Usage

See `man dirb` for detailed documentation.

### Examples

#### 1. `dirb http://example.com wordlist.txt` 
    * Look for all pages recursively starting at at the base URL `http://example.com` with names that match an entry in `wordlist.txt`.
    * Example output (in progress): 
    ```
    $ dirb https://luker983.github.io /usr/share/wordlists/dirb/common.txt
    -----------------
    DIRB v2.22    
    By The Dark Raver
    -----------------

    START_TIME: Sun Dec  1 19:51:46 2019
    URL_BASE: https://luker983.github.io/
    WORDLIST_FILES: /usr/share/wordlists/dirb/common.txt

    -----------------

    GENERATED WORDS: 4612                                                          

    ---- Scanning URL: https://luker983.github.io/ ----
    + https://luker983.github.io/404 (CODE:200|SIZE:2765)                                     
    ==> DIRECTORY: https://luker983.github.io/about/                                          
    ==> DIRECTORY: https://luker983.github.io/assets/                                         
    ==> DIRECTORY: https://luker983.github.io/contents/                                       
    + https://luker983.github.io/feed (CODE:200|SIZE:6767)                                    
    --> Testing: https://luker983.github.io/idea 
    ```
