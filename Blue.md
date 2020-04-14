## Machine

The machine can be found at [HackTheBox](https://www.hackthebox.eu)

![image](https://user-images.githubusercontent.com/43524744/78608414-266c1600-7861-11ea-88af-c297192ad639.png)

**Pwned** - flags can be found in [flags.txt](https://github.com/CosmicBear/CaptureTheFlag/blob/master/Machines/Blue/flags.txt)

### Phases

[Information Gathering - Initial Scans]()  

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

### SMB Enumeration - Connect To Share

Looking at which share exists and then try to connect to Users share - with blank password
