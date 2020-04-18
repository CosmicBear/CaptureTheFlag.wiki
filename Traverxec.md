## Machine

The machine can be found at [HackTheBox](https://www.hackthebox.eu)

![image](https://user-images.githubusercontent.com/43524744/78947086-b8c02400-7ac4-11ea-9aee-7b8d4e937374.png)

**Pwned** - flags can be found in [flags.txt](https://github.com/CosmicBear/CaptureTheFlag/blob/master/Machines/Traverxec/flags.txt)

### Phases

[Information Gathering - Initial Scans]()  
[Web Application Content Enumeration - Manual Browsing]()  
[Vulnerability Identification - Nostromo]()  
[Attack and Exploit - Remote Code Execution]()  
[File System Enumeration - Find Useful Information]()  
[Attack and Exploit - Password Cracking]()  
[File System Enumeration - Find the Protected Area]()  
[Attack and Exploit - Password Cracking]()  
[File System Enumeration - Find User Flag]()  
[Attack and Exploit - Privilege Escalation and Find Root Flag]()

## Let the hacking begin

> "Be sure you positively identify your target before you pull the trigger." - Tom Flynn <br><br>
The first step is as always to identify your target. Use your favourite tool/method like ping sweep, netdiscover or any other tool.

<br>

### Information Gathering - Initial Scans

As always, starting with a Nmap scan and outputting the result to a file for quick review later. Note that we have made an entry (traver.local) in the local hosts file referring to the target machine.

![image](https://user-images.githubusercontent.com/43524744/79631240-dd03ac80-8125-11ea-89fb-4110a5b557d3.png)

```
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 7.9p1 Debian 10+deb10u1 (protocol 2.0)
| ssh-hostkey: 
|   2048 aa:99:a8:16:68:cd:41:cc:f9:6c:84:01:c7:59:09:5c (RSA)
|   256 93:dd:1a:23:ee:d7:1f:08:6b:58:47:09:73:a3:88:cc (ECDSA)
|_  256 9d:d6:62:1e:7a:fb:8f:56:92:e6:37:f1:10:db:9b:ce (ED25519)
80/tcp open  http    nostromo 1.9.6
|_http-server-header: nostromo 1.9.6
|_http-title: TRAVERXEC
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
Aggressive OS guesses: Linux 3.10 - 4.11 (92%), Linux 3.18 (92%), Linux 3.2 - 4.9 (92%), Crestron XPanel control system (90%), Linux 3.16 (89%), ASUS RT-N56U WAP (Linux 3.4) (87%), Linux 3.1 (87%), Linux 3.2 (87%), HP P2000 G3 NAS device (87%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (87%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 2 hops
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

<br>

### Web Application Content Enumeration - Manual Browsing

We start by taking a look at the landing page. Nothing interesting.

![image](https://user-images.githubusercontent.com/43524744/79631286-3e2b8000-8126-11ea-8a45-338f373a9d2e.png)

<br>

### Vulnerability Identification - Nostromo

From the Nmap scan, we know that port 80 is running _nostromo 1.9.6_. After researching we found a vulnerability, [CVE-2019-16278](https://www.exploit-db.com/exploits/47837) we hopefully can use. Metasploit has a [module](https://www.rapid7.com/db/modules/exploit/multi/http/nostromo_code_exec) we can use.

![image](https://user-images.githubusercontent.com/43524744/79631384-15f05100-8127-11ea-84b1-be428a21db6b.png)

<br>

### Attack and Exploit - Remote Code Execution

We fire up Metasploit, select the module, configure and run it.

![image](https://user-images.githubusercontent.com/43524744/79631441-6e275300-8127-11ea-9ffc-51af5eeb95e8.png)

![image](https://user-images.githubusercontent.com/43524744/79631443-8303e680-8127-11ea-9aae-1b5419b3ac6d.png)

And baam - we got a foothold into the target.

<br>

### File System Enumeration - Find Useful Information

After digging around, we found an username and a password hash.

![image](https://user-images.githubusercontent.com/43524744/79631572-3240bd80-8128-11ea-827d-af1aad6523a5.png)

<br>

### Attack and Exploit - Password Cracking

First we need to identify the hash type using _hash-identifier_.

![image](https://user-images.githubusercontent.com/43524744/79631610-716f0e80-8128-11ea-9632-e14b6bb83a87.png)

We see that it is a MD5(UNIX).

Next we create a file hash.txt with the hash in it and start building our netcat command.

![image](https://user-images.githubusercontent.com/43524744/79631650-c27f0280-8128-11ea-9d4d-234a044425d6.png)

Looking through the possible configurations we found the correct hash type.

![image](https://user-images.githubusercontent.com/43524744/79631678-ed695680-8128-11ea-9ff7-6a5068ff7e9f.png)

We then run netcat.

![image](https://user-images.githubusercontent.com/43524744/79631707-fa864580-8128-11ea-929b-3c101e0cbc34.png)

After some time, we retrieve the password.

![image](https://user-images.githubusercontent.com/43524744/79631802-29042080-8129-11ea-9b93-d5fb2527f98c.png)

<br>

### File System Enumeration - Find the Protected Area

From the nostromo manual, we learn that there is an area accessible.

![image](https://user-images.githubusercontent.com/43524744/79631888-edb62180-8129-11ea-9795-8141b5c88b29.png)

Let us take a look at the configuration file.

![image](https://user-images.githubusercontent.com/43524744/79631913-0d4d4a00-812a-11ea-953d-1015a3ea7ae6.png)

We see that should be named _public_www_. Let us find it.

![image](https://user-images.githubusercontent.com/43524744/79631947-3a99f800-812a-11ea-8d2e-fffbf99b6398.png)

We found an interesting file, _backup-ssh-identify-files.tgz_. Let us copy it to the _/tmp_ folder where we have r/w access.

![image](https://user-images.githubusercontent.com/43524744/79631965-53a2a900-812a-11ea-9018-fd4221531b6c.png)

Now unpack it and take a look what is inside.

![image](https://user-images.githubusercontent.com/43524744/79632019-9d8b8f00-812a-11ea-96d5-9917811ff5be.png)

![image](https://user-images.githubusercontent.com/43524744/79632028-b2682280-812a-11ea-9456-589550e75549.png)

![image](https://user-images.githubusercontent.com/43524744/79632034-ba27c700-812a-11ea-89d3-e2b6c61f54cd.png)

We found david's private SSH key.

<br>

### Attack and Exploit - Password Cracking

To use david's private SSH key, we need to crack the password protecting it. First we use the tool _ssh2john.py_

![image](https://user-images.githubusercontent.com/43524744/79632100-1db1f480-812b-11ea-9214-d3009cd9decc.png)

And then _John the Ripper_ to crack it.

![image](https://user-images.githubusercontent.com/43524744/79632111-3a4e2c80-812b-11ea-9826-380461e880d3.png)

<br>

### File System Enumeration - Find User Flag

So now we can use get obtained information to login through SSH.  
SSH in as david with the private key, enter the password to the file = _hunter_ and then david's password = _Nowonly4me_

![image](https://user-images.githubusercontent.com/43524744/79632180-b183c080-812b-11ea-8198-208dd57a481b.png)

![image](https://user-images.githubusercontent.com/43524744/79632233-193a0b80-812c-11ea-987d-26c7b3f7bbbb.png)

And we are in and find the user flag.

<br>

### Attack and Exploit - Privilege Escalation and Find Root Flag

Looking in the _bin_ folder, we found an interesting script.

![image](https://user-images.githubusercontent.com/43524744/79632439-23a8d500-812d-11ea-91b5-3fcccfd5fdc3.png)

So we can run _journalctl_ as root. Let us take a look at how to use [journalctl](https://gtfobins.github.io/gtfobins/journalctl/) to escalate privileges.  

![image](https://user-images.githubusercontent.com/43524744/79632520-d6793300-812d-11ea-9ef4-1d4ad7e669e6.png)

Let us do it.  
First write and execute the command - and then hit !  
Now you can execute commands as root - either execute /bin/bash - or just read the flag.

![image](https://user-images.githubusercontent.com/43524744/79632531-e4c74f00-812d-11ea-9a29-dc795e588127.png)

And then we finished the box.
