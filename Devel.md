## Machine

The machine can be found at [HackTheBox](https://www.hackthebox.eu)

![image](https://user-images.githubusercontent.com/43524744/78537713-2c75de80-77f0-11ea-967e-ae9386b70e3a.png)

**Pwned** - flags can be found in [flags.txt](https://github.com/CosmicBear/CaptureTheFlag/blob/master/Machines/Devel/flags.txt)

### Phases

[Information Gathering - Initial Scans]()  
[Web Application Content Enumeration - Manual Browsing]()  
[FTP Enumeration - Anonymous Login]()  
[Vulnerability Identification - File Upload]()  
[Attack and Exploit - Local File Inclusion (LFI)]()  
[Vulnerability Identification - Privilege Escalation]()  
[Attack and Exploit - Privilege Escalation]()  
[File System Enumeration - Find User and Root Flag]()

## Let the hacking begin

> "Be sure you positively identify your target before you pull the trigger." - Tom Flynn <br><br>
The first step is as always to identify your target. Use your favourite tool/method like ping sweep, netdiscover or any other tool.

<br>

### Information Gathering - Initial Scans

As always, starting with a Nmap scan and outputting the result to a file for quick review later. Note that we have made an entry (devel.local) in the local hosts file referring to the target machine.

![image](https://user-images.githubusercontent.com/43524744/78716009-38df6180-78ec-11ea-93f2-0bc2ad97e7a3.png)

```
PORT   STATE SERVICE VERSION
21/tcp open  ftp     Microsoft ftpd
| ftp-anon: Anonymous FTP login allowed (FTP code 230)
| 03-18-17  02:06AM       <DIR>          aspnet_client
| 03-17-17  05:37PM                  689 iisstart.htm
|_03-17-17  05:37PM               184946 welcome.png
| ftp-syst: 
|_  SYST: Windows_NT
80/tcp open  http    Microsoft IIS httpd 7.5
| http-methods: 
|_  Potentially risky methods: TRACE
|_http-server-header: Microsoft-IIS/7.5
|_http-title: IIS7
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
Device type: general purpose|phone|specialized
Running (JUST GUESSING): Microsoft Windows 7|Vista|2008|Phone|8.1|2012 (91%)
OS CPE: cpe:/o:microsoft:windows_7 cpe:/o:microsoft:windows_vista::- cpe:/o:microsoft:windows_vista::sp1 cpe:/o:microsoft:windows_server_2008::sp1 cpe:/o:microsoft:windows_8 cpe:/o:microsoft:windows cpe:/o:microsoft:windows_8.1 cpe:/o:microsoft:windows_server_2012:r2
Aggressive OS guesses: Microsoft Windows 7 (91%), Microsoft Windows Vista SP0 or SP1, Windows Server 2008 SP1, or Windows 7 (91%), Microsoft Windows Server 2008 R2 (90%), Microsoft Windows Server 2008 R2 SP1 or Windows 8 (90%), Microsoft Windows 7 Professional or Windows 8 (90%), Microsoft Windows 7 SP1 or Windows Server 2008 SP2 or 2008 R2 SP1 (90%), Microsoft Windows Vista SP2 (90%), Microsoft Windows Vista SP2, Windows 7 SP1, or Windows Server 2008 (89%), Microsoft Windows 8.1 Update 1 (89%), Microsoft Windows Phone 7.5 or 8.0 (89%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 2 hops
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows
```

<br>

### Web Application Content Enumeration - Manual Browsing

Seems like the landing page is the default page IIS Default Website.

![image](https://user-images.githubusercontent.com/43524744/78716121-64fae280-78ec-11ea-9544-fe3ec4540e71.png)

<br>

### FTP Enumeration - Anonymous Login

From the Nmap scan, we know that anonymous login is possible with the name _anonymous_ and some arbitrary password.

![image](https://user-images.githubusercontent.com/43524744/78716502-fbc79f00-78ec-11ea-8c2c-218dd7379cca.png)

![image](https://user-images.githubusercontent.com/43524744/78716567-19950400-78ed-11ea-8934-fdcc9fe8a7eb.png)

Looks like we are in the the _wwwroot_ folder of the default website. 

<br>

### Vulnerability Identification - File Upload

Let us see if we can upload and execute files.

![image](https://user-images.githubusercontent.com/43524744/78716748-7b556e00-78ed-11ea-8715-aeeb880aa28f.png)

And then navigate to it.

![image](https://user-images.githubusercontent.com/43524744/78716762-80b2b880-78ed-11ea-98d8-11c5b3dbad93.png)

So now we know the target is vulnerable to Local File Inclusion (LFI).

<br>

### Attack and Exploit - Local File Inclusion (LFI)

To exploit LFI, we start by generating the exploit with payload using Msfvenom.

![image](https://user-images.githubusercontent.com/43524744/78716888-b657a180-78ed-11ea-8a2c-0b1ea8f1272d.png)

Then we upload the exploit using the anonymous FTP session.

![image](https://user-images.githubusercontent.com/43524744/78716972-d4bd9d00-78ed-11ea-8243-3b8c1604f9c9.png)

Now we are setting up our listener in Metasploit.

![image](https://user-images.githubusercontent.com/43524744/78717020-ebfc8a80-78ed-11ea-8d6f-6dcdd6ea8c89.png)

Then navigate to the exploit and execute it.

![image](https://user-images.githubusercontent.com/43524744/78717054-fcad0080-78ed-11ea-9f32-c316f3d9b2f1.png)

And baam - we got a foothold into the target.

![image](https://user-images.githubusercontent.com/43524744/78717079-09315900-78ee-11ea-80d7-ddaffac13a84.png)

<br>

### Vulnerability Identification - Privilege Escalation

After getting the Meterpreter session, we background it and use a post exploitation module, _post/multi/recon/local_exploit_suggester_. It will hopefully gives us some suggestions on vulnerabilities we can use.

![image](https://user-images.githubusercontent.com/43524744/78717276-5dd4d400-78ee-11ea-8bc4-bde061ce0402.png)

We find an interesting one, _exploit/windows/local/ms10_015_kitrap0d_.

<br>

### Attack and Exploit - Privilege Escalation

To exploit [MS10-015](https://www.exploit-db.com/exploits/11199), we load the module in Metasploit and configure it.  
So after having some trouble with the Meterpreter session, it needed to restart the session - therefore session id 2 instead of 1.

![image](https://user-images.githubusercontent.com/43524744/78718089-a640c180-78ef-11ea-8c5d-a85999ba7f40.png)

And baam - we are now NT AUTHORITY\SYSTEM.

<br>

### File System Enumeration - Find User and Root Flag

Since we are NT AUTHORITY\SYSTEM, we should be able to read both the user and root flag. Starting with the user flag.

![image](https://user-images.githubusercontent.com/43524744/78718245-ee5fe400-78ef-11ea-8f37-ae2a6c73ce1e.png)

![image](https://user-images.githubusercontent.com/43524744/78718253-f3bd2e80-78ef-11ea-9ebe-090c2f7cf715.png)

And then the root flag.

![image](https://user-images.githubusercontent.com/43524744/78718286-020b4a80-78f0-11ea-823b-bdfd5148b058.png)

And we finished the box.