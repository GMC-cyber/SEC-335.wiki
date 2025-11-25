 r=4,w=2, x=1

suid = 4000

find suid 

```
find / -perm -4000 -type f 2>/dev/null
```
 
find world writable

```
find / -perm -0006 -type f 2>/dev/null
```

```
find / -perm -0007 -type f 2>/dev/null
```