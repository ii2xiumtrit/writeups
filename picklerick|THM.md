<h1 style="text-align: center;"> PICKLE RICK | THM</h1>

<details>
    <summary>How to connect?</summary>
</details>

### ENUMERATION

<b>I first begin by enumerating the open port with <a href="https://nmap.org/">NMAP</a>.</b>
```
sudo nmap XX.XX.XXX.XX -sV -T5 --min-rate 3000
```
<details>
    <summary>NMAP RESULTS</summary>
    
    Starting Nmap 7.94SVN ( https://nmap.org ) at XXXX-XX-XX XX:XX XXX
    Warning: X.XX.XXX.XX giving up on port because retransmission cap hit (2).
    Nmap scan report for X.XX.XXX.XX
    Host is up (0.20s latency).
    Not shown: 929 closed tcp ports (reset), 69 filtered tcp ports (no-response)
    PORT   STATE SERVICE VERSION
    22/tcp open  ssh     OpenSSH 8.2p1 Ubuntu 4ubuntu0.11 (Ubuntu Linux; protocol 2.0)
    80/tcp open  http    Apache httpd 2.4.41 ((Ubuntu))
    Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

    Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
    Nmap done: 1 IP address (1 host up) scanned in 11.00 seconds
    
</details>

<hr>

```
80/tcp open  http    Apache httpd 2.4.41 ((Ubuntu))
```
<b> we can see that there's a http website. We can access that website by typing <a style="color: red;">http://[PICKLE-RICK-IP]</a></b>

// insert image here [enumeration.png]



