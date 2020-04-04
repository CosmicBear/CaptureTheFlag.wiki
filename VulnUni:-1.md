## Machine

The machine can be found at [VulnHub](https://www.vulnhub.com/entry/vulnuni-101,439/)

**Pwned** - flags can be found in [flags.txt](https://github.com/CosmicBear/CaptureTheFlag/blob/master/Machines/VulnUni/flags.txt)

### Phases

[Information Gathering - Initial Scans]()  
[Web Application Content Enumeration - Manual Browsing]()  
[Vulnerability Identification - SQL Injection]()  
[Attack and Exploit - SQL Injection (SQLI)]()  
[Vulnerability Identification - File Upload]()  
[Attack and Exploit - Local File Inclusion (LFI)]()  
[Vulnerability Identification - Linux Kernel]()  
[Attack and Exploit - Privilege Escalation]()  
[File System Enumeration - Find the Last Flag]()

## Let the hacking begin

> "Be sure you positively identify your target before you pull the trigger." - Tom Flynn <br><br>
The first step is as always to identify your target. Use your favourite tool/method like ping sweep, netdiscover or any other tool.

<br>

### Information Gathering - Initial Scans

As always, starting with a Nmap scan and outputting the result to a file for quick review later. Note that we have made an entry (vulnuni.local) in the local hosts file referring to the target machine.

![image](https://user-images.githubusercontent.com/43524744/78409657-39b88080-75d8-11ea-8e78-4eac1f03becf.png)

```
PORT   STATE SERVICE VERSION
80/tcp open  http    Apache httpd 2.2.22 ((Ubuntu))
|_http-server-header: Apache/2.2.22 (Ubuntu)
|_http-title: VulnUni - We train the top Information Security Professionals
MAC Address: 00:0C:29:F2:D1:BD (VMware)
Device type: general purpose
Running: Linux 3.X|4.X
OS CPE: cpe:/o:linux:linux_kernel:3 cpe:/o:linux:linux_kernel:4
OS details: Linux 3.2 - 4.9
Network Distance: 1 hop
```

When discovering port 80 is open, we can run a Nikto scan to hopefully get some useful information.

![image](https://user-images.githubusercontent.com/43524744/78409666-4046f800-75d8-11ea-9ed0-d48fa293c15c.png)

```
+ Target Host: vulnuni.local
+ Target Port: 80
+ GET Server may leak inodes via ETags, header found with file /, inode: 176937, size: 40513, mtime: Wed Mar 18 10:03:34 2020
+ GET The anti-clickjacking X-Frame-Options header is not present.
+ GET The X-XSS-Protection header is not defined. This header can hint to the user agent to protect against some forms of XSS
+ GET The X-Content-Type-Options header is not set. This could allow the user agent to render the content of the site in a different fashion to the MIME type
+ GET Uncommon header 'tcn' found, with contents: list
+ GET Apache mod_negotiation is enabled with MultiViews, which allows attackers to easily brute force file names. See http://www.wisec.it/sectou.php?id=4698ebdc59d15. The following alternatives for 'index' were found: index.html
+ GET IP address found in the 'location' header. The IP is "127.0.1.1".
+ OSVDB-630: GET The web server may reveal its internal or real IP in the Location header via a request to /images over HTTP/1.0. The value is "127.0.1.1".
+ HEAD Apache/2.2.22 appears to be outdated (current is at least Apache/2.4.37). Apache 2.2.34 is the EOL for the 2.x branch.
+ OPTIONS Allowed HTTP Methods: GET, HEAD, POST, OPTIONS 
+ OSVDB-3268: GET /css/: Directory indexing found.
+ OSVDB-3092: GET /css/: This might be interesting...
+ OSVDB-3268: GET /images/: Directory indexing found.
+ OSVDB-3233: GET /icons/README: Apache default file found.
```
<br>

### Web Application Content Enumeration - Manual Browsing

Going to the landing page.

![image](https://user-images.githubusercontent.com/43524744/78409726-64a2d480-75d8-11ea-9d91-81f493bbe648.png)

Looking in the source code of the _Courses_ page, we discover an interesting comment and a link to an undiscovered page.

![image](https://user-images.githubusercontent.com/43524744/78409798-9e73db00-75d8-11ea-8f3f-a74c767359c8.png)

Navigating to it.

![image](https://user-images.githubusercontent.com/43524744/78409811-a6cc1600-75d8-11ea-950a-c594de425c76.png)

Looks like there is a login page.

![image](https://user-images.githubusercontent.com/43524744/78409836-b9dee600-75d8-11ea-9ec2-34c6d13c8b93.png)

Going to the _About the platform_ page, we can see a version number. So going to Google and see what we can find.

![image](https://user-images.githubusercontent.com/43524744/78409901-e72b9400-75d8-11ea-8b61-6c6441939b1e.png)

<br>

### Vulnerability Identification - SQL Injection (SQLI)

After some research, we found a 'uname' SQL injection and how to reproduce it.

![image](https://user-images.githubusercontent.com/43524744/78409964-1b06b980-75d9-11ea-9a1c-11cb3471f1a2.png)

![image](https://user-images.githubusercontent.com/43524744/78409989-2a860280-75d9-11ea-8d44-ddb615c7b3f3.png)

Let us exploit it.

<br>

### Attack and Exploit - SQL Injection (SQLI)

We exploit the SQL injection by following the reproduction steps. Starting by opening Burp Suite and configuring the Proxy to intercept the browser. 

Then we make a login attempt with some arbitrary credentials.

![image](https://user-images.githubusercontent.com/43524744/78410333-f9f29880-75d9-11ea-9c56-e64154a2ae04.png)

Going to Burp Suite where the login request has been intercepted. 

![image](https://user-images.githubusercontent.com/43524744/78410353-08d94b00-75da-11ea-85de-2f9fffb1385d.png)

Then we need to save the intercepted request (Right click → "Copy to file" → Save as _eclasstestlogin_)

![image](https://user-images.githubusercontent.com/43524744/78410457-5f468980-75da-11ea-9449-ec93c23a21b4.png)

Now we are running a command in sqlmap to find injection point(s) and specifying the saved file as a parameter.

![image](https://user-images.githubusercontent.com/43524744/78410511-9026be80-75da-11ea-82d6-5c8d18bd927c.png)

And sqlmap finds an injection point.

![image](https://user-images.githubusercontent.com/43524744/78410570-bc423f80-75da-11ea-8441-f5b5ae0bafa7.png)

Let us exploit it by first getting the databases available.

![image](https://user-images.githubusercontent.com/43524744/78410616-de3bc200-75da-11ea-8e88-3947386583f8.png)

![image](https://user-images.githubusercontent.com/43524744/78410625-e3007600-75da-11ea-9dc3-95c30c606adc.png)

Next we want to dump some usernames and passwords in the user table.

![image](https://user-images.githubusercontent.com/43524744/78410647-f4e21900-75da-11ea-89c9-7f65febac451.png)

![image](https://user-images.githubusercontent.com/43524744/78410657-fad7fa00-75da-11ea-98b0-dd7c5c503259.png)

We got the usernames and passwords - even in plain text.

<br>

### Vulnerability Identification - File Upload

While researching on vulnerabilities, we discovered another SQL injection. However, in the description there are multiple vulnerabilities mentioned.

![image](https://user-images.githubusercontent.com/43524744/78411919-776cd780-75df-11ea-9b0c-b31c3484f73a.png)

Especially this one is interesting. We can hopefully exploit it to upload a .php file to get a foothold into the target.

![image](https://user-images.githubusercontent.com/43524744/78411927-805da900-75df-11ea-9901-bd41cf013806.png)

It requires a student account to use this exploit so we need to try the account credentials obtained through the SQL injection. Hopefully we can find a student account.  
Logging in as _perez.s_ (she is a student), we can see that she is enrolled in a course called INFOSEC100.

![image](https://user-images.githubusercontent.com/43524744/78412163-59ec3d80-75e0-11ea-964a-8ccbe2aa47b6.png)

Going to that course.

![image](https://user-images.githubusercontent.com/43524744/78412169-66709600-75e0-11ea-9a93-104473c1bbf7.png)

And then going to “Student Papers”.

![image](https://user-images.githubusercontent.com/43524744/78412185-76887580-75e0-11ea-8598-935b20315248.png)

And then click on the assignment.

![image](https://user-images.githubusercontent.com/43524744/78412199-856f2800-75e0-11ea-8d37-33c8615f86ea.png)

Now we found a place where we can upload files.  
In the exploit description, it is mentioned that to bypass the php input filter, we need to rename the file to .PhP or .php3.  
Let us try it. Renaming a sample file to check if the target is indeed vulnerable.

![image](https://user-images.githubusercontent.com/43524744/78412288-cd8e4a80-75e0-11ea-99b4-8a5ff221a9f3.png)

and then upload it.

![image](https://user-images.githubusercontent.com/43524744/78412305-d5e68580-75e0-11ea-9828-70804150c1a6.png)

![image](https://user-images.githubusercontent.com/43524744/78412314-e26ade00-75e0-11ea-8559-ef74878ab26d.png)

Now we need to navigate to _/courses/[course name]/work/_, then click on the folder and click on the file.

![image](https://user-images.githubusercontent.com/43524744/78412340-fc0c2580-75e0-11ea-97e2-ebb77854e96e.png)

![image](https://user-images.githubusercontent.com/43524744/78412352-04646080-75e1-11ea-9a1c-90e1e63d84ef.png)

![image](https://user-images.githubusercontent.com/43524744/78412357-0c240500-75e1-11ea-98c6-d7d6a374d2e0.png)

Now we can confirm that the target is vulnerable.

<br>

### Attack and Exploit - Local File Inclusion (LFI)

After confirming the target is vulnerable, we start by generating the exploit with Meterpreter payload using Msfvenom.

![image](https://user-images.githubusercontent.com/43524744/78458090-d9c7e580-767c-11ea-8a90-98a4ce2282c8.png)

Next we are setting up our listener in Metasploit.

![image](https://user-images.githubusercontent.com/43524744/78458127-0419a300-767d-11ea-9c96-5ee5726ad9dd.png)

Then we upload the file like we did while testing.

![image](https://user-images.githubusercontent.com/43524744/78458136-15fb4600-767d-11ea-9d76-5aad3fff239e.png)

Navigate to the url and then we click on .php3 file.

![image](https://user-images.githubusercontent.com/43524744/78458151-29a6ac80-767d-11ea-9ef0-12013f86421f.png)

and baam - now we got a foothold into the machine.

![image](https://user-images.githubusercontent.com/43524744/78458173-3d521300-767d-11ea-8085-076453db606e.png)

<br>

### Vulnerability Identification - Linux Kernel

From the Meterpreter session, we drop into a shell and to further enumerate the target, we use _uname -a_ to find the kernel version.

![image](https://user-images.githubusercontent.com/43524744/78458241-d7b25680-767d-11ea-969a-e58c5108eb1b.png)

After some time searching on Google, we find an exploit [CVE-2016-5195](https://www.exploit-db.com/exploits/40616) aka Dirty Cow. We download the exploit from the website.

![image](https://user-images.githubusercontent.com/43524744/78458265-08928b80-767e-11ea-8a55-9bfbad44a50b.png)

<br>

### Attack and Exploit - Privilege Escalation

After downloading the exploit, we need to transfer the exploit to the target using our Meterpreter session.

![image](https://user-images.githubusercontent.com/43524744/78458304-48597300-767e-11ea-8f32-57aacfcb3cdc.png)

Next, we need to compile the exploit and then run it. So we drop into shell again.

![image](https://user-images.githubusercontent.com/43524744/78458309-5d360680-767e-11ea-9283-1ad85318af91.png)

and baam - we are root.

<br>

### File System Enumeration - Find the Last Flag

Now we need to find the last flag. Going to the _/root/_ folder.

![image](https://user-images.githubusercontent.com/43524744/78458347-9b332a80-767e-11ea-8174-e95c1bb8adab.png)

We found it and finished the CTF.
