## Bash script to ping ips in a range anmd output a list of "up addresses" and into a file called sweep.txt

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