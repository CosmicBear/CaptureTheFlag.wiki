## Machine

The machine can be found at [HackTheBox](https://www.hackthebox.eu)

![image](https://user-images.githubusercontent.com/43524744/78608414-266c1600-7861-11ea-88af-c297192ad639.png)

**Pwned** - flags can be found in [flags.txt](https://github.com/CosmicBear/CaptureTheFlag/blob/master/Machines/Blue/flags.txt)

### Phases

[Information Gathering - Initial Scans]()  
[SMB Enumeration - Shares]()  
[Vulnerability Identification - SMB]()  
[Attack and Exploit - Remote Code Execution]()  
[File System Enumeration - Find User and Root Flag]()

## Let the hacking begin

> "Be sure you positively identify your target before you pull the trigger." - Tom Flynn <br><br>
The first step is as always to identify your target. Use your favourite tool/method like ping sweep, netdiscover or any other tool.

<br>

### Information Gathering - Initial Scans

As always, starting with a Nmap scan and outputting the result to a file for quick review later. Note that we have made an entry (blue.local) in the local hosts file referring to the target machine.

![image](https://user-images.githubusercontent.com/43524744/79223281-00c5aa80-7e27-11ea-844a-0acc931d0f91.png)

```
PORT      STATE SERVICE      VERSION
135/tcp   open  msrpc        Microsoft Windows RPC
139/tcp   open  netbios-ssn  Microsoft Windows netbios-ssn
445/tcp   open  microsoft-ds Windows 7 Professional 7601 Service Pack 1 microsoft-ds (workgroup: WORKGROUP)
49152/tcp open  msrpc        Microsoft Windows RPC
49153/tcp open  msrpc        Microsoft Windows RPC
49154/tcp open  msrpc        Microsoft Windows RPC
49155/tcp open  msrpc        Microsoft Windows RPC
49156/tcp open  msrpc        Microsoft Windows RPC
49157/tcp open  msrpc        Microsoft Windows RPC
No exact OS matches for host (If you know what OS is running on it, see https://nmap.org/submit/ ).
TCP/IP fingerprint:
...

Network Distance: 2 hops
<br>

### Information Gathering - Initial Scans
Service Info: Host: HARIS-PC; OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
|_clock-skew: mean: -19m49s, deviation: 34m36s, median: 8s
| smb-os-discovery: 
|   OS: Windows 7 Professional 7601 Service Pack 1 (Windows 7 Professional 6.1)
|   OS CPE: cpe:/o:microsoft:windows_7::sp1:professional
|   Computer name: haris-PC
|   NetBIOS computer name: HARIS-PC\x00
|   Workgroup: WORKGROUP\x00
|_  System time: 2020-04-06T18:51:08+01:00
| smb-security-mode: 
|   account_used: guest
|   authentication_level: user
|   challenge_response: supported
|_  message_signing: disabled (dangerous, but default)
| smb2-security-mode: 
|   2.02: 
|_    Message signing enabled but not required
| smb2-time: 
|   date: 2020-04-06T17:51:05
|_  start_date: 2020-04-06T17:45:03
```


<br>

### SMB Enumeration - Shares

We know that SMB is running at port 139 and 445. Therefore, we want to take a look on which shares exists and then try to connect to the _Users_ share with blank password.

![image](https://user-images.githubusercontent.com/43524744/79223622-b09b1800-7e27-11ea-99fa-13d5742b28d8.png)

We have anonymous access to the _Users_ share.

<br>

### Vulnerability Identification - SMB

Now we run a Nmap vuln script to see if SMB on port 445 is vulnerable to EternalBlue [MS17-010](https://www.exploit-db.com/exploits/42315)

![image](https://user-images.githubusercontent.com/43524744/79224080-872ebc00-7e28-11ea-95ec-366be2c7e76f.png)

And we can see that the target is most likely vulnerable.  
We can, however, also use a Metasploit auxiliary module to check.

![image](https://user-images.githubusercontent.com/43524744/79224224-b9d8b480-7e28-11ea-8517-6a0982b15895.png)

<br>

### Attack and Exploit - Remote Code Execution

We can use a Metasploit module to exploit EternalBlue which can be found at [rapid7](https://www.rapid7.com/db/modules/exploit/windows/smb/ms17_010_eternalblue).  
Now we need to setup the exploit and run it.

![image](https://user-images.githubusercontent.com/43524744/79224500-2bb0fe00-7e29-11ea-86b5-defa5de669dc.png)

![image](https://user-images.githubusercontent.com/43524744/79224639-73d02080-7e29-11ea-9d6c-082129dc7219.png)

And baam - we got a foothold into the target even as NT AUTHORITY\SYSTEM.

<br>

### File System Enumeration - Find User and Root Flag

Now we need to find the user and root flag. Starting with the user flag.

![image](https://user-images.githubusercontent.com/43524744/79224856-d32e3080-7e29-11ea-9e5e-2fad7a646a52.png)

And then the root flag.

![image](https://user-images.githubusercontent.com/43524744/79224895-dde8c580-7e29-11ea-86b0-1e1a17d68f6b.png)

We have now successfully completed the box.