```bash
nmap -Pn -sT -p 53 --open -oG dns-servers2.txt 10.0.5.0/24
```
```bash
grep "53/open" dns-servers2.txt | awk '{print $2}' | sort -u
```
```bash
nmap -sL --dns-servers 10.0.5.22 10.0.5.0/24 | grep '(' 
```
```bash
cat zt.txt | grep -E '\sA\s|\sAAAA\s' 
```
 [SEC-335/3.1dnsscan.sh at main · GMC-cyber/SEC-335](https://github.com/GMC-cyber/SEC-335/blob/main/3.1dnsscan.sh)
[SEC-335/3.1portscan.sh at main · GMC-cyber/SEC-335](https://github.com/GMC-cyber/SEC-335/blob/main/3.1portscan.sh)