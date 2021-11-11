1. Create daemon script
   * Create `/tmp/daemon1.sh`
     ```
     $ cat << EOF > /tmp/daemon1.sh
     #!/bin/sh
     echo "`basename $0` run"
     while [ 1 ]
     do 
       sleep 5
     done
     EOF
     ```
   * Change mode for `daemon1.sh` and make a copy to daemon2.sh
     ```
     $ chmod +x /tmp/daemon1.sh
     $ cp /tmp/daemon1.sh /tmp/daemon2.sh
     ```

1. Create the service file
   * **d1_test.service**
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
   * **d2_test.service**
      ```
      $ cat << EOF > /lib/systemd/system/d2_test.service
      [Unit]
      Description=Daemon2 test
      After=d1_test.service
      Wants=d1_test.service
      
      [Service]
      ExecStart=/tmp/daemon2.sh
      
      [Install]
      WantedBy=test.target
      EOF
      ``` 
1. daemon reload
   ```
   $ systemctl daemon-reload
   ```
