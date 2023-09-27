Scott Szalay 

SYS-255-01

Linux Permissions

How to create a user:

To create a new user you run "useradd [name of user]"

How to create groups:

To create a group you run "groupadd [name of the group]"

How to add group members:

To add someone to a group you run "usermod -aG [group name] [user name]"

How to change rwx for directories and files:

To change the permissions of a directory or file you run "chmod [g(group) o(other)][+(add)-(remove)][r(read)w(write)x(execute)] [filename or directory]"