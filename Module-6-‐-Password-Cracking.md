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

## etc_shadow 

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


## unshadow tool 

shadow + passwd -> john the ripper (JTR)

unshadow etc_passwd.txt etc_shadow.txt > unshadow.txt

<img width="941" height="203" alt="image" src="https://github.com/user-attachments/assets/440baf26-6906-4a61-ae88-dd9625fa3e6c" />

## john the ripper (JTR)

* takes a really long time 

`john --wordlist="/home/champuser/SEC-335/week4/rockyou.txt" unshadow.txt`

<img width="817" height="397" alt="image" src="https://github.com/user-attachments/assets/53f369f9-02aa-4790-81a2-f7d761670dd5" />

* reverse engineer the shadow file using python

* syntax

```
python3 -c "from passlib.hash import sha512_crypt; print(sha512_crypt.hash('(password),rounds=(rounds),salt='(salt)'))"
```

* for boromir

```
python3 -c "from passlib.hash import sha512_crypt; print(sha512_crypt.hash('BoRomir2000Z',rounds=1000,salt='UvKLGar/VWtqFGCE'))"
```

* for galadriel


```
python3 -c "from passlib.hash import sha512_crypt; print(sha512_crypt.hash('galadrielarwen111',rounds=1000,salt='poPWvLT/CfA/sxS/'))"
```

<img width="1103" height="61" alt="image" src="https://github.com/user-attachments/assets/a2a71c78-8909-4680-bd9c-8397b1a1e40d" />

## hashcat

`hashcat -m 1800 -a 0 -o cracked.txt unshadow.txt /home/champuser/SEC-335/week4/rockyou.txt`

<img width="960" height="138" alt="image" src="https://github.com/user-attachments/assets/bfeb8126-10f4-4053-9673-a2e6694f1375" />


## loot doc

<img width="422" height="233" alt="image" src="https://github.com/user-attachments/assets/1ee2d810-914f-424c-ae4d-27f2f1ad04c9" />

