Scott Szalay

SYS-255-01

DHCP is Down!


In this lab the dhcp server is down I had to set up a new dhcp service on the fs01 server. To do this I had to install the dhpcp service from the server manager on the ad server. After the installation I was able to go to administrative tools, and then DHCP. Here I was able to select the fs01 server to be the dhcp server. Then I created a new scope for ipv4 using the same ip range as the old DHCP server. After a few hiccups I was able to get the workstation to connected to the new dhpc server.