## Machine

The machine can be found at [HackTheBox](https://www.hackthebox.eu)

![image](https://user-images.githubusercontent.com/43524744/78460438-26cdab00-76c1-11ea-90fa-acc8a87b594b.png)

**Pwned** - flags can be found in [flags.txt](https://github.com/CosmicBear/CaptureTheFlag/blob/master/Machines/Legacy/flags.txt)

### Phases

[Information Gathering - Initial Scans]()  
[SMB Enumeration - Metasploit Auxiliary Module]()  
[Vulnerability Identification - SMB]()  
[Attack and Exploit - Remote Code Execution]()  
[File System Enumeration - Find User and Root Flag]()

## Let the hacking begin

> "Be sure you positively identify your target before you pull the trigger." - Tom Flynn <br><br>
The first step is as always to identify your target. Use your favourite tool/method like ping sweep, netdiscover or any other tool.

<br>

### Information Gathering - Initial Scans

As always, starting with a Nmap scan and outputting the result to a file for quick review later. Note that we have made an entry (legacy.local) in the local hosts file referring to the target machine.

![image](https://user-images.githubusercontent.com/43524744/78710259-0846fa00-78e3-11ea-89c0-d7911ed577ed.png)

```
PORT     STATE  SERVICE       VERSION
139/tcp  open   netbios-ssn   Microsoft Windows netbios-ssn
445/tcp  open   microsoft-ds  Windows XP microsoft-ds
3389/tcp closed ms-wbt-server
Device type: general purpose|specialized
Running (JUST GUESSING): Microsoft Windows XP|2003|2000|2008 (94%), General Dynamics embedded (88%)
OS CPE: cpe:/o:microsoft:windows_xp::sp3 cpe:/o:microsoft:windows_server_2003::sp1 cpe:/o:microsoft:windows_server_2003::sp2 cpe:/o:microsoft:windows_2000::sp4 cpe:/o:microsoft:windows_server_2008::sp2
Aggressive OS guesses: Microsoft Windows XP SP3 (94%), Microsoft Windows Server 2003 SP1 or SP2 (92%), Microsoft Windows XP (92%), Microsoft Windows Server 2003 SP2 (92%), Microsoft Windows XP SP2 or Windows Server 2003 (91%), Microsoft Windows 2003 SP2 (90%), Microsoft Windows Server 2003 (90%), Microsoft Windows 2000 SP4 (90%), Microsoft Windows XP Professional SP3 (90%), Microsoft Windows XP SP2 (90%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 2 hops
Service Info: OSs: Windows, Windows XP; CPE: cpe:/o:microsoft:windows, cpe:/o:microsoft:windows_xp

Host script results:
|_clock-skew: mean: 5d00h27m46s, deviation: 2h07m16s, median: 4d22h57m46s
|_nbstat: NetBIOS name: LEGACY, NetBIOS user: <unknown>, NetBIOS MAC: 00:50:56:b9:24:78 (VMware)
| smb-os-discovery: 
|   OS: Windows XP (Windows 2000 LAN Manager)
|   OS CPE: cpe:/o:microsoft:windows_xp::-
|   Computer name: legacy
|   NetBIOS computer name: LEGACY\x00
|   Workgroup: HTB\x00
|_  System time: 2020-04-09T23:50:46+03:00
| smb-security-mode: 
|   account_used: <blank>
|   authentication_level: user
|   challenge_response: supported
|_  message_signing: disabled (dangerous, but default)
|_smb2-time: Protocol negotiation failed (SMB2)
```

<br>

### SMB Enumeration - Metasploit Auxiliary Module

The Nmap scan shows that SMB is running at port 139. We start by getting some information about SMB using Metasploit.   Fire up Metasploit and search for _smb_version_.

![image](https://user-images.githubusercontent.com/43524744/78710569-8905f600-78e3-11ea-8e09-fe6b83975dbf.png)

We then configure and run this auxiliary module.

![image](https://user-images.githubusercontent.com/43524744/78710594-991dd580-78e3-11ea-91ba-a6f24d13fa7c.png)

We do not really get any SMB version but rather the specific Windows version; _Windows XP SP3_.

<br>

### Vulnerability Identification - SMB

We use the information obtained to search for exploits.
We found [MS08-067](https://www.rapid7.com/db/modules/exploit/windows/smb/ms08_067_netapi).

![image](https://user-images.githubusercontent.com/43524744/78711001-4a247000-78e4-11ea-80e7-2f7b85d6a1b9.png)

and rapid7 even has instruction to exploit it using Metasploit. Let us use that.

![image](https://user-images.githubusercontent.com/43524744/78711127-7d66ff00-78e4-11ea-8991-35f5345dcc0d.png)

<br>

### Attack and Exploit - Remote Code Execution

To exploit the discovered vulnerability, we use the mentioned Metasploit module.

![image](https://user-images.githubusercontent.com/43524744/78714885-92469100-78ea-11ea-80e1-f1de71cee30d.png)

And baam - we are in - even as NT AUTHORITY\SYSTEM.

<br>

### File System Enumeration - Find User and Root Flag

Since we are NT AUTHORITY\SYSTEM, we should be able to read both the user and root flag. Starting with the user flag.

![image](https://user-images.githubusercontent.com/43524744/78715263-257fc680-78eb-11ea-8ff6-293102c67d33.png)

![image](https://user-images.githubusercontent.com/43524744/78715274-2ca6d480-78eb-11ea-9df5-867ba3d47b8b.png)

And now the root flag.

![image](https://user-images.githubusercontent.com/43524744/78715306-392b2d00-78eb-11ea-8ebe-70f219b038a2.png)

and we finished the box.