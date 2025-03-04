1) Default Credentials
* Leaving default or weak/predictable admin credentials to bypass the login module creates a security risk.
2) Weak Credentials (aka bad requirements)
* User(s) with weak passwords pose a security risk as they are susceptible to brute-force attacks
3) Missing Brute-Force Protection
* The login module should contain a parameter to detect and block brute-force attacks in order to prevent them
4) Cross-site scripting
* If a user can execute script via the login module this is a security vulnerability
5) Phishing attacks🎣
* If a hacker is able to gain credentials via a phishing attack, this is a security vulnerability
6) Username enumeration
* This allows hackers to know if usernames are valid or not, resulting in a security vulnerability if they are able to leverage this  
7) Credentials over encrypted channel (HTTP, instead of HTTPS)
* Through sniffing, hackers may be able to get credentials
8) Bad Session Management
Hackers could forge session tokens to impersonate users or other attacks to gain unauthorized access
9) SQL Injection
* SQL injection could be used to bypass authentication
10) Flawed/nonexistent 2FA
* 2FA can add a layer of authentication so forgoing this or having faulty 2FA is a security risk
11) Password sharing/Public network
* Coffee shop, Retail store, Library 
12) Human negligence (leaving computers unlocked, theft, etc)
* One of the most common threats (self-explanatory)
