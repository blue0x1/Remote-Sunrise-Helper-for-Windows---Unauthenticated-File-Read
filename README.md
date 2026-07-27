# Remote Sunrise Helper for Windows Unauthenticated File Read

```
#!/usr/bin/env python3
# Exploit Title: Remote Sunrise Helper for Windows 2026.14 - Unauthenticated File Read
# Date: 2026-04-20
# Exploit Author: Chokri Hammedi
# Software: https://rs.ltd/latest.php?os=win
# Vendor: https://rs.ltd/
# Version: 2026.14
# Tested on: Windows 10 / Windows 11
```
# Identification:
```
# nmap -p- -T4 <target> --script ssl-cert
# Look for SSL cert with subject: CN=SecureHTTPServer/O=Evgeny Cherpak/C=US
# for the new versions is: 
# ssl-cert: Subject: commonName=SecureHTTPServer/organizationName=Remote Sunrise LTD/countryName=US
# Issuer: commonName=SecureHTTPServer/organizationName=Remote Sunrise LTD/countryName=US
```

## Syntax:
```
Usage: poc.py <target_ip> <file_path>
```

<img width="775" height="499" alt="image" src="https://github.com/user-attachments/assets/1958b340-d25d-46f0-ac10-653aa1cb4f7b" />
