### 1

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

> Generate a target list from a supplied IP netmask, or a starting and ending IP. Specify the netmask or start/end in the targets portion of the command line. If a network with netmask is given, the network and broadcast addresses will be excluded. 

-q 

> Quiet. Don’t show per-probe results, but only the final summary. Also don’t show ICMP error messages.

-a

> Show systems that are alive.

-s 

> Print cumulative statistics upon exit.



