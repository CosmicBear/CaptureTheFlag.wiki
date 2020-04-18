## Machine

The machine can be found at [HackTheBox](https://www.hackthebox.eu)

![image](https://user-images.githubusercontent.com/43524744/78947016-8c0c0c80-7ac4-11ea-81d7-0e057f485ae1.png)

**Pwned** - flags can be found in [flags.txt](https://github.com/CosmicBear/CaptureTheFlag/blob/master/Machines/Jerry/flags.txt)

### Phases

[Information Gathering - Initial Scans]()  
[Web Application Content Enumeration - Manual Browsing]()  
[Attack and Exploit - Password Cracking]()  
[Attack and Exploit - Remote Code Execution]()  
[File System Enumeration - Find User and Root Flag]()

## Let the hacking begin

> "Be sure you positively identify your target before you pull the trigger." - Tom Flynn <br><br>
The first step is as always to identify your target. Use your favourite tool/method like ping sweep, netdiscover or any other tool.

<br>

### Information Gathering - Initial Scans

As always, starting with a Nmap scan and outputting the result to a file for quick review later. Note that we have made an entry (jerry.local) in the local hosts file referring to the target machine.

![image](https://user-images.githubusercontent.com/43524744/79630831-b98b3280-8122-11ea-88fe-cc175e28c329.png)

```
PORT     STATE SERVICE VERSION
8080/tcp open  http    Apache Tomcat/Coyote JSP engine 1.1
|_http-favicon: Apache Tomcat
|_http-open-proxy: Proxy might be redirecting requests
|_http-server-header: Apache-Coyote/1.1
|_http-title: Apache Tomcat/7.0.88
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
Aggressive OS guesses: Microsoft Windows Server 2012 (91%), Microsoft Windows Server 2012 or Windows Server 2012 R2 (91%), Microsoft Windows Server 2012 R2 (91%), Microsoft Windows 7 Professional (87%), Microsoft Windows 8.1 Update 1 (86%), Microsoft Windows Phone 7.5 or 8.0 (86%), Microsoft Windows 7 or Windows Server 2008 R2 (85%), Microsoft Windows Server 2008 R2 (85%), Microsoft Windows Server 2008 R2 or Windows 8.1 (85%), Microsoft Windows Server 2008 R2 SP1 or Windows 8 (85%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 2 hops
```

<br>

### Web Application Content Enumeration - Manual Browsing

From the Nmap scan, we know that Tomcat is running at port 8080. Let us check it out.

![image](https://user-images.githubusercontent.com/43524744/79630917-47ffb400-8123-11ea-8d80-8d4edcb2e464.png)

<br>

### Attack and Exploit - Password Cracking

We fire up Metasploit and search for Tomcat to see what we can do.

![image](https://user-images.githubusercontent.com/43524744/79630956-9f058900-8123-11ea-815f-34f61b72faf8.png)

We want to use the _tomcat_mgr_login module_ to try bruteforce credentials to Tomcat Application Manager.

![image](https://user-images.githubusercontent.com/43524744/79630975-c197a200-8123-11ea-8f4b-03992842716c.png)

![image](https://user-images.githubusercontent.com/43524744/79631036-27842980-8124-11ea-9fbf-6353b88df0a3.png)

After some time, we retrieve a successful match. 

<br>

### Attack and Exploit - Remote Code Execution

Next we want to leverage the credentials. Again we search in Metasploit to see what we can do.

![image](https://user-images.githubusercontent.com/43524744/79631081-95305580-8124-11ea-826d-c80359fafa5f.png)

This time we want to use the _tomcat_mgr_upload_ module. We configure the module, the payload and then run it.

![image](https://user-images.githubusercontent.com/43524744/79631090-9bbecd00-8124-11ea-9680-eeab8191d54f.png)

![image](https://user-images.githubusercontent.com/43524744/79631112-dc1e4b00-8124-11ea-8e21-97e155848530.png)

![image](https://user-images.githubusercontent.com/43524744/79631114-e3ddef80-8124-11ea-8149-60b384599ec7.png)

And baam - we got a foothold into the target.

<br>

### File System Enumeration - Find User and Root Flag

Now we need to find the user and root flag.

![image](https://user-images.githubusercontent.com/43524744/79631151-2273aa00-8125-11ea-981b-e42196fc33fc.png)

We found both flags in the same file - very nice.
