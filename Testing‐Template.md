# Template for testing

## Table of Contents

- [1. Introduction](#Introduction)
- [2. Privacy](#Privacy)
- [3. Protection](#Testing)
- [4. Tools](#Tools)		
- [5. Results](#Results)	
- [6. Conclusion](#Conclusion)	
- [7. Sources](#Sources)	

# 1. Introduction



# 2. Privacy

## 2.1 Broad recommendation
If you dont have the consent to hack it is neccessary to keep these 3 points in mind:

1. A substantial public interest
One can only invoke the exception for ethical hacking if the hacking serves a substantial public interest.

2. The requirement of proportionality
This requirement stipulates that a hacker must not go further than necessary to demonstrate the vulnerability. For example, it is not necessary to copy an entire database to prove that one has gained access to that database.\

3. The requirement of subsidiarity
This requirement stipulates that a hacker must not use heavy-handed methods if less intrusive means could achieve the same goal. This requirement is closely related to the requirement of proportionality.


## 2.2 Don'ts

It is advisable to avoid doing the following (don'ts):

1. Using social engineering to gain access to the system.

2. Placing your own backdoor in an information system and then using it to demonstrate vulnerability. This can cause additional (disproportionate) damage.

3. Exploiting the vulnerability further than necessary. The ethical hacker should not go beyond what is needed to demonstrate the leak.

4. Copying, modifying, or deleting data. However, hackers may demonstrate that they have gained access through a directory listing. This allows evidence to be gathered without actually copying substantive data.

5. Making changes to the system.

6. Repeatedly hacking servers.

7. Sharing access to the system with third parties.

8. Using a brute force attack. Brute force does not demonstrate a real vulnerability in the system's security.

https://www.cybercrimeadvocaten.nl/cybercrime/ethisch-hacken 

# 3. Protection

To make sure you hack safe and protect your own system it is recommended to use an VirtualMachine an few examples are VirtualBox, VMware or QEMU.
When you have installed one of these VirtualMachines you will now need to install Kali Linux.

Step by step on how to install: https://phoenixnap.com/kb/how-to-install-kali-linux-on-virtualbox

# 4. Tools
In this section we will be looking at the tools used for testing.

## 4.1 AI 

Use Case: Assists in generating test cases, identifying potential security flaws in code, and providing solutions for securing application vulnerabilities.

Pros: Speedy code review and recommendations based on AI insights. Offers quick generation of test scripts and attack vectors based on contextual information.

Limitations: Requires human oversight to validate its suggestions and ensure they’re applicable in a specific context.

Link: [OpenAI](https://openai.com/)

## 4.2 Burp Suite

Burp Suite is one of the most popular tools for security testing, especially for web applications. It is designed to find and exploit vulnerabilities in real-time.

Use Case: Burp Suite intercepts traffic between the browser and server, allowing ethical hackers to modify requests, analyze security flaws, and detect issues like SQL injection or Cross-Site Scripting (XSS).

Key Features:\
Proxy: Intercepts and inspects HTTP/S traffic.\
Scanner: Automatically identifies vulnerabilities.\
Intruder: Allows for automated fuzzing and testing of web forms.\
Repeater: Modifies and resends requests to observe responses.

Limitations: The community edition lacks automated scanning features found in the Pro version.

Link: [Burp Suite](https://portswigger.net/burp/releases/professional-community-2024-7-6?requestededition=community&requestedplatform=)

## 4.3 Nmap

Use Case: A network discovery tool used to identify open ports, services, and systems on a network.

Key Features:\
Port Scanning: Identifies open ports that can be used for further exploitation.\
OS Detection: Determines the operating system of remote systems.\
Scripting Engine: Extends functionality to perform vulnerability detection, including web enumeration and service exploitation.\

Link: [Nmap](https://nmap.org/)


## 4.4 OWASP Testing Tools
The OWASP (Open Web Application Security Project) provides a suite of tools that can be used to test for the most critical vulnerabilities in web applications. Let’s cover a few of their tools:

### 4.4.1 OWASP ZAP (Zed Attack Proxy)

Use Case: ZAP is a free, open-source tool for finding vulnerabilities in web applications. It’s useful for both beginners and experienced pen testers.\

Key Features:\
Proxy Server: Acts as a proxy to intercept web traffic.\
Automated Scanning: ZAP scans applications for known vulnerabilities like SQL injection and XSS.\
Spidering: Automatically crawls a web app to find every page and hidden resource.\
Fuzzer: Can fuzz web form inputs for vulnerabilities.

Limitations: While powerful, ZAP's scans can sometimes generate false positives that require manual analysis.

Link: [OWASP ZAP](https://www.zaproxy.org/)

### 4.4.2 OWASP Dependency-Check

Use Case: A tool that identifies vulnerabilities in third-party libraries and dependencies.

Key Features:\
Automated Scanning: Scans projects for known vulnerabilities in libraries used within your code (like CVE vulnerabilities).\
Multiple Formats: Supports Java, .NET, Ruby, Python, Node.js, and others.

Limitations: Only looks for known vulnerabilities, so if a library has a zero-day flaw, it won’t catch it.

Link: Dependency-Check

## 4.5 Metasploit 

Use Case: A tool used for exploiting vulnerabilities that have already been discovered. You can create payloads and exploit services to gain access to systems.

Key Features:\
Exploit Database: Includes a wide range of known exploits for various services.\
Payload Generation: Allows creation of reverse shells, keyloggers, and other payloads.\
Post-Exploitation: Tools to escalate privileges, gather data, and maintain access.

Link: [Metasploit](https://www.metasploit.com/)

## 4.6 SQLmap

Use Case: An automated tool that identifies and exploits SQL injection vulnerabilities in web applications.

Key Features:\
Automated SQL Injection: Scans URLs and forms for SQL vulnerabilities and exploits them.\
Database Extraction: Dumps database contents such as usernames, passwords, and tables.\
Bypasses WAFs: Contains methods for bypassing web application firewalls.\

Link: [SQLmap](https://sqlmap.org/)


# 5. Testing

## 5.1 Intercepting HTTP/S traffic 

Tools: Burp Suite\
In this section will be explained how to gather data from sites by intercepting HTTP/S traffic.

1: Open up Burp Suite\
![image](https://github.com/user-attachments/assets/b94921c2-ed86-4c54-a47c-8765fd0a0d92)

2: Press next and start up Burp Suite\
![image](https://github.com/user-attachments/assets/7a4f14f4-1dc1-4e40-9bd5-059a8bb42fe0)

3: Go to the proxy and turn intercept on\
![image](https://github.com/user-attachments/assets/dcfb290f-3670-48af-b7a7-fe41cb15284b)

4: Open the browser and enter the target url\
![image](https://github.com/user-attachments/assets/61ead9c3-5b49-4794-a8f1-c80cdd0d8cd4)

5: Look at the intercept and forward\
![image](https://github.com/user-attachments/assets/6f7bd5c8-b582-4a76-a609-62f643b4e5d7)

6: Try browsing around the site to find different interceps\
![image](https://github.com/user-attachments/assets/fd90ca30-ee63-4e69-b902-9bea9d104e5d)

7: Look at results\
![image](https://github.com/user-attachments/assets/95a946ad-0e8d-4409-beb0-54fd4e05b765)
                
8: Now that you have intercepted traffic from the website your ready to look for an opening to attack.



## 5.1.1 Broken access control
## 5.1.2 Session hijacking