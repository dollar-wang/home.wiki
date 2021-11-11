1. Create daemon script
   ```
   $ cat << EOF > /tmp/1.sh
   #!/bin/sh
   echo "`basename $0` run"
   while [ 1 ]
   do 
     sleep 5
   done
   EOF 
   ```