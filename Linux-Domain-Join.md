Scott Szalay

SYS-255-01

Linux Domain Join

In order to join a machine to the domain you need to complete a few things. First make sure you have your machine set up with an IP, Subnet mask, Default gateway, and the search domain should be the name of the domain that you are trying to join. Then next you should go onto the AD server. In there make a A, and PTR record for the machine that you are adding to the domain. Then finally, check to make sure that you are connect to the domain, and ping other machines to make sure everything is working.