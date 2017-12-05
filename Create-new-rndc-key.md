Generate new rndc key: 
```
rndc-confgen -a -k designate-sha -c rndc1.key -r /dev/urandom -A hmac-sha512
```

Note: if creating new rndc key file, set appropriate permissions on it. 
```
chmod 640 rndc1.key
```