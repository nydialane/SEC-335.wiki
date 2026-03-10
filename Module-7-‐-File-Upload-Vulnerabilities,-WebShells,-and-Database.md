# Lab 7.1 - Exploiting Pippin

### Active Recon and Service Enumeration

 * open ports, services, versions

`nmap 10.0.5.25 -sV -Pn -p 1-65535 --open`

<img width="493" height="87" alt="image" src="https://github.com/user-attachments/assets/5462a2ef-f04f-4340-bd48-218dedd59f1d" />


* what was found:

  * 21/tcp - ftp - version vsftpd 3.0.2

  * 22/tcp - ssh - version OpenSSH 7.4

  * 80/tcp - http - Apache httpd 2.4.6


* we can access via port 80 on the web (10.0.5.25:80), ssh does not respond

<img width="834" height="565" alt="image" src="https://github.com/user-attachments/assets/35489310-f3ef-4736-9ab2-54ac0ff5839b" />

* ftp works with ftp username and no password

<img width="384" height="180" alt="image" src="https://github.com/user-attachments/assets/fa5204ad-00ee-4514-a8d2-141d48dd9fdb" />

### Remote Code Execution

* Upload a test file taking advantage of ftp's bad security config

* checking out possible directories to work in, lets bounce into uploads

<img width="288" height="71" alt="image" src="https://github.com/user-attachments/assets/eecf7058-cd8b-4f2c-a921-5424d36b0bd9" />

* change directory to host machine file
```
lcd /home/champuser/Downloads
!ls
```
<img width="454" height="34" alt="image" src="https://github.com/user-attachments/assets/4d405e90-fd9a-4b4a-abdc-4f82dd79bf49" />

* upload our pic

`put nydia_pic.webp /upload/nydia_pic.webp`

* tadah

<img width="1061" height="834" alt="image" src="https://github.com/user-attachments/assets/f77a2053-12c4-40a5-8dbd-6577d278340a" />

* lets try it with a [simple php file](https://gist.github.com/joswr1ght/22f40787de19d80d110b37fb79ac3985) that we put into week7

<img width="589" height="301" alt="image" src="https://github.com/user-attachments/assets/813a31ec-b97b-4b8e-9f32-71e8667bd771" />

```
lcd /home/champuser/SEC-335/week7
put webshell.php /upload/nydia_webshell.php
```

<img width="586" height="116" alt="image" src="https://github.com/user-attachments/assets/11cd50d3-55eb-430e-81dd-d3eca91ae8b5" />

* navigate to the file on the browser (10.0.5.25/upload/nydia_webshell.php

* run an `cat /etc/passwd` command

<img width="923" height="598" alt="image" src="https://github.com/user-attachments/assets/05cccdb9-d59c-475f-aef9-39efc9cb7ac4" />


### Loot

* by leveraging a permissions issue in a misconfigured service, we should be able to find sensitive data

* from the / remote directory and SEC-335/week7 local directory:

   * use `get` to grab the LocalSettings.php file and move it to local host

`get LocalSettings.php LocalSettings.php`

* look around in the file and you'll find

<img width="235" height="116" alt="image" src="https://github.com/user-attachments/assets/f37f5aeb-ade1-420f-b617-50f93588de83" />

* using the compromised password on an ssh session, you're able to get into pippin!

<img width="635" height="267" alt="image" src="https://github.com/user-attachments/assets/39f93e95-76d1-4535-b729-2395a958099d" />

### Elevation










# Assignment 7.1 WebShells

### Preparation

* create a directory called webshells

* copy /usr/share/webshells/php/simple-backdoor.php to the directory

`/usr/share/webshells/php/simple-backdoor.php simple-backdoor.php`

<img width="530" height="317" alt="image" src="https://github.com/user-attachments/assets/d121fe33-7926-46e1-ae48-61953859ac6b" />

### PHP Web Server

