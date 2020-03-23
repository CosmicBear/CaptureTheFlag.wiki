## Machine

The machine can be found at [VulnHub](https://www.vulnhub.com/entry/derpnstink-1,221/)

**Pwned** - flags can be found in [flags.txt](https://github.com/CosmicBear/CaptureTheFlag/blob/master/Machines/DerpNStink-1/flags.txt)

### Phases

[Information Gathering - Initial Scans]()  
[Web Application Content Enumeration - Manual Browsing]()  
[Web Application Content Enumeration - Password Guessing and Wordpress Admin]()  
[Attack and Exploit - Local File Inclusion (LFI)]()  
[File System Enumeration - Locate Useful Credrentials]()  
[Attack and Exploit - Privilege Escalation]()  
[Web Application Content Enumeration - Wordpress Unclestinky]()  
[Attack and Exploit - Crack Password Hash]()  
[File System Enumeration - FTP]()  
[File System Enumeration - Find the Next Piece]()  
[File System Enumeration - Analyse Pcap File]()  
[Attack and Exploit - Privilege Escalation]()  
[File System Enumeration - Find the Last Flag]()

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

<br>

### Attack and Exploit - Local File Inclusion (LFI)

Now that we found a vulnerability, let us exploit it to get a reverse meterpreter shell. Starting by generating the payload as a .php file using msfvenom.

![image](https://user-images.githubusercontent.com/43524744/77345581-333e2500-6d0b-11ea-9f1d-169f1740857e.png)

Next, setting up the listener in Metasploit.

![image](https://user-images.githubusercontent.com/43524744/77345819-8d3eea80-6d0b-11ea-8b74-c2c3f2b68ed7.png)

Now upload the generated payload to the slideshow.

![image](https://user-images.githubusercontent.com/43524744/77345884-a2b41480-6d0b-11ea-84e5-be12a8ad022c.png)

Lastly, navigate to the uploaded file and trigger the exploit

![image](https://user-images.githubusercontent.com/43524744/77345956-c8411e00-6d0b-11ea-9735-047614cc42d1.png)

and now we have a foothold into the target machine.

![image](https://user-images.githubusercontent.com/43524744/77345976-cecf9580-6d0b-11ea-82ed-608994a03e5f.png)

<br>

### File System Enumeration - Locate Useful Credrentials

After getting foothold into the target machine, we start investigating the files and folders on the system.
Because we know the website is running Wordpress, we will start by looking for the wp-config.php file to get the connection credentials to the underlying database.

![image](https://user-images.githubusercontent.com/43524744/77346388-8d8bb580-6d0c-11ea-8974-09800f0d0369.png)

![image](https://user-images.githubusercontent.com/43524744/77346405-93819680-6d0c-11ea-98fc-8f4f09300aa8.png)

We now have the credentials to login to the mysql database.

<br>

### Attack and Exploit - Privilege Escalation

Now dropping into a shell from the Meterpreter session and connect to the database using the collected credentials. First we need to see which tables exists

![image](https://user-images.githubusercontent.com/43524744/77346892-54a01080-6d0d-11ea-8c88-ef0abc37f9c0.png)

and then show the content of the wp_users table.

![image](https://user-images.githubusercontent.com/43524744/77347233-e6a81900-6d0d-11ea-8425-d8eefbcb8a63.png)

After spending some time on cracking unclestinky's password without success, we just update his password to the admin's password we already know.

![image](https://user-images.githubusercontent.com/43524744/77347438-3ab2fd80-6d0e-11ea-9c53-7538b0151139.png)

and then confirm the password hashes are identical.

![image](https://user-images.githubusercontent.com/43524744/77347449-41da0b80-6d0e-11ea-9539-fe2b63974f5e.png)

<br>

### Web Application Content Enumeration - Wordpress Unclestinky

After updating unclestinky's password, we use it on the Wordpress login page and we get access as unclestinky.

![image](https://user-images.githubusercontent.com/43524744/77347781-bf9e1700-6d0e-11ea-86a6-16785b74f717.png)

We immediately spot the second flag in the Drafts section

![image](https://user-images.githubusercontent.com/43524744/77347820-cdec3300-6d0e-11ea-96a7-0664f0924103.png)

We take a look around but there is nothing interesting.

<br>

### Attack and Exploit - Crack Password Hash

Going into the mysql database again. This time not wordpress but let us see which other databases there are.

![image](https://user-images.githubusercontent.com/43524744/77349065-d7769a80-6d10-11ea-85f9-c2b01a90a80a.png)

Let us choose mysql and see which tables is available.

![image](https://user-images.githubusercontent.com/43524744/77349125-ee1cf180-6d10-11ea-9583-8df14e008eeb.png)

Now show the content of the user table

![image](https://user-images.githubusercontent.com/43524744/77349199-0725a280-6d11-11ea-86d4-c190060db144.png)

We have found the password hash for unclestinky. Let us crack it. Going to crackstation.net.

![image](https://user-images.githubusercontent.com/43524744/77349324-3dfbb880-6d11-11ea-92c2-e64c51feec2b.png)

It cracks the password for us.

<br>

### File System Enumeration - FTP

After cracking stinky's password, we know SSH is available on port 22, so we try connecting.

![image](https://user-images.githubusercontent.com/43524744/77349580-9b900500-6d11-11ea-99bc-76a964882ffd.png)

However, we cannot connect because we need a private key not a password.
After our SSH atempt failed, we also know that FTP is available on port 21. Let us try that instead.

![image](https://user-images.githubusercontent.com/43524744/77349747-df830a00-6d11-11ea-9e39-faf645f0071d.png)

![image](https://user-images.githubusercontent.com/43524744/77349783-ea3d9f00-6d11-11ea-984e-1e52627c5cc1.png)

and we are in. By just looking around, we locate a private SSH key in a text file. We need that.

![image](https://user-images.githubusercontent.com/43524744/77349877-10633f00-6d12-11ea-865b-b3370b390cbc.png)

<br>

### File System Enumeration - Find the Next Piece

After copying the SSH key on FTP, we can now create a file containing the private SSH key.

![image](https://user-images.githubusercontent.com/43524744/77350026-4c969f80-6d12-11ea-9347-a03169f261a2.png)

Then we need to change permissons on the file.

![image](https://user-images.githubusercontent.com/43524744/77350085-620bc980-6d12-11ea-80aa-cc06832d6d26.png)

Now we try connecting again but this time with the key instead of the password

![image](https://user-images.githubusercontent.com/43524744/77350170-7a7be400-6d12-11ea-8487-fc9651066b6c.png)

and _baam_ - we are in.
Now let us see if we can find some interesting information.

![image](https://user-images.githubusercontent.com/43524744/77350556-11e13700-6d13-11ea-852e-7253a0b5d723.png)

We find the third flag.

Going to the Documents folder, we find a .pcap file.

![image](https://user-images.githubusercontent.com/43524744/77350634-30dfc900-6d13-11ea-84cc-dbaccc0ea8eb.png)

<br>

### File System Enumeration - Analyse Pcap File

Let us analyse the pcap file we found on stinky's account using Wireshark.

On the FTP server, we also noticed an interesting text file containing messages about resetting a password and doing a packet capture.

![image](https://user-images.githubusercontent.com/43524744/77351423-1f4af100-6d14-11ea-8d7b-d87628ce58ad.png)

So based on the messages above, we want to look for http traffic (post requests) using the filter.

![image](https://user-images.githubusercontent.com/43524744/77351717-88caff80-6d14-11ea-8b3a-404f766ff406.png)

After looking at the different requests, we see this entry - a post request at /weblog/wp-login.php.
By following the tcp stream, we can analyse the content of the request further.

![image](https://user-images.githubusercontent.com/43524744/77351902-c6c82380-6d14-11ea-9392-d1b1b162f9f1.png)

Now we can see a login atempt with mrderp:derpderpderpderpderpderpderp. Now we got mrderp's password.

<br>

### Attack and Exploit - Privilege Escalation

After we retreived mrderp's password, we try connecting to SSH on port 22.

![image](https://user-images.githubusercontent.com/43524744/77352294-5b328600-6d15-11ea-9092-e97a21878969.png)

and now we are in. We are looking for flags but found none.
Then we want to escalate privileges to root. Let us see which commands mrderp can run as root.

![image](https://user-images.githubusercontent.com/43524744/77352439-92089c00-6d15-11ea-99f9-2922e567c632.png)

We can see that mrderp can execute a script starting with _derpy_ located in _/home/mrderp/binaries/_ as root. Let us create the folder and then the script called _derpy.sh_.

![image](https://user-images.githubusercontent.com/43524744/77352604-d09e5680-6d15-11ea-8bfe-51d0202615db.png)

![image](https://user-images.githubusercontent.com/43524744/77352753-0e02e400-6d16-11ea-91e4-77e3bd32ef05.png)

The script only contains _/bin/bash_. We need to make sure to change the permissions to allow execution

![image](https://user-images.githubusercontent.com/43524744/77352800-283cc200-6d16-11ea-80d3-1ce091b17b02.png)

and baam - now we are root.

<br>

### File System Enumeration - Find the Last Flag

Lastly, we need to find the fourth and last flag. Looking in the _/root/Desktop_ folder.

![image](https://user-images.githubusercontent.com/43524744/77353000-91243a00-6d16-11ea-9c12-79750c2d4c2a.png)

We found it and finished the CTF.
