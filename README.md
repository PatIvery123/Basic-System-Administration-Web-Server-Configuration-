# ⚙️ Basic System Administration & Web Server Configuration Lab

In this lab, we'll look at basic system administration, such as package management, service configuration, and web server installation. The goal is to become familiar with standard tools and instructions for managing software and system configurations, as well as improving the security and functionality of our server. We'll start by managing software packages with the apt-get package manager, then install and configure Figlet to generate ASCII banners, and finally set up a web server (Lighttpd) to host a simple webpage. In addition, we explored advanced server setups such as operating the web server on a non-standard port, customizing server banners, and applying firewall rules. By the end of the lab, we obtained hands-on experience with system administration, package management, and web server configuration.

First, I searched for an addon allowing us to create large banners using the command `apt-cache search figlet`. I then installed the Figlet addon using `sudo apt-get install figlet`, which allows us to create larger-than-normal banners. After installation, I created a large banner of my name using `figlet Pat`.

For the next step, we needed to make the Figlet banner appear automatically whenever a new terminal was opened. I saved the Figlet banner to a file using `figlet Pat > ~/banner.txt`, then edited my terminal startup file with `nano ~/.zshrc`. At the bottom of the `.zshrc` file, I added `cat ~/banner.txt` and saved the file. Now, whenever a new terminal session is opened, the banner displays automatically. After testing, I uninstalled Figlet using `sudo apt-get remove figlet`.

Next, I installed the Lighttpd web server using `sudo apt-get install lighttpd`. To verify installation, I opened Firefox and navigated to `http://localhost`. I then navigated to the web root directory using `cd /var/www/html` and edited the default HTML page with `sudo nano index.html`, creating a custom webpage.

For the first challenge, I configured the web server to run on a non-standard port. I opened the Lighttpd configuration file using `sudo nano /etc/lighttpd/lighttpd.conf` and changed the server port to `server.port = 8080`. After saving the file, I verified the web server was running correctly by visiting `http://localhost:8080`.

For the second challenge, I installed UFW using `sudo apt install ufw` and created a firewall rule to block all access to port 8080 using `sudo ufw deny 8080`. This restricted access and demonstrated basic server security configuration.

In conclusion, this lab explored both basic and advanced system administration tasks, including package management, service configuration, and web server installation. I successfully set up a Lighttpd web server, created a simple webpage, configured it on a non-standard port, customized server banners, and applied firewall rules to control access. This lab provided valuable hands-on experience in managing software, securing servers, and configuring web services.

<img width="975" height="226" alt="image" src="https://github.com/user-attachments/assets/b42f6e35-007b-4705-a760-4642e03887c6" />


<img width="330" height="217" alt="image" src="https://github.com/user-attachments/assets/7a863e46-7595-41d3-b754-3da39e939f19" />

<img width="327" height="281" alt="image" src="https://github.com/user-attachments/assets/8f5aca01-5b6f-4fe5-8f8f-1a64afc1f1b3" />

<img width="805" height="225" alt="image" src="https://github.com/user-attachments/assets/5b3af2ed-5d17-46d4-a432-5228f30292c2" />


<img width="844" height="267" alt="image" src="https://github.com/user-attachments/assets/405bc360-551a-4dce-96e6-92c0ae4cd900" />

<img width="681" height="558" alt="image" src="https://github.com/user-attachments/assets/d167ab3d-cda9-4ccd-8bd1-e75503ac9d2a" />


<img width="430" height="71" alt="image" src="https://github.com/user-attachments/assets/7933d363-cdaf-4b38-9a39-dcb460573bff" />

<img width="608" height="403" alt="image" src="https://github.com/user-attachments/assets/dcd47063-2901-4654-9c6c-d01e73940509" />


<img width="975" height="765" alt="image" src="https://github.com/user-attachments/assets/619b6fb2-5fb3-4fa1-9f7a-b3afcd9a2e93" />

