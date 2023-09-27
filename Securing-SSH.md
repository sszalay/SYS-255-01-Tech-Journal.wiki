Scott Szalay

SYS-255-01

Securing SSH

To disable remote root access through SSH. All had to do was edit "/etc/ssh/sshd_config". In this file there is a line that reads "#PermitRootLogin yes". I changed this line to "PermitRootLogin no". Then I wrote and saved the file. I then ran "systemctl restart sshd".
After I tried to login to the root account on ssh, and was denied.