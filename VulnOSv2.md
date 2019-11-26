## Machine

The machine can be found at [VulnHub](https://www.vulnhub.com/entry/vulnos-2,147/)

**Pwned** - flag can be found in [flags.txt](https://github.com/CosmicBear/CaptureTheFlag/blob/master/Machines/VulnOSv2/flags.txt)

### Phases

[Information Gathering - Initial Scans](https://github.com/CosmicBear/CaptureTheFlag/wiki/VulnOSv2/_edit#information-gathering---initial-scans)  
[Web Application Content Enumeration - Manual Browsing](https://github.com/CosmicBear/CaptureTheFlag/wiki/VulnOSv2/_edit#web-application-content-enumeration---manual-browsing)  
[Vulnerability Identification - OpenDocMan](https://github.com/CosmicBear/CaptureTheFlag/wiki/VulnOSv2/_edit#vulnerability-identification---opendocman)  
[Attack and Exploit - SQL Injection (SQLI) and Database Enumeration](https://github.com/CosmicBear/CaptureTheFlag/wiki/VulnOSv2/_edit#attack-and-exploit---sql-injection-sqli-and-database-enumeration)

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