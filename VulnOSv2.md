## Machine

The machine can be found at [VulnHub](https://www.vulnhub.com/entry/vulnos-2,147/)

**Pwned** - flag can be found in [flags.txt](https://github.com/CosmicBear/CaptureTheFlag/blob/master/Machines/VulnOSv2/flags.txt)

### Phases

[Information Gathering - Initial Scans](https://github.com/CosmicBear/CaptureTheFlag/wiki/VulnOSv2/_edit#information-gathering---initial-scans)  
[Web Application Content Enumeration - Manual Browsing](https://github.com/CosmicBear/CaptureTheFlag/wiki/VulnOSv2/_edit#web-application-content-enumeration---manual-browsing)  
[Vulnerability Identification - OpenDocMan](https://github.com/CosmicBear/CaptureTheFlag/wiki/VulnOSv2/_edit#vulnerability-identification---opendocman)  
[Attack and Exploit - SQL Injection (SQLI) and Database Enumeration](https://github.com/CosmicBear/CaptureTheFlag/wiki/VulnOSv2/_edit#attack-and-exploit---sql-injection-sqli-and-database-enumeration)  
[Attack and Exploit - Crack Password Hash](https://github.com/CosmicBear/CaptureTheFlag/wiki/VulnOSv2/_edit#attack-and-exploit---crack-password-hash)  
[Attack and Exploit - Privilege Escalation](https://github.com/CosmicBear/CaptureTheFlag/wiki/VulnOSv2/_edit#attack-and-exploit---privilege-escalation)  
[File System Enumeration - Find the Flag](https://github.com/CosmicBear/CaptureTheFlag/wiki/VulnOSv2/_edit#file-system-enumeration---find-the-flag)

## Let the hacking begin

> "Be sure you positively identify your target before you pull the trigger." - Tom Flynn <br><br>
The first step is as always to identify your target. Use your favourite tool/method like ping sweep, netdiscover or any other tool.

<br>

### Information Gathering - Initial Scans

As always, starting with a Nmap scan and outputting the result to a file for quick review later.

![image](https://user-images.githubusercontent.com/43524744/69673254-36494180-109a-11ea-9c03-2373bddff209.png)

```
PORT     STATE SERVICE VERSION
22/tcp   open  ssh     OpenSSH 6.6.1p1 Ubuntu 2ubuntu2.6 (Ubuntu Linux; protocol 2.0)
80/tcp   open  http    Apache httpd 2.4.7 ((Ubuntu))
6667/tcp open  irc     ngircd
MAC Address: 98:01:A7:9B:37:67 (Apple)
Device type: general purpose
Running: Linux 3.X|4.X
OS CPE: cpe:/o:linux:linux_kernel:3 cpe:/o:linux:linux_kernel:4
OS details: Linux 3.2 - 4.9
Network Distance: 1 hop
Service Info: Host: irc.example.net; OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

When discovering port 80 is open, we can run a Nikto scan to hopefully get some useful information.

![image](https://user-images.githubusercontent.com/43524744/69673274-3fd2a980-109a-11ea-838b-943abe1f00d7.png)

```
+ GET The anti-clickjacking X-Frame-Options header is not present.
+ GET The X-XSS-Protection header is not defined. This header can hint to the user agent to protect against some forms of XSS
+ GET The X-Content-Type-Options header is not set. This could allow the user agent to render the content of the site in a different fashion to the MIME type
+ HEAD Apache/2.4.7 appears to be outdated (current is at least Apache/2.4.37). Apache 2.2.34 is the EOL for the 2.x branch.
+ GET Server may leak inodes via ETags, header found with file /, inode: 3c9, size: 531f36393d540, mtime: gzip
+ OPTIONS Allowed HTTP Methods: GET, HEAD, POST, OPTIONS 
+ OSVDB-3233: GET /icons/README: Apache default file found.
```

<br>

### Web Application Content Enumeration - Manual Browsing

When dealing with a web app, it is always a good idea to enumerate it manually by browsing around - starting at the landing page just gives us a link to the actual website.

![image](https://user-images.githubusercontent.com/43524744/69673359-6690e000-109a-11ea-925a-4b23619ce665.png)

Now we just browsing around - nothing fishy.

![image](https://user-images.githubusercontent.com/43524744/69673403-83c5ae80-109a-11ea-964b-a6609345f7d5.png)

When getting to the Documentation page, we notice that it is blank. Usually that means - check the source code.

![image](https://user-images.githubusercontent.com/43524744/69673416-8f18da00-109a-11ea-9a94-5c3913832123.png)

We found credentials for a user named guest and a hint to a folder _/jabcd0cs/_. Let us login.

![image](https://user-images.githubusercontent.com/43524744/69673441-9c35c900-109a-11ea-8010-9d43eb0a1677.png)

After logging in, we see a list of some files and the logo of OpenDocMan.

<br>

### Vulnerability Identification - OpenDocMan

This logo of OpenDocMan we found might be interesting - both because of the way it was placed and the fact that is gave us the version of OpenDocMan. Therefore, we make a quick search for any known vulnerabilities using Searchsploit.

![image](https://user-images.githubusercontent.com/43524744/69674674-444c9180-109d-11ea-8c45-52ce05404846.png)

We see that there might be multiple vulnerabilities for this version. Let us take a closer look.

![image](https://user-images.githubusercontent.com/43524744/69674701-52021700-109d-11ea-9171-702c34f02027.png)

By reading the file, we can see that there should exist a SQL Injection (SQLI) vulnerability named CVE-2014-1945 as well as how we potentially can exploit it.

<br>

### Attack and Exploit - SQL Injection (SQLI) and Database Enumeration

Based on the potential vulnerability we found, we now try to exploit it and enumerate the database using sqlmap.

![image](https://user-images.githubusercontent.com/43524744/69674731-647c5080-109d-11ea-91c5-4c5db5c8adeb.png)

![image](https://user-images.githubusercontent.com/43524744/69674761-70681280-109d-11ea-9147-50aa789f873c.png)

Now that we got the database name, we can start enumeration further - first tables

![image](https://user-images.githubusercontent.com/43524744/69674792-81188880-109d-11ea-9bfb-db8e3d6eecfd.png)

![image](https://user-images.githubusercontent.com/43524744/69674806-8a095a00-109d-11ea-940f-4a8f431fb7e9.png)

and then columns

![image](https://user-images.githubusercontent.com/43524744/69674820-968db280-109d-11ea-9d81-3d74dcce1f16.png)

![image](https://user-images.githubusercontent.com/43524744/69674836-a0afb100-109d-11ea-9cc2-2a820b9bca53.png)

Now we can dump the data from the odm_user table

![image](https://user-images.githubusercontent.com/43524744/69674868-b0c79080-109d-11ea-9e72-2fca82395c77.png)

![image](https://user-images.githubusercontent.com/43524744/69674890-bb822580-109d-11ea-9962-5cd877a76a1b.png)

This gives us webmin's password. The password is hashed though, so we need to crack it.

<br>

### Attack and Exploit - Crack Password Hash

First we need to found out which type of hash we are dealing with. Therefore, we use the tool _hash-identifier_.

![image](https://user-images.githubusercontent.com/43524744/73989235-72740a80-4945-11ea-9220-72580e9594d7.png)

Now that we got the hash type we can start cracking the hash using any suitable tool - in this case an online tool.

![image](https://user-images.githubusercontent.com/43524744/73989329-ba932d00-4945-11ea-96fd-63d215b9dd88.png)

We now got the webmin's password in plain text.

<br>

### Attack and Exploit - Privilege Escalation

Using the obtained credentials, we can try to connect to SSH (we now that the service is open from the Nmap scan).

![image](https://user-images.githubusercontent.com/43524744/73989603-a69bfb00-4946-11ea-8a80-c4d0e02a1262.png)

Now we are in as webmin. Let us try to escalate to root. First we need to get some information about the system.

![image](https://user-images.githubusercontent.com/43524744/73989653-d2b77c00-4946-11ea-9149-365536fc5b68.png)

So now that we know the OS version, we can search for possible vulnerabilities and matching exploits.

![image](https://user-images.githubusercontent.com/43524744/73989705-fbd80c80-4946-11ea-9072-83bac4726e6f.png)

We found _37292.c overlayf's Local Privilege Escalation_ - exactly what we wanted. Now transfer the file from the attacker machine to the target through SSH using netcat.

![image](https://user-images.githubusercontent.com/43524744/73989790-540f0e80-4947-11ea-9855-ead7eddc7cd2.png)

![image](https://user-images.githubusercontent.com/43524744/73989808-5c674980-4947-11ea-8613-c5f176a21ead.png)

Now we need to compile the .c file to execute it.

![image](https://user-images.githubusercontent.com/43524744/73989829-72750a00-4947-11ea-8642-6b67850b37aa.png)

And it worked. Now we got root access.

<br>

### File System Enumeration - Find the Flag

Now that we got root access, we need to find the flag. A very common location for a flag is the home folder of the user - in this case root.

![image](https://user-images.githubusercontent.com/43524744/73989892-abad7a00-4947-11ea-83c9-55cbf76c1526.png)

Yup - we found the flag.
