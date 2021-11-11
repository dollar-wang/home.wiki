1. Create daemon script
   ```
   $ cat << EOF > /tmp/daemon1.sh
   #!/bin/sh
   echo "`basename $0` run"
   while [ 1 ]
   do 
     sleep 5
   done
   EOF
   $ chmod +x /tmp/daemon1.sh
   $ cp /tmp/daemon1.sh /tmp/daemon2.sh
   ```

1. Create service file
```
$ cat << EOF > /lib/systemd/system/d1_test.service
[Unit]
Description=Daemon1 test

[Service]
ExecStart=/tmp/daemon1.sh

[Install]
WantedBy=test.target
EOF
``` 
```
$ cat << EOF > /lib/systemd/system/d2_test.service
[Unit]
Description=Daemon2 test
After=d1_test
Wants=d1_test

[Service]
ExecStart=/tmp/daemon2.sh

[Install]
WantedBy=test.target
EOF
``` 