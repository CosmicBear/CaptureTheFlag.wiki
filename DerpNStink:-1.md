## Machine

The machine can be found at [VulnHub](https://www.vulnhub.com/entry/derpnstink-1,221/)

**Pwned** - flags can be found in [flags.txt](https://github.com/CosmicBear/CaptureTheFlag/blob/master/Machines/DerpNStink-1/flags.txt)

### Phases

[Information Gathering - Initial Scans]()  
[Web Application Content Enumeration - Manual Browsing]()

## Let the hacking begin

> "Be sure you positively identify your target before you pull the trigger." - Tom Flynn <br><br>
The first step is as always to identify your target. Use your favourite tool/method like ping sweep, netdiscover or any other tool.

<br>

### Information Gathering - Initial Scans

As always, starting with a Nmap scan and outputting the result to a file for quick review later. Note that we have made an entry (derp.local) in the local hosts file referring to the target machine.

![image](https://user-images.githubusercontent.com/43524744/77336478-f0c21b80-6cfd-11ea-8dac-7a6b54942921.png)

```
PORT   STATE SERVICE VERSION
21/tcp open  ftp     vsftpd 3.0.2
22/tcp open  ssh     OpenSSH 6.6.1p1 Ubuntu 2ubuntu2.8 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   1024 12:4e:f8:6e:7b:6c:c6:d8:7c:d8:29:77:d1:0b:eb:72 (DSA)
|   2048 72:c5:1c:5f:81:7b:dd:1a:fb:2e:59:67:fe:a6:91:2f (RSA)
|   256 06:77:0f:4b:96:0a:3a:2c:3b:f0:8c:2b:57:b5:97:bc (ECDSA)
|_  256 28:e8:ed:7c:60:7f:19:6c:e3:24:79:31:ca:ab:5d:2d (ED25519)
80/tcp open  http    Apache httpd 2.4.7 ((Ubuntu))
| http-robots.txt: 2 disallowed entries 
|_/php/ /temporary/
|_http-server-header: Apache/2.4.7 (Ubuntu)
|_http-title: DeRPnStiNK
MAC Address: 00:0C:29:CE:22:54 (VMware)
Device type: general purpose
Running: Linux 3.X|4.X
OS CPE: cpe:/o:linux:linux_kernel:3 cpe:/o:linux:linux_kernel:4
OS details: Linux 3.2 - 4.9
Network Distance: 1 hop
Service Info: OSs: Unix, Linux; CPE: cpe:/o:linux:linux_kernel
```

When discovering port 80 is open, we can run a Nikto scan to hopefully get some useful information.

![image](https://user-images.githubusercontent.com/43524744/77336633-2f57d600-6cfe-11ea-9463-d86f2ee98402.png)

```
- Nikto v2.1.6/2.1.5
+ Target Host: derp.local
+ Target Port: 80
+ GET The anti-clickjacking X-Frame-Options header is not present.
+ GET The X-XSS-Protection header is not defined. This header can hint to the user agent to protect against some forms of XSS
+ GET The X-Content-Type-Options header is not set. This could allow the user agent to render the content of the site in a different fashion to the MIME type
+ GET Entry '/temporary/' in robots.txt returned a non-forbidden or redirect HTTP code (200)
+ GET "robots.txt" contains 2 entries which should be manually viewed.
+ GET Server may leak inodes via ETags, header found with file /, inode: 512, size: 55dcb6aaa2f50, mtime: gzip
+ HEAD Apache/2.4.7 appears to be outdated (current is at least Apache/2.4.37). Apache 2.2.34 is the EOL for the 2.x branch.
+ OPTIONS Allowed HTTP Methods: GET, HEAD, POST, OPTIONS 
+ GET Retrieved x-powered-by header: PHP/5.5.9-1ubuntu4.22
+ OSVDB-3233: GET /icons/README: Apache default file found.
```

Interesting - we see that the robots.txt file exists.

After the Nikto scan, we want to run a Dirbuster scan to do directory traversal and hopefully discover some useful files or directories.

![image](https://user-images.githubusercontent.com/43524744/77337221-fe2bd580-6cfe-11ea-9af6-87c38f2c6c0d.png)

```
http://derp.local:80
--------------------------------
Directories found during testing:

Dirs found with a 200 response:

/
/webnotes/
/weblog/wp-content/
/weblog/wp-content/themes/
/weblog/wp-content/plugins/

Dirs found with a 301 response:

/weblog/

--------------------------------
Files found during testing:

Files found with a 200 responce:

/webnotes/info.txt
/js/particles.min.js
/js/index.js
/weblog/index.php
/php/info.php
/weblog/wp-content/index.php
/weblog/wp-content/themes/index.php
/weblog/wp-login.php
/weblog/wp-content/plugins/index.php
/weblog/wp-includes/category.php
/weblog/wp-includes/feed.php
/weblog/wp-includes/user.php
/weblog/wp-includes/version.php
/weblog/wp-includes/post.php
/weblog/wp-includes/comment.php
/weblog/wp-includes/template.php
/weblog/wp-includes/date.php
/weblog/wp-includes/query.php
/weblog/wp-includes/taxonomy.php
/weblog/wp-includes/cache.php
/weblog/wp-includes/theme.php
/weblog/wp-includes/http.php
/weblog/wp-includes/meta.php
/weblog/wp-includes/widgets.php
/weblog/wp-includes/bookmark.php
/weblog/wp-includes/cron.php
/weblog/wp-includes/plugin.php
```

<br>

### Web Application Content Enumeration - Manual Browsing

Looking at the landing page - nothing interesting and no buttons, menus or anything else.

![image](https://user-images.githubusercontent.com/43524744/77337622-8316ef00-6cff-11ea-8001-3b7e79eb44a5.png)

Let us look at the source code.

![image](https://user-images.githubusercontent.com/43524744/77337694-9fb32700-6cff-11ea-9599-0447c2f4eb31.png)

After scrolling down the source code, we find the first flag.

From the Dirbuster scan, we see that we can go to /webnotes/.

![image](https://user-images.githubusercontent.com/43524744/77337833-d5f0a680-6cff-11ea-8086-6fe7369cffef.png)

A lot of text but it also reveals a username, stinky.

From the Dirbuster scan, we also see a directory /weblog/.

![image](https://user-images.githubusercontent.com/43524744/77337922-fd477380-6cff-11ea-9019-79da4ad52978.png)

Nothing interesting here either. By looking around, we can see it is a Wordpress site (it is also revealed in the Dirbuster scan by the way). Going to wp-login.php.

![image](https://user-images.githubusercontent.com/43524744/77338162-54e5df00-6d00-11ea-82a3-b752e062688d.png)

<br>

### Web Application Content Enumeration - Password Guessing and Wordpress Admin

Let us see what happens if we use some common default credentials. After some tries, we successfully login by using admin:admin.

![image](https://user-images.githubusercontent.com/43524744/77338392-b017d180-6d00-11ea-8034-13de1ba537d4.png)

In the Slideshow section, we can see the picture used in the slideshow element on the weblog page. Maybe it is vulnerable to Local File Inclusion (LFI).

![image](https://user-images.githubusercontent.com/43524744/77338499-d50c4480-6d00-11ea-92b2-d753b9e55d64.png)
