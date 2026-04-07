# Class Activity 11.1 - The Metasploit Framework

* Gain a foothold on Nancurinir (10.0.5.28) using Metasploit. Provide a series of screenshots that document your interactions with the target via your Metasploit session(s).  

* test ping 

<img width="607" height="190" alt="image" src="https://github.com/user-attachments/assets/268f4e27-98bd-4108-a258-2d51fb03c941" />

* Running quick nmap scan to discover open ports

<img width="608" height="400" alt="image" src="https://github.com/user-attachments/assets/c99577f9-fc03-453d-a05a-a75ec9f11d11" />

* Running nmap to discover more details on discovered ports

<img width="620" height="238" alt="image" src="https://github.com/user-attachments/assets/6f232397-e449-41fd-8ce5-a95d289a7bea" />

* Manually investigating the port 80

<img width="627" height="258" alt="image" src="https://github.com/user-attachments/assets/49087648-28f5-4489-8d4b-d774ec70ef6e" />

* Searching under metasploit-framework/modules/

<img width="637" height="287" alt="image" src="https://github.com/user-attachments/assets/bf138257-db59-4969-bc8b-82ddb7bf53bc" />

* Starting metasploit

```
msfconsole
```

<img width="617" height="696" alt="image" src="https://github.com/user-attachments/assets/2eaf2a66-864e-477f-80bc-53626a041c5a" />

* Starting exploit of choice and displaying options

<img width="578" height="70" alt="image" src="https://github.com/user-attachments/assets/e033cc5e-9da5-42f8-b5a9-32661c404469" />

* options

<img width="612" height="664" alt="image" src="https://github.com/user-attachments/assets/d9738830-eede-445e-a8ea-2252706d8e02" />

* Change the options

<img width="544" height="47" alt="image" src="https://github.com/user-attachments/assets/7f78dd26-00e5-40e6-a5c5-2256030d76be" />
<img width="536" height="35" alt="image" src="https://github.com/user-attachments/assets/b44e40fe-7e6b-4b01-a736-af0699576d79" />
<img width="571" height="34" alt="image" src="https://github.com/user-attachments/assets/464bf7d9-a590-413f-bfea-b3942ad44a3d" />


* Start exploit

<img width="622" height="123" alt="image" src="https://github.com/user-attachments/assets/fed4fceb-3397-4160-8c90-79139a5391cd" />

* sessions 1 - Use getuid to obtain username

<img width="307" height="68" alt="image" src="https://github.com/user-attachments/assets/8196ff8b-c30e-4ec8-9913-5d16bdf4bb59" />

* Drop a shell by using the command “shell”

<img width="440" height="122" alt="image" src="https://github.com/user-attachments/assets/0797af86-7d24-4c04-91e8-6b23f5520646" />

* activate a more interactive shell

<img width="478" height="36" alt="image" src="https://github.com/user-attachments/assets/3d0327bd-132d-4c26-9995-29b36443cf3b" />

* Gathering more information for escalation

<img width="628" height="95" alt="image" src="https://github.com/user-attachments/assets/8916b03f-1918-46af-bd25-f336f4643881" />


* search up exploits for the kernel 

<img width="1113" height="318" alt="image" src="https://github.com/user-attachments/assets/9f78a674-1384-44a0-8c6f-ec1c59920fa9" />

* in msfconsole session search the exploits - this would have helped us earlier if furkan didn't tell us which exploit to use

<img width="626" height="187" alt="image" src="https://github.com/user-attachments/assets/53abec22-5f58-4636-94b6-f7c01696d1b4" />

* go back to meterpreter - Sending to a temp directory because of having no privileges yet - Finding out file in target

<img width="633" height="283" alt="image" src="https://github.com/user-attachments/assets/f45c3091-b3a9-49cf-a231-af0e4a478a8d" />


***

* get back into a bash session and get into galdalf account using previous password

<img width="316" height="137" alt="image" src="https://github.com/user-attachments/assets/8f3c0179-699a-4635-8965-1f2d2b6eec88" />









