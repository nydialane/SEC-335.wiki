# Lab 6.1 Cracking Linux Passwords with JtR and Hashcat

* find the user from last module who has admin priv

* peregrin.took can escalate via `sudo su`

<img width="430" height="281" alt="image" src="https://github.com/user-attachments/assets/62ef2eba-1a88-4f6a-bfd7-2a8a24b51bee" />


* with the new previledges we can view the last three lines of /etc/passwd and /etc/shadow

`tail -n 3 /etc/shadow`

`tail -n 3 /etc/passwd`

<img width="443" height="201" alt="image" src="https://github.com/user-attachments/assets/88e3aa1e-4180-4491-a3d1-d3268315ef05" />

* copy to host machine (etc_passwd.txt and etc_shadow.txt)

* I just did this by copy and pasting the outputs into a new file

<img width="441" height="87" alt="image" src="https://github.com/user-attachments/assets/4b394052-7121-4b72-b536-3453039e0a28" />

<img width="391" height="146" alt="image" src="https://github.com/user-attachments/assets/31d85f9c-2bd7-4f5f-a6f8-e0cc1e2e6a61" />

Yellow - `:$6$`

Lets us know we are using SHA-512

* 1 = MD5 

* 5 = SHA-256 

* 6 = SHA-512

green - `rounds=1000` 

* more info to figure out the algorithm used 


blue `poPWvLT/CfA/sxS/` 

* is the salt

orange - `lHbu1oMqRV2aM18fkFPbJw25U2.POqhonSmaUpbzPIPVKl2IxS86Qq8q9v3fYu5Y6qlWwbmqekbL3g1vtPmlQ`

* the salt hash

<img width="941" height="38" alt="image" src="https://github.com/user-attachments/assets/1dec7032-85b6-434f-941d-74dc17692000" />



