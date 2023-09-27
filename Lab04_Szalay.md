Scott Szalay

SYS-255-01

Lab04

This lab went pretty smooth sailing expect for the part when I had a massive error that took days to figure out. The solution was quite simple lucky. I had a file named dhcp.conf which had all of the configurations. But, dhcp reads dhcpd.conf which was empty. So all I had to do was copy what was in dhcp.conf into dhcpd.conf, and then delete dhcp.conf. After this fix I was able to start the service, and complete the lab. Switching to wks01 I switched the IPv4 to automatically assign an IP. Then I was able to release, and renew the IP in the adm account. After using wireshark to look at the packets I went back to the dhcpd.conf file, and added "max-lease-time 3600;". This line made the maximum lease time 1 hour.

When you capture the release and renewal of an IP in wireshark you will see 5 packets. They are Release, Discover, Offer, Request, and ACK. The first being the release of the IP. Then the DHCP discovers the PC the needs an IP. It then Offers a new IP. Gets a Request, and then the new IP is leased to the PC.