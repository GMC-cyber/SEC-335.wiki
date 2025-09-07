The first was a scan that was performed during this lab. Was a ping sweep; this was done twice, once using the regular ping command and the second one using the more powerful fping command. Both showed the 10.0.5 network had the following hosts: 2, 21-28, 32.  
'''bash 
for i in {2..50}; do ping -c 1 -W 1 10.0.5.$i >/dev/null 2>&1 && echo "10.0.5.$i" >> sweep.txt; done
'''
'''bash 
fping -g -a -q 10.0.5.2 10.0.5.50 > sweep.txt
'''
The second scan of this lap was an nmap -sn scan. This scan sends four packets: an ICMP echo request, a TCP SYN command to port 443, a TCP ACK command to port 80, and an ICMP timestamp. The combination of these requests is designed to find even systems that do not respond to icmp echo requests. in this case, it found all of the ones found by the ping scans and one more at 10.0.5.31
'''bash 
nmap -sn 10.0.5.2-50 | grep "Nmap scan report" | awk '{print $5}' > sweep3.txt
'''
I did not have any real problems with this lab it worked well for me