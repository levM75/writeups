# Wekor

> **Note:** flags, passwords and hashes have been redacted on purpose.

## Infos 
- **site** : tryhackme.com
- **Difficulty** : medium

**Description** :

CTF challenge involving Sqli , WordPress , vhost enumeration and recognizing internal services ;)

# Solution:

First, I start with an nmap scan:

![alt text](Images/image.png)

Two ports are open: 22 (SSH) and 80 (HTTP).

I add wekor.thm to ``/etc/hosts`` as advised by the creator of this challenge and I check the website:

![alt text](Images/image-1.png)

Well, there is not much on the website, but nmap's default scripts found disallowed entries in ``robots.txt``:

![alt text](Images/image-2.png)

Only one stands out, ``/comingreallysoon``:

![alt text](Images/image-3.png)

Then I go check the directory ``/it-next``. It is a website selling computer equipment and services:

![alt text](Images/image-4.png)

In the challenge description, the author mentions ``SQL injection``. But there is no authentication form. So I test every input field on the website to see if it is injectable:

![alt text](Images/image-5.png)

The search fields do not seem vulnerable, so I dig deeper. Same for the comments:

![alt text](Images/image-6.png)

And bingo, I find the coupon field, which returns an SQL error and is vulnerable to SQL injection:

![alt text](Images/image-7.png)

I can then try to dump the databases with ``sqlmap``. But first, I intercept the request with ``Burp`` and save it to a file to feed it to sqlmap.

![alt text](Images/image-8.png)

I can then use sqlmap to enumerate the databases:

![alt text](Images/image-9.png)

I can see that a WordPress database is present, which means WordPress is running somewhere on the server. I enumerate directories with gobuster to find the WordPress directory, but get no results:

![alt text](Images/image-10.png)

Then I remember that the author mentioned ``vhost enumeration`` in the description, so I enumerate the virtual hosts:

![alt text](Images/image-11.png)

We get the subdomain ``site.wekor.thm``:

![alt text](Images/image-12.png)

It seems that there is nothing on the website, so I run a ``dirbuster`` scan:

![alt text](Images/image-13.png)

This site is indeed running WordPress and I reach the login page, but I have no credentials:

![alt text](Images/image-14.png)

I run wpscan to check whether WordPress or its plugins are running a vulnerable version:

![alt text](Images/image-15.png)

![alt text](Images/image-16.png)

Nothing, so I go back to the WordPress users table dumped with sqlmap:

![alt text](Images/image-17.png)

I obtain multiple accounts, but the passwords are hashed. I use john to crack them:

![alt text](Images/image-18.png)

The password for admin is not working, and neither is the password for wp_jeffrey:

![alt text](Images/image-19.png)

![alt text](Images/image-20.png)

But for ``wp_yura``, the password found ``********`` is working and we get access to the admin panel:

![alt text](Images/image-21.png)

The first thing to check when you get access to the WordPress admin panel is the plugins: whether you can edit them or even upload new ones. You can inject malicious PHP code into them, for example a reverse shell.

That's exactly what I did. I edited the ``akismet.php`` plugin file and then browsed to it, triggering a reverse shell:

![alt text](Images/image-22.png)

![alt text](Images/image-23.png)

I succeed and now I need to become root. First, I look for the users:

![alt text](Images/image-24.png)

There is a user Orka but I can't access his home directory. So first, I check what I can run with sudo as www-data:

![alt text](Images/image-25.png)

Since it didn't work, I check for SUID/SGID binaries and capabilities:

![alt text](Images/image-26.png)

![alt text](Images/image-27.png)

![alt text](Images/image-28.png)

But nothing, so I check the listening ports and active connections:

![alt text](Images/image-29.png)

Port 22 is SSH, port 631 is CUPS (printing service), port 3010 is another local service and port 3306 is MySQL. I am left with port 11211. With a little research, I find that it is the default port of ``memcached``, an in-memory key-value cache, which here stores credentials.

I connect to it with telnet, dump the cached keys and extract Orka's credentials ``********``:

![alt text](Images/image-30.png)

![alt text](Images/image-31.png)

Now that I am connected as Orka I need to get root. But first I get the first flag ``[REDACTED]``:

![alt text](Images/image-32.png)

Then I check MySQL since its port was open, but I can't access it as Orka:

![alt text](Images/image-33.png)

So I check what I can run with sudo (``sudo -l``):

![alt text](Images/image-34.png)

I can run ``bitcoin`` as root. Bitcoin is a compiled binary, so I can't read its source code. I use strings to get a rough understanding of the program:

![alt text](Images/image-35.png)

When run, the program asks for the user's password and then calls ``transfer.py`` to transfer bitcoin.

Transfer.py is unfortunately not writable so I need to find another way:

I see that bitcoin calls python without its absolute path. Also, in sudo's ``secure_path``, ``/usr/local/sbin`` comes before ``/usr/local/bin``. When resolving python, the program uses the first match found in the secure_path. So if I create a malicious python executable in ``/usr/local/sbin`` (which I can write to), the program will run it as root instead of the real python: this is PATH hijacking.

It works and I get the root flag!

![alt text](Images/image-36.png)

This CTF was very entertaining. Different concepts were covered, SQLi, Wordpress, Vhosts, Path hijacking, exploitation of internal services. The only thing I didn't like was the SQL injection which was pretty random and also it took a lot of time to find the right field. The SQL injection is something I could recreate because most people don't directly think of it, but it would be a little bit more advanced.