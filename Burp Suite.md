## About
#### Source: https://portswigger.net/burp

Burp Suite is the perfect tool for everything HTTP. It can proxy, intercept, match and replace, replay, etc. The paid version includes many more features, but the community version is more than enough for basic functionality.

## Usage

See https://portswigger.net/burp/documentation for detailed documentation.

### Examples

1. Intercept 
    * Tell your browser/system to send data to Burp proxy, default is `localhost:8080`
    * Go to *Proxy > Intercept* and make sure *Intercept is on* is selected
    * Make an HTTP request and then do what you want with it in Burp
    * Example intercept of a Facebook login request:
    ![Burp Intercept](images/burp_intercept.png)

2. Replay
    * Go to *Proxy > HTTP history* after getting some traffic through Burp
    * Right-click on a packet and select *Send to Repeater*
    * Go to *Repeater* tab
    * Edit packet as you wish and select *Go* to replay the packet and observe the response

3. Match and Replace
    * Go to *Proxy > Options* and scroll down to the *Match and Replace* heading
    * Select *Add* then use regular expressions to make your rule
    * Example match and replace rule for changing Basic Authorization credentials:
    ![Burp Match and Replace](images/burp_match_and_replace.png)
