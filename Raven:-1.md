## Machine

The machine can be found at [VulnHub](https://www.vulnhub.com/entry/raven-1,256/)

**Pwned** - flags can be found in [flags.txt](https://github.com/CosmicBear/CaptureTheFlag/blob/master/Machines/Raven-1/flags.txt)

### Phases

[Information Gathering - Initial Scans]()  
[Web Application Content Enumeration - Manual Browsing]()  
[Vulnerability Identification - Weak Password]()  
[File System Enumeration - Find the Second Flag and Locate Useful Credentials]()  
[Database Enumeration - Locate Useful Information]()  
[Attack and Exploit - Privilege Escalation]()  
[Web Application Content Enumeration - Wordpress Michael]()  
[Attack and Exploit - Crack Password Hash]()  
[Attack and Exploit - Privilege Escalation]()  
[File System Enumeration - Find the Last Flag]()

## Let the hacking begin

> "Be sure you positively identify your target before you pull the trigger." - Tom Flynn <br><br>
The first step is as always to identify your target. Use your favourite tool/method like ping sweep, netdiscover or any other tool.

<br>

### Information Gathering - Initial Scans

As always, starting with a Nmap scan and outputting the result to a file for quick review later. Note that we have made an entry (raven.local) in the local hosts file referring to the target machine.

![image](https://user-images.githubusercontent.com/43524744/78405689-032a3800-75cf-11ea-8b54-73eda8bd0aa7.png)

```
PORT    STATE SERVICE VERSION
22/tcp  open  ssh     OpenSSH 6.7p1 Debian 5+deb8u4 (protocol 2.0)
| ssh-hostkey: 
|   1024 26:81:c1:f3:5e:01:ef:93:49:3d:91:1e:ae:8b:3c:fc (DSA)
|   2048 31:58:01:19:4d:a2:80:a6:b9:0d:40:98:1c:97:aa:53 (RSA)
|   256 1f:77:31:19:de:b0:e1:6d:ca:77:07:76:84:d3:a9:a0 (ECDSA)
|_  256 0e:85:71:a8:a2:c3:08:69:9c:91:c0:3f:84:18:df:ae (ED25519)
80/tcp  open  http    Apache httpd 2.4.10 ((Debian))
|_http-server-header: Apache/2.4.10 (Debian)
|_http-title: Raven Security
111/tcp open  rpcbind 2-4 (RPC #100000)
| rpcinfo: 
|   program version    port/proto  service
|   100000  2,3,4        111/tcp   rpcbind
|   100000  2,3,4        111/udp   rpcbind
|   100000  3,4          111/tcp6  rpcbind
|   100000  3,4          111/udp6  rpcbind
|   100024  1          36224/udp   status
|   100024  1          41359/tcp6  status
|   100024  1          51718/tcp   status
|_  100024  1          52066/udp6  status
MAC Address: 00:0C:29:5B:33:33 (VMware)
Device type: general purpose
Running: Linux 3.X|4.X
OS CPE: cpe:/o:linux:linux_kernel:3 cpe:/o:linux:linux_kernel:4
OS details: Linux 3.2 - 4.9
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

When discovering port 80 is open, we can run a Nikto scan to hopefully get some useful information.

![image](https://user-images.githubusercontent.com/43524744/78405735-1fc67000-75cf-11ea-9610-7bc3d0274672.png)

```
+ Target Host: raven.local
+ Target Port: 80
+ GET The anti-clickjacking X-Frame-Options header is not present.
+ GET The X-XSS-Protection header is not defined. This header can hint to the user agent to protect against some forms of XSS
+ GET The X-Content-Type-Options header is not set. This could allow the user agent to render the content of the site in a different fashion to the MIME type
+ GET Server may leak inodes via ETags, header found with file /, inode: 41b3, size: 5734482bdcb00, mtime: gzip
+ HEAD Apache/2.4.10 appears to be outdated (current is at least Apache/2.4.37). Apache 2.2.34 is the EOL for the 2.x branch.
+ OPTIONS Allowed HTTP Methods: GET, HEAD, POST, OPTIONS 
+ OSVDB-3268: GET /css/: Directory indexing found.
+ OSVDB-3092: GET /css/: This might be interesting...
+ OSVDB-3268: GET /img/: Directory indexing found.
+ OSVDB-3092: GET /img/: This might be interesting...
+ OSVDB-3092: GET /manual/: Web server manual found.
+ OSVDB-3268: GET /manual/images/: Directory indexing found.
+ OSVDB-6694: GET /.DS_Store: Apache on Mac OSX will serve the .DS_Store file, which contains sensitive information. Configure Apache to ignore this file or upgrade to a newer version.
+ OSVDB-3233: GET /icons/README: Apache default file found.
```

After the Nikto scan, we want to run a Dirbuster scan to do directory traversal and hopefully discover some useful files or directories.

![image](https://user-images.githubusercontent.com/43524744/78405955-9a8f8b00-75cf-11ea-94a1-b0a9b3e657d0.png)

```
http://raven.local:80
--------------------------------
Directories found during testing:

Dirs found with a 200 response:

/
/img/
/img/blog/
/img/elements/
/img/pages/
/js/
/js/vendor/
/wordpress/
/wordpress/wp-content/
/css/
/css/bootstrap/
/wordpress/wp-content/themes/
/css/theme/
/wordpress/wp-content/plugins/
/wordpress/wp-includes/
/wordpress/wp-includes/images/
/wordpress/wp-includes/images/media/
/wordpress/wp-content/languages/

--------------------------------
Files found during testing:

Files found with a 200 responce:

/contact.php
/index.html
/about.html
/service.html
/team.html
/wordpress/wp-content/index.php
/wordpress/wp-content/themes/index.php
/wordpress/wp-login.php

Files found with a 301 responce:

/wordpress
/wordpress/index.php

Files found with a 500 responce:

/wordpress/wp-includes/rss.php
/wordpress/wp-includes/media.php
/wordpress/wp-includes/registration.php
```

After discovering that Wordpress is running on the target, we can run a WP Scan to hopefully get some useful information.

![image](https://user-images.githubusercontent.com/43524744/78406332-65d00380-75d0-11ea-94ee-25c76942f7b1.png)

```
Interesting Finding(s):

[32m[+][0m http://raven.local/wordpress/
 | Interesting Entry: Server: Apache/2.4.10 (Debian)
 | Found By: Headers (Passive Detection)
 | Confidence: 100%

[32m[+][0m WordPress theme in use: twentyseventeen
 | Location: http://raven.local/wordpress/wp-content/themes/twentyseventeen/
 | Last Updated: 2020-02-25T00:00:00.000Z
 | Readme: http://raven.local/wordpress/wp-content/themes/twentyseventeen/README.txt
 | [33m[!][0m The version is out of date, the latest version is 2.2
 | Style URL: http://raven.local/wordpress/wp-content/themes/twentyseventeen/style.css?ver=4.8.12
 | Style Name: Twenty Seventeen
 | Style URI: https://wordpress.org/themes/twentyseventeen/
 | Description: Twenty Seventeen brings your site to life with header video and immersive featured images. With a fo...
 | Author: the WordPress team
 | Author URI: https://wordpress.org/
 |
 | Found By: Css Style In Homepage (Passive Detection)
 |
 | Version: 1.3 (80% confidence)
 | Found By: Style (Passive Detection)
 |  - http://raven.local/wordpress/wp-content/themes/twentyseventeen/style.css?ver=4.8.12, Match: 'Version: 1.3'


[34m[i][0m User(s) Identified:

[32m[+][0m michael
 | Found By: Author Posts - Author Pattern (Passive Detection)
 | Confirmed By:
 |  Rss Generator (Passive Detection)
 |  Wp Json Api (Aggressive Detection)
 |   - http://raven.local/wordpress/index.php/wp-json/wp/v2/users/?per_page=100&page=1
 |  Author Id Brute Forcing - Author Pattern (Aggressive Detection)
 |  Login Error Messages (Aggressive Detection)

[32m[+][0m steven
 | Found By: Author Id Brute Forcing - Author Pattern (Aggressive Detection)
 | Confirmed By: Login Error Messages (Aggressive Detection)
```

So we identified two user, michael and steven.

<br>

### Web Application Content Enumeration - Manual Browsing

Going to the landing page

![image](https://user-images.githubusercontent.com/43524744/78406717-37065d00-75d1-11ea-9130-031058fab9c3.png)

Looking in the source code, we find the first flag

![image](https://user-images.githubusercontent.com/43524744/78406750-49809680-75d1-11ea-9b22-a7c8c49851fd.png)

The Dirbuster scan tells us that there is a /wordpress/ folder. Going to it

![image](https://user-images.githubusercontent.com/43524744/78406794-6321de00-75d1-11ea-8490-1ffbac9ba8a9.png)

Looking around but nothing interesting.

<br>

### Vulnerability Identification - Weak Password

From the WP scan, we got two usernames. We can try using those e.g. on SSH on port 22.  
Trying with Steven's account and some default passwords but no success. Next trying Michael's account. We successfully got in with _michael:michael_

![image](https://user-images.githubusercontent.com/43524744/78407283-6bc6e400-75d2-11ea-91df-41f54094bede.png)

<br>

### File System Enumeration - Find the Second Flag and Locate Useful Credentials

After getting access to Michael's account, we are looking in the _/var/www/_ folder. Here we find the second flag

![image](https://user-images.githubusercontent.com/43524744/78407549-1808ca80-75d3-11ea-81f8-999db4e7ee40.png)

Continuing, we are going to _/html/wordpress/_ and are looking in the _wp-config.php_ file to get the mysql connection credentials-

![image](https://user-images.githubusercontent.com/43524744/78407605-3a9ae380-75d3-11ea-8fec-812fb82c6e96.png)

<br>

### Database Enumeration - Locate Useful Information

After obtaining the credentials from the _wp-config.php_ file, we can now login to mysql.

![image](https://user-images.githubusercontent.com/43524744/78407917-e2181600-75d3-11ea-863a-4c0ef878e95d.png)

First, we need to see which databases are available.

![image](https://user-images.githubusercontent.com/43524744/78407951-f52ae600-75d3-11ea-93e6-8551777afdbf.png)

Going to the _wordpress_ database and then show the tables in that database.

![image](https://user-images.githubusercontent.com/43524744/78408006-1390e180-75d4-11ea-86f6-3bbfad3821bd.png)

Now selecting all the content from _wp_users_.

![image](https://user-images.githubusercontent.com/43524744/78408036-21466700-75d4-11ea-8253-8b7f56471c6d.png)

<br>

### Attack and Exploit - Privilege Escalation

After trying to decrypt the password hash found in the _wp_users_ table without success, we can tweak it a little by updating Michael's password to a password we already know.

Using Google we found a website where we can generate a Wordpress md5 password hash from a string. So let us use the password - _password_.

![image](https://user-images.githubusercontent.com/43524744/78408437-1fc96e80-75d5-11ea-90e9-a797eddf3ad4.png)

Now that we have our hashed password, we can update Michael's password in the database.

![image](https://user-images.githubusercontent.com/43524744/78408464-3374d500-75d5-11ea-823c-f5f1361278d8.png)

Verifying the SQL query worked.

![image](https://user-images.githubusercontent.com/43524744/78408492-48516880-75d5-11ea-8abe-4a9b11c636ef.png)

<br>

### Web Application Content Enumeration - Wordpress Michael

After we updated Michael's password, let us use it.

![image](https://user-images.githubusercontent.com/43524744/78408750-f1985e80-75d5-11ea-8c19-99570cafe3d8.png)

And we are in.

We immediately discover the third flag under the _Drafts_ section.

![image](https://user-images.githubusercontent.com/43524744/78408793-096fe280-75d6-11ea-9cd7-bba1d6f42d62.png)

<br>

### Attack and Exploit - Crack Password Hash

We was unable to crack Micheal's password but let us try to crack Steven's using John the Ripper.
First we need to create a text file with Steven's hashed password obtained in the _wp_users_ table.

![image](https://user-images.githubusercontent.com/43524744/78408961-75524b00-75d6-11ea-9f9a-84924aec3152.png)

Then we run John the Ripper.

![image](https://user-images.githubusercontent.com/43524744/78408987-8307d080-75d6-11ea-918d-8d205cb3f4f5.png)

After some time, we retrieved the password.

![image](https://user-images.githubusercontent.com/43524744/78408998-9155ec80-75d6-11ea-8a0b-1ba1fa0f4f1d.png)

<br>

### Attack and Exploit - Privilege Escalation

After cracking Steven's password, we try use it on SSH on port 22 and successfully got in.

![image](https://user-images.githubusercontent.com/43524744/78409124-e1cd4a00-75d6-11ea-89a5-85a7aa3487c5.png)

Now we want to escalate privileges to root. We do that by running the command _sudo -l_ to see if we can leverage something.

![image](https://user-images.githubusercontent.com/43524744/78409227-1e994100-75d7-11ea-8561-0dabe30d5cc7.png)

So we can run python as root. Let us run a command which makes us root.

![image](https://user-images.githubusercontent.com/43524744/78409287-3d97d300-75d7-11ea-9aad-eb241ec82989.png)

and baam - we are now root.

<br>

### File System Enumeration - Find the Last Flag

Let us locate the last flag.

![image](https://user-images.githubusercontent.com/43524744/78409306-54d6c080-75d7-11ea-8133-ccf501fc44ff.png)

We found it and finished the machine.
