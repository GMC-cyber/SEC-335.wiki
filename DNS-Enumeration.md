```bash
nmap -Pn -sT -p 53 --open -oG dns-servers2.txt 10.0.5.0/24
```
```bash
grep "53/open" dns-servers2.txt | awk '{print $2}' | sort -u
```
```bash
nmap -sL --dns-servers 10.0.5.22 10.0.5.0/24 | grep '(' 
```