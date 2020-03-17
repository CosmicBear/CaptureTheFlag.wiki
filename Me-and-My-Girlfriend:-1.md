## Machine

The machine can be found at [VulnHub](https://www.vulnhub.com/entry/me-and-my-girlfriend-1,409/)

**Pwned** - flags can be found in [flags.txt](https://github.com/CosmicBear/CaptureTheFlag/tree/master/Machines/Me-and-My-Girlfriend-1/flags.txt)

### Phases

[Information Gathering - Initial Scans]()  
[Web Application Content Enumeration - Manual Browsing]()  
[Web Application Content Enumeration - Registration]()  
[Vulnerability Identification - Url parameter]()  
[Attack and Exploit - Insecure Direct Object Reference (IDOR)]()  
[File System Enumeration - Find the first Flag]()  
[Attack and Exploit - Privilege Escalation]()  
[File System Enumeration - Find the Last Flag]() 

## Let the hacking begin

> "Be sure you positively identify your target before you pull the trigger." - Tom Flynn <br><br>
The first step is as always to identify your target. Use your favourite tool/method like ping sweep, netdiscover or any other tool.

<br>

### Information Gathering - Initial Scans

As always, starting with a Nmap scan and outputting the result to a file for quick review later. Note that we have made an entry (mygf.local) in the local hosts file referring to the target machine.

![image](https://user-images.githubusercontent.com/43524744/74389169-ac3d8900-4dfd-11ea-9395-6fdd824f10a2.png)

```
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 6.6.1p1 Ubuntu 2ubuntu2.13 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   1024 57:e1:56:58:46:04:33:56:3d:c3:4b:a7:93:ee:23:16 (DSA)
|   2048 3b:26:4d:e4:a0:3b:f8:75:d9:6e:15:55:82:8c:71:97 (RSA)
|   256 8f:48:97:9b:55:11:5b:f1:6c:1d:b3:4a:bc:36:bd:b0 (ECDSA)
|_  256 d0:c3:02:a1:c4:c2:a8:ac:3b:84:ae:8f:e5:79:66:76 (ED25519)
80/tcp open  http    Apache httpd 2.4.7 ((Ubuntu))
|_http-server-header: Apache/2.4.7 (Ubuntu)
|_http-title: Site doesn't have a title (text/html).
MAC Address: 98:01:A7:9B:37:67 (Apple)
Device type: general purpose
Running: Linux 3.X|4.X
OS CPE: cpe:/o:linux:linux_kernel:3 cpe:/o:linux:linux_kernel:4
OS details: Linux 3.2 - 4.9
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

When discovering port 80 is open, we can run a Nikto scan to hopefully get some useful information.

![image](https://user-images.githubusercontent.com/43524744/74389517-b3b16200-4dfe-11ea-953e-abb5d9eb1cfa.png)

```
+ GET Retrieved x-powered-by header: PHP/5.5.9-1ubuntu4.29
+ GET The anti-clickjacking X-Frame-Options header is not present.
+ GET The X-XSS-Protection header is not defined. This header can hint to the user agent to protect against some forms of XSS
+ GET The X-Content-Type-Options header is not set. This could allow the user agent to render the content of the site in a different fashion to the MIME type
+ GET Entry '/heyhoo.txt' in robots.txt returned a non-forbidden or redirect HTTP code (200)
+ GET "robots.txt" contains 1 entry which should be manually viewed.
+ HEAD Apache/2.4.7 appears to be outdated (current is at least Apache/2.4.37). Apache 2.2.34 is the EOL for the 2.x branch.
+ ROEIQQCF Web Server returns a valid response with junk HTTP methods, this may cause false positives.
+ OSVDB-3268: GET /config/: Directory indexing found.
+ GET /config/: Configuration information may be available remotely.
+ OSVDB-3268: GET /misc/: Directory indexing found.
+ OSVDB-3092: GET /misc/: This might be interesting...
+ OSVDB-3233: GET /icons/README: Apache default file found.
```

<br>

### Web Application Content Enumeration - Manual Browsing

Navigating to the website does not give us much - _"Who are you? Hacker?"_ - oh yes we are!

![image](https://user-images.githubusercontent.com/43524744/74389849-ddb75400-4dff-11ea-9ba8-66cbf195610b.png)

Checking the source code gives us, however, a very interesting hint.

![image](https://user-images.githubusercontent.com/43524744/74389857-e27c0800-4dff-11ea-98a7-fc5b9d966fc3.png)

Now using the X-Forwarded-For Header add-on for Firefox to spoof the IP 127.0.0.1

![image](https://user-images.githubusercontent.com/43524744/74389865-e60f8f00-4dff-11ea-9630-9709172cfbb4.png)

shows us the actual website of Ceban Corp.

![image](https://user-images.githubusercontent.com/43524744/74389873-e9a31600-4dff-11ea-9165-b3e1b0f7778d.png)

<br>

### Web Application Content Enumeration - Registration

Going to the registration page, we try create an user

![image](https://user-images.githubusercontent.com/43524744/76900259-626a1780-686f-11ea-9fdb-9a197d16b766.png)

and now logging in as that new user.

![image](https://user-images.githubusercontent.com/43524744/76900330-82014000-686f-11ea-9f62-ca561f673c30.png)

We immediately land on a dashboard page.

![image](https://user-images.githubusercontent.com/43524744/76900394-a3622c00-686f-11ea-875c-a216237cfa2a.png)

<br>

### Vulnerability Identification - Url parameter

When going to the Profile page, we notice the url parameter _user_id_ is interesting because it could be vulnerable to Insecure Direct Object Reference (IDOR).

![image](https://user-images.githubusercontent.com/43524744/76900574-fc31c480-686f-11ea-9ed2-5d88ca30eb14.png)

We can test by inserting another number into the _user_id_ parameter e.g. 1.

![image](https://user-images.githubusercontent.com/43524744/76900686-356a3480-6870-11ea-86cc-fbb1fb902e71.png)

As expected, we got access to another users profile information.

<br>

### Attack and Exploit - Insecure Direct Object Reference (IDOR)

Now that we found a vulnerability and have access to the profiles of another users. Let us make the password field plain text and start collecting passwords.

![image](https://user-images.githubusercontent.com/43524744/76901233-39e31d00-6871-11ea-8bf9-39805fce002f.png)

![image](https://user-images.githubusercontent.com/43524744/76901259-45cedf00-6871-11ea-9907-e5fb31cbf280.png)

We started by using user_id = 1 and since our own user has user_id = 12 - we are going through 1-12.
In total it gives us 6 user credentials

* eweuhtandingan:skuyatuh
* aingmaung:qwerty!!!
* sundatea:indONEsia
* sedihaingmah:cedihhihihi
* alice:4lic3
* abdikasepak:dorrrrr

<br>

### File System Enumeration - Find the first Flag

After exploiting IDOR, we can try connecting to SSH using the gathered credentials. We know from the Nmap scan that port 22 is indeed open. Since the scenario of this CTF involves Bob and Alice and we gathered credentials for an user called Alice - we start by that user.

![image](https://user-images.githubusercontent.com/43524744/76902360-369c6100-6872-11ea-92bb-e7cd79e3bb5a.png)

As expected, we are now logged in as Alice.
By showing the content of the home folder, we find a hidden folder called _.my_secret_.

![image](https://user-images.githubusercontent.com/43524744/76902423-57fd4d00-6872-11ea-96cb-f30bee717ec8.png)

Going into the folder, we find the first flag and a secret message/note. The message/note is not really useful but just a part of the scenario.

![image](https://user-images.githubusercontent.com/43524744/76902456-6a778680-6872-11ea-9cfc-9d1fa0591067.png)

![image](https://user-images.githubusercontent.com/43524744/76902511-867b2800-6872-11ea-870d-de3c26ff9899.png)

<br>

### Attack and Exploit - Privilege Escalation

Now that we found the first flag, we need to find the second and last flag. This is properly done through privilege escalation to root. We start by trying a simple approach - listing the commands which the user, Alice, can run as root.

![image](https://user-images.githubusercontent.com/43524744/76902695-ed004600-6872-11ea-9ae6-ae45d78305b2.png)

We can now see that Alice can run _/usr/bin/php_ as root - meaning we should be able to run php commands/scripts as root. First let us try to see if we can run a simple command both as user and as root.

![image](https://user-images.githubusercontent.com/43524744/76902777-1b7e2100-6873-11ea-85ab-2be11fe4db96.png)

This confirms that we now can run arbitrary commands as root.

<br>

### File System Enumeration - Find the Last Flag

Now let us try to list the content of the root's folder (just a lucky guess). We can see that there is a interesting file called _flag2.txt_.

![image](https://user-images.githubusercontent.com/43524744/76902966-6d26ab80-6873-11ea-9910-28c508c47b56.png)

By displaying the content of the file, we see that we now got the second and last flag and successfully completed the CTF.

![image](https://user-images.githubusercontent.com/43524744/76902982-76b01380-6873-11ea-8b07-22b335063782.png)
