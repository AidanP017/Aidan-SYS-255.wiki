To change ports for an httpd web server, take the following steps:

* Open **/etc/httpd/conf/httpd.conf** with a text editor (vim or nano).
* * Where it says “Listen <Port #>”, change the port number to the desired value.
* * Save your changes and exit the text editor.
* Restart the web server: _systemctl restart httpd_
* Verify that the server is active: _systemctl status httpd_
* Add the new port to the firewall: _firewall-cmd –zone=public –add-port=#/tcp –permanent_
* Reload the firewall: _firewall-cmd –reload_
* Verify that the port has been added to the firewall: _firewall-cmd –list-all_
* Load the page in a browser by typing in the following: <IP Address of Web Server>:<Port #>
