# Activity 2.1 - Host Discovery

## 1

> **Bash script to ping ips in a range anmd output a list of "up addresses" and into a file called sweep.txt**

call by doing: `bash IPList.bash 10.0.5`

```bash

#!/bin/bash

# Lists all the IPs in the given network prefix
# only for /24

# Use it as: bash IPList.bash 10.0.17
[ $# -ne 1 ] && echo "Usage: $0 <Prefix>" && exit 1

 # Prefix is the first input taken 

 prefix=

 # Verify the input length is at least 5 characters

 [ ${#prefix} -lt 5 ] && \
 printf "Prefix length is too short\nPrefix example: 10.0.17" && exit 1

 for i in {1..50}
 #  pings IP addresses in the given network prefix
 do
 	ping -c 1 "$prefix.$i" | grep "64 bytes from" | \
 	grep -o -E "[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}" >> sweep.txt
 done
```
## 2

> A one liner using fping to ping ip's in a range and output a list of "up ip addresses" into the file called sweep2.txt

`fping -g -q -a -s 10.0.5.2 10.0.5.50 >> sweep2.txt`

-g

* Generate a target list from a supplied IP netmask, or a starting and ending IP. Specify the netmask or start/end in the targets portion of the command line. If a network with netmask is given, the network and broadcast addresses will be excluded. 

-q 

* Quiet. Don’t show per-probe results, but only the final summary. Also don’t show ICMP error messages.

-a

* Show systems that are alive.

-s 

* Print cumulative statistics upon exit.

## 3

> A one liner that conducts an nmap -sn scan of 10.0.5.2-50 and outputs the list of ip addresses to sweep3.txt

`nmap 10.0.5.0/24 -oG - | awk '/Up$/{print $2}' >> sweep3.txt`

-oG

*Grepable output to the file grep.file

awk

* Used for pattern scanning and processing language. It's useful for handling text files and used for data extraction and reporting.

'/Up$/{print $2}'

* finds when up is present and sends the second value, IP address, to file

## Reflection

It has become very clear that my bash skills are rusty and applying my skills more often will get these back up. It helps to look back at my SYS-320 scripts to remember various methods.

Helpful resources:

[nmap cheat sheet](https://www.stationx.net/nmap-cheat-sheet/)

[fping cheat sheet](https://fping.org/fping.8.html)


***



# Assignment 2.2 ‐ Port Scanning 2

***

## Nmap Cheat Sheet:

[Source 1](https://www.stationx.net/nmap-cheat-sheet)

[Source 2](https://nmap.org/book/port-scanning-options.html)

### basic syntax -

* nmap < **IP ADDRESS** >

## switches

-sV

`Attempts to determine the version of the service running on port`

-A

`Enables OS detection, version detection, script scanning, and traceroute`

--open

`Only show hosts that have open ports, and only show the open ports for those. Here, “open ports” are any ports that have the possibility of being open, which includes open, open|filtered, and unfiltered.`

-p 

`Scan a single port by specifying just that number as the -p argument.`

`To do port ranges just list it as ex. 1-100`


# Reflection:

This lab was relatively smooth, nmap flags/switches are pretty clear in what they do and there's a lot of documentation to find the one or combination of flags that meet the needs.  

