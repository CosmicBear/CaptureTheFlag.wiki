## Machine

The machine can be found at [VulnHub](https://www.vulnhub.com/entry/ha-joker,379/)

**Pwned** - flags can be found in [flags.txt](https://github.com/CosmicBear/CaptureTheFlag/blob/master/Machines/HA-Joker/flags.txt)

### Phases

[Information Gathering - Initial Scans]()  
[Web Application Content Enumeration - Manual Browsing]()  
[SSH Enumeration - Guessing Possible Username]()  
[Attack and Exploit - Password Cracking]()  
[Web Application Content Enumeration - CMS/Joomla]()  
[Vulnerability Identification - Default Credentials]()  
[Attack and Exploit - Local File Inclusion (LFI)]()  
[File System Enumeration - Locate Useful Information]()  
[Vulnerability Identification - 'lxd' Privilege Escalation]()  
[Attack and Exploit - Privilege Escalation]()  
[File System Enumeration - Find the Last Flag]()

## Let the hacking begin

> "Be sure you positively identify your target before you pull the trigger." - Tom Flynn <br><br>
The first step is as always to identify your target. Use your favourite tool/method like ping sweep, netdiscover or any other tool.

<br>

### Information Gathering - Initial Scans

As always, starting with a Nmap scan and outputting the result to a file for quick review later. Note that we have made an entry (joker.local) in the local hosts file referring to the target machine.

![image](https://user-images.githubusercontent.com/43524744/78705144-07aa6580-78db-11ea-81ec-967ad2d84977.png)

```
PORT     STATE SERVICE VERSION
22/tcp   open  ssh     OpenSSH 7.6p1 Ubuntu 4ubuntu0.3 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   2048 ad:20:1f:f4:33:1b:00:70:b3:85:cb:87:00:c4:f4:f7 (RSA)
|   256 1b:f9:a8:ec:fd:35:ec:fb:04:d5:ee:2a:a1:7a:4f:78 (ECDSA)
|_  256 dc:d7:dd:6e:f6:71:1f:8c:2c:2c:a1:34:6d:29:99:20 (ED25519)
80/tcp   open  http    Apache httpd 2.4.29 ((Ubuntu))
|_http-server-header: Apache/2.4.29 (Ubuntu)
|_http-title: HA: Joker
8080/tcp open  http    Apache httpd 2.4.29
| http-auth: 
| HTTP/1.1 401 Unauthorized\x0D
|_  Basic realm=Please enter the password.
|_http-server-header: Apache/2.4.29 (Ubuntu)
|_http-title: 401 Unauthorized
MAC Address: 00:0C:29:50:7C:98 (VMware)
Device type: general purpose
Running: Linux 3.X|4.X
OS CPE: cpe:/o:linux:linux_kernel:3 cpe:/o:linux:linux_kernel:4
OS details: Linux 3.2 - 4.9
Network Distance: 1 hop
Service Info: Host: localhost; OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

When discovering port 80 is open, we can run a Nikto scan to hopefully get some useful information.

![image](https://user-images.githubusercontent.com/43524744/78705231-2f013280-78db-11ea-82fd-a34845701975.png)

```
 Target Host: joker.local
+ Target Port: 80
+ GET The anti-clickjacking X-Frame-Options header is not present.
+ GET The X-XSS-Protection header is not defined. This header can hint to the user agent to protect against some forms of XSS
+ GET The X-Content-Type-Options header is not set. This could allow the user agent to render the content of the site in a different fashion to the MIME type
+ GET Server may leak inodes via ETags, header found with file /, inode: 1742, size: 5947314152e73, mtime: gzip
+ HEAD Apache/2.4.29 appears to be outdated (current is at least Apache/2.4.37). Apache 2.2.34 is the EOL for the 2.x branch.
+ OPTIONS Allowed HTTP Methods: GET, POST, OPTIONS, HEAD 
+ GET /phpinfo.php: Output from the phpinfo() function was found.
+ OSVDB-3268: GET /css/: Directory indexing found.
+ OSVDB-3092: GET /css/: This might be interesting...
+ OSVDB-3268: GET /img/: Directory indexing found.
+ OSVDB-3092: GET /img/: This might be interesting...
+ OSVDB-3233: GET /phpinfo.php: PHP is installed, and a test script which runs phpinfo() was found. This gives a lot of system information.
+ OSVDB-3233: GET /icons/README: Apache default file found.
```

<br>

### Web Application Content Enumeration - Manual Browsing

Nothing interesting on the landing page. Neither in the source code.

![image](https://user-images.githubusercontent.com/43524744/78705426-74256480-78db-11ea-8b1a-73d6ae2af075.png)

From the Nmap scan, we can see that port 8080 is open. Navigation to that just prompt us to login but we have no credentials.

<br>

### SSH Enumeration - Guessing Possible Username

From the Nmap scan, we know that SSH is open on port 22. We do not have any usernames yet but let us guess based on the scenario of the CTF. First, let us try to connect with the username _joker_.

![image](https://user-images.githubusercontent.com/43524744/78705820-0fb6d500-78dc-11ea-9806-2bd0fcdc4f9b.png)

We can confirm that there indeed is an user called _joker_ but we still do not know the password. 

<br>

### Attack and Exploit - Password Cracking

Now going back to port 8080, we can try crack the password based on the obtained username _joker_. However, we do not know if the user exist in this context.

To construct our Hydra Basic Authentication (popup auth) command, we need some information.
First, we need to open Developer Tool on the Network tap (using Firefox - names may be different in other browsers).

![image](https://user-images.githubusercontent.com/43524744/78706375-f5312b80-78dc-11ea-84f0-2b6bd22eb854.png)

Then we put in some arbitrary characters in the login box and click “OK" to make a request.

![image](https://user-images.githubusercontent.com/43524744/78706433-0d08af80-78dd-11ea-9189-e5f4b1c258d9.png)

We see the information we need: _401 GET /_

![image](https://user-images.githubusercontent.com/43524744/78706494-2d386e80-78dd-11ea-9b2c-85a4b3d6fdff.png)

Now we construct the Hydra command and run it.

![image](https://user-images.githubusercontent.com/43524744/78706526-39bcc700-78dd-11ea-83f4-eb4eb1e655b9.png)

And we found the password.

<br>

### Web Application Content Enumeration - CMS/Joomla

Using the obtained credentials, we can now login and then discover a CMS site running Joomla.

![image](https://user-images.githubusercontent.com/43524744/78706754-961fe680-78dd-11ea-9d5c-87114621a468.png)

<br>

### Vulnerability Identification - Default Credentials

After searching on Google, we find that Joomla has an administrator panel at _/administrator_ and the default credentials is _joomla:joomla_. Let us give it a try.

![image](https://user-images.githubusercontent.com/43524744/78707143-36760b00-78de-11ea-87b9-019c81b4585b.png)

And we are in.

![image](https://user-images.githubusercontent.com/43524744/78707181-468dea80-78de-11ea-844b-ce4d4a7d1585.png)

<br>

### Attack and Exploit - Local File Inclusion (LFI)

After getting access to Joomla Admin, we want to leverage the access to getting a foothold into the target.
Let us see if we can exploit LFI to upload a php script or code and execute it to get a reverse shell.
First, let us go to _Extensions_ → _Templates_ and then select _Beez3_.

![image](https://user-images.githubusercontent.com/43524744/78707683-f19ea400-78de-11ea-83e6-e14b4d510769.png)

Then select one of the php files. We are selecting error.php.

![image](https://user-images.githubusercontent.com/43524744/78707742-03804700-78df-11ea-9d5e-2a736649abd6.png)

Now we generate the exploit with the (staged) payload using Msfvenom and copy the php output code.

![image](https://user-images.githubusercontent.com/43524744/78707813-1dba2500-78df-11ea-9a6c-5defad87d3e9.png)

Then paste it in (and overwrite) the existing code in error.php and save it.

![image](https://user-images.githubusercontent.com/43524744/78707928-4d692d00-78df-11ea-90f1-fe94ae07c589.png)

Now setting up our listener in Metasploit.

![image](https://user-images.githubusercontent.com/43524744/78707963-5eb23980-78df-11ea-9e26-ac8288b6fcbf.png)

And then navigate to the error.php page to execute it exploit.

![image](https://user-images.githubusercontent.com/43524744/78707998-6b369200-78df-11ea-98b3-1e99c5200390.png)

![image](https://user-images.githubusercontent.com/43524744/78708024-75589080-78df-11ea-95e7-665a4b1db2f8.png)

And baam - we got a foothold into the target.

<br>

### File System Enumeration - Locate Useful Information

Enumerating the files and folders, we discover a _secret.txt_ located in _/var/www/html_ (we should be able to discover this file with Dirbuster or Dirb aswell).

![image](https://user-images.githubusercontent.com/43524744/78708225-cbc5cf00-78df-11ea-8e4b-55fc38fc19a1.png)

It does not seem to be holding useful information - just a part of the CTF scenario.

<br>

### Vulnerability Identification - 'lxd' Privilege Escalation

After getting the foothold into the target, we drop into a shell and enumerate the target system using the commands _"lsb_release -a"_ and _"uname -a"_.

![image](https://user-images.githubusercontent.com/43524744/78708541-4989da80-78e0-11ea-8dd1-01935b2df5cc.png)

![image](https://user-images.githubusercontent.com/43524744/78708550-4ee72500-78e0-11ea-9e25-c1d0b0e77e67.png)

Then we fire up Searchsploit to look for privilege escalation exploits.

![image](https://user-images.githubusercontent.com/43524744/78708657-7b02a600-78e0-11ea-9e62-0049aad9e755.png)

We find the exploit at _exploit-db.com_ and find some instructions how to reproduce it.

![image](https://user-images.githubusercontent.com/43524744/78708756-9c639200-78e0-11ea-84da-c8d7a8020986.png)

<br>

### Attack and Exploit - Privilege Escalation

To exploit the 'lxd' privilege escalation vulnerability, we start by downloading _build-alpine_.

![image](https://user-images.githubusercontent.com/43524744/78709151-34617b80-78e1-11ea-8353-f798cc5f071b.png)

Then we change permissions on the file to allow execution and then execute it as root.

![image](https://user-images.githubusercontent.com/43524744/78709224-51964a00-78e1-11ea-8836-09aaf40c056f.png)

Now we need to upload both the exploit and the alpine.tar.gz file to the target using our Meterpreter session.

![image](https://user-images.githubusercontent.com/43524744/78709337-7a1e4400-78e1-11ea-9005-a59d91576bb9.png)

We just need to change permissions on the exploit file again to allow execution.

![image](https://user-images.githubusercontent.com/43524744/78709425-a3d76b00-78e1-11ea-87ed-08204e815887.png)

Then we execute the exploit.

![image](https://user-images.githubusercontent.com/43524744/78709534-cd909200-78e1-11ea-833e-e7ef8d1e55f3.png)

and now we are root.

<br>

### File System Enumeration - Find the Last Flag

Now we just need to find the flag. Going to _/mnt/root_.

![image](https://user-images.githubusercontent.com/43524744/78709626-f57ff580-78e1-11ea-8a5e-12ec4c4559ca.png)

And read the file.

![image](https://user-images.githubusercontent.com/43524744/78709673-0cbee300-78e2-11ea-8b06-9109edde2e06.png)

We successfully completed the CTF.