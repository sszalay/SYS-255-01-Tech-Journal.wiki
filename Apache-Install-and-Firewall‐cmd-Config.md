Scott Szalay 

SYS-255-01

Apache Install and Firewall-cmd Config

The starting point should be your web server. Use the command "sudo yum install httpd". Once you have successfully installed httpd the next thing to do is configure the firewall-cmd. To do this you need to add HTTP, and HTTPS to the firewall. Use the command "firewall-cmd --add-service=http --permanent". For HTTPS do the same but swap the http. After you can enable, and start the httpd service. Now switch over to the workstation, and go onto the browser. Type in "http://your_webserver_name/". If everything is correct you should connect to the web page.