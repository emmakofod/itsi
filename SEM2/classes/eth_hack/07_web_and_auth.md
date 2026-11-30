## Mindset change when web ppps

so no nmap and finding known vulns, but finding custom flaws in the framwork fx.

## HTTP and sessions

HTTP is clear text and stateless - server gets a req and sends an answer.

req = get, path, headers, maybe a body
response = status, ,header, maybe a body

Anythong you can type you can send.


![opgave](image-10.png)

we could use: with captcha, some js, but in the response we can see the user agent, the refere and the cookkie aswell -> fingerprinting, guess work

the borwser did autfill the most of this req. But technically we could change it to whatever. All the data is just text, so you have to see it as potentially compomised.

### Stateless
thas why we use cookies to try and have some memory

after a log in , you have a token and the backend checks is the lcient is auth'ed or not.

make it stateful with db with sesion toklen with exp date -> check, needs a db call to see int he db data for every request with auth.


Popular now : 

server side token ot self contained (JWT) tokens.

## OWASP top 10
https://top10.owasp.org/2025/

### How to  use it?

is a list over catgegories of vulnerabilities, built on public data- A real good guideline. community built.
So changes can occur and mishaps can happen.
Awareness list not actual indiciodual checklist.

### Waht we look at today 

A01: Broken access control
A05: Injection
A07: Authentication failures

### Opgave : Maps these bugs

1. Change a number in the address bar and you see another users invoice
    BROKEN ACCESS CONTROL
2. The admin panel still has its factory password
    **SECURITY MISCONFIGURATION**, BROKEN ACCESS CONTROL, AUTHENTICATION FAILURES etc.
3. A library the app depends on was backdoored upstream
    SOFTWARE SUPPLY CHAIN FAILURE
4. Passwords are stored with a fast, unsalted hash
    CRYPTOGRAPHIC FAILURES
5. The attacker was inside for months and nothing raised an alarm
    SECURITY LOGGING AND ALERTING FAILURES
6. When the auth service times out, the app lets everyone in
    MISHANDLING OF EXCEPTIONAL CONDITIONS

### Where to pratice this 
PortSwigger's Web Security Academy is free, and has amazing labs!
Optional further practice on PortSwigger’s labs:
- Cross-site scripting (XSS)
- Cross-site request forgery (CSRF)
- Clickjacking
- JWT attacks

https://portswigger.net/web-security

## BURP
- Intercepting proxy
- Repeater
- Intruder

### Intercepting proxy
Your own MitM -> all internet history in big details.
intercepts stops the message in flight then youc an edit it and then  let it go.

![intercepter](image-11.png)


### Repeater

Edit a req, send it and comparethe responses.
![repeater](image-12.png)

### Intruder
Runs againts a list - ex all messages on this site /messages/<1><2> etc
and then compare

![intruder](image-13.png)

### Setting up 
Use the pdf guide "burp-suite.pdf"

## Browser trust model

### Same origin policy
A browser just simply runs the cod eyou give it.
So if a js third party adds some shit to it from another website, it will stop it. But if something is added directly in this code, it will run it.
![same origin policy](image-14.png)

### What it does not stop
Limits only whts can be read, not what can be sent.
So possible to request to other sites.

Also doesnt do anything against code inside the origin.

So attacker want 1 of 2 things:
if you are in the origin, ,you can request whatever you want.
![attacker choices](image-15.png)

## XSS
### Data becomes code
Cross site scripting

A page is a mix of dev markup and someboys data

If teh browser reads data as markup, its now code.
![injection](image-16.png)

### Reflected
Is when the attacker makes a crafted link, user clicks on link and the browser reflectes xss.
Needs an otheer user to click on link.
use social manipulation -> not so critical cause not sneaky and just ien person per attack.

![reflected](image-17.png)

### Stored

The payload is injected and stored on server
It gets served to everyone who views that content afterwards.
And some of the users ahve more rights on the site tha you do, so more info for you.

Reflected is like prank call, stored is a trap left in the lobby.
![stored](image-18.png)

### Opgave: Who gets hurt?
Answer either: just me, one other person, or everyone.

1. Text in my own profile that only I can ever see
    Just me
2. A value in a link that I get a colleague to click
    One other person
3. A comment on the most popular page of the site
    Everyone
4. A note that only a staff member will ever read
    one other person

! This is part of the CVSS / severity scoring you do in you reports !

People think is more important than it actually is.

### When testing xss 

Standard test is makign an alerrt pop up. That way we know js is running.
The pop up is just the visualisation.
![examples](image-19.png)

## Tokens and sessions

### JWT tokens

A JSON web token is 3 parts, separated ny dots and base64 encoded.
- Header = which algo was used
- Payload = teh claims, such as you you are and when this expires
- Signature = proof that the server issued this exact content

![JWT token structure](image-20.png)


### Signed vs encrypted

Encoding = anyone can reverse it, no key involved
Encrypted = only someone with the key can read it
Signing = anyone can read it, only someone withg the key can produce it

JWT is like a postcard with a wax seal. Everyoe can read it, the seal just provess integrity.

![JWT signing](image-21.png)

### OPgave : would you put it in a JWT?

1. the user's ID
    Yes
2. an expiry time
    Yes
3. the user's role
    Yes
4. the user's home address
    No
5. the user's password hash
    NO
6. an API key for a third-party service
    NO

### Stealing a token is BECOMIG the user for that time being

auth only happens once, the toekn is the same evrytime after that.

injected scripts rns inside the origin. If it cam read the the token, it cam send it anywhere.

    - no pwd needed (so fuck MFA aswell)
    - no MFA prompt
    - no failed login logs to alert anyone

Often the only thing standing in the way is one cookie attribute

### Someone with more power

Stored XSS has one naaasty property: 
- You decide what is planted and the app decides who reads it.

Plenty of people are paid to read what users submit
- moderators, reviewers and admins

They open you content with more privileges than you ahve
- and your input ruhns with their powers

We can provilege escalate persistentlty through token stealing
-  but we can also just have our payload perform the cation sidireclty.


## Browser helping
### Open redirect
A sitte sends you to a url it took rom input with no checks (A01).
nothing on the site breaks, but it look slike a trusted domain.
This makes convincing phishing and is useful in longer chains.

![open redirect](image-22.png)

### Cross site request forgery (CSRF)
The browser attached the session cookie to reqs for a site (NO matter waht caused the reqs)
So a request the user never meant to send still arriives but with the users creds are a free gift.

The attacker never sees the response, but doesnt need to anyways - the trigger can be anywhere the victim browses (that can send a req)

![CSRF](image-23.png)

### Spot the trust assumption
1. "The request carried a valid session cookie, so the user must have
clicked the button."
2. "The link points at our own domain, so it is safe."
3. "Only staff view that page, so it does not need escaping."
4. "It came from our form, so it has the right shape."

### Clickjacking
is when you frame a real page (like iframe and yt embedding) loaded invisibly on top of a decoy.
So the user clicks the decoy and the clicks lands on the real site with the real session (A06)

![clickjacking](image-24.png)

### Why filters fail
![filters](image-25.png)

## Client side defences

### Output encoding in context

This is the real fix for XSS: **Treat the value as datra at the moment it goes into the page**

HTML text, an attribute, a url and js all have != rules.
Use the frameworks auto escaping and do not switvh it off!!!!!!

If javascript : we want to encoode everything so nothign looks like code.

![output encoding](image-26.png)

### Content Security Policy (CSF)
![CSP](image-27.png)

### Cookie attributes
![cookie attr](image-28.png)

### Anti CSRF tokens and redirects
![anti csrf tokens](image-29.png)
https://www.cobalt.io/learning-center/csrf-bypasses

### Origin and redirects

Same origin policy : reqs must originate form the site itself

Redirects:
- use a short allowlist (whitelist) of dests / only paths wiithin your site
- "Starts with out domain" is **not** an allowlist

# MANDATORY 2
![mandatory 2](image-30.png)
![mandatory 2.1](image-31.png)

