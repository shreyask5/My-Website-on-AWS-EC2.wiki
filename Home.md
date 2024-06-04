# Project Documentation: Hosting a Website on AWS EC2

I am hosting a website on AWS EC2. The setup includes:

- **AWS EC2 Instance**: Ubuntu OS, t2.micro type, Mumbai region.
- **Security**: Configured security groups for SSH and public access.
- **Static IP**: Assigned an Elastic IP.
- **Servers**: Using Docker and Nginx for an HTTP server and reverse proxy, shifted away from using self-signed SSL certificates as they cause browsers to display warnings about the website being untrustworthy.
- **HTTPS**: Initially planned to switch to Caddy server for automatic HTTPS, but HTTPS is not supported for servers without a valid custom domain. Since my domain and IP are managed by Amazon, I cannot obtain an SSL certificate.

Future steps involve configuring Caddy fully and considering a custom domain for improved SSL management.

## Version 0.0 (03/06/2024)

### Overview

This document outlines the steps taken to host a website using AWS's EC2 instance. The project involves setting up an EC2 instance, configuring security groups, installing necessary software, and addressing challenges related to HTTPS.

<details>
  <summary><h3>Steps</h3></summary>

1. **Creating an AWS Account**
   - Registered for an AWS account to utilize Amazon Web Services for hosting the website.

2. **Configuring Security Groups**
   - Created Security Groups for the AWS EC2 instance to allow SSH access and public internet access.
   - Security rules include:
     - Allowing SSH connections on port 22.
     - Allowing HTTP traffic on port 80.
     - Allowing HTTPS traffic on port 443.

3. **Launching an EC2 Instance**
   - Launched an EC2 instance in the Mumbai region of AWS.
   - Selected Ubuntu as the operating system for the instance.
   - Chose a t2.micro instance type for its affordability and suitability for low-traffic websites.

4. **Assigning an Elastic IP**
   - Issued an Elastic IP to the EC2 instance to ensure a static IP address for consistent access.

5. **Setting Up Servers Using Docker and Nginx**
   - Deployed two servers within the instance:
     - **Website Server**: Using `http-server` to serve the website content.
     - **Reverse Proxy**: Configured using Docker and Nginx to handle HTTP and HTTPS traffic.
       - Implemented self-signed SSL certificates for HTTPS.
       - Addressed reverse proxy configuration to manage incoming traffic.

6. **Domain and HTTPS Challenges**
   - Currently, no custom domain is used. The static IP or domain provided by AWS is being used.
   - Explored options for enabling HTTPS:
     1. **Amazon Route 53**: Requires a user-owned domain for setup.
     2. **Let's Encrypt**: Requires a domain to issue free SSL certificates.
     3. **Self-Signed Certificates**: Causes browsers to flag the site as unsafe and does not provide proper SSL encryption.

7. **Switching to Caddy Server**
   - Decided to switch from Nginx to Caddy server due to its feature of automatic HTTPS.
   - Caddy simplifies the process of obtaining and renewing SSL certificates, providing a secure connection without extensive manual configuration.

</details>

### Current Configuration

- **Instance Type**: t2.micro
- **Operating System**: Ubuntu
- **Web Server**: Caddy (replacing Nginx for automatic HTTPS)
- **Static IP**: Assigned via AWS Elastic IP

### Challenges and Next Steps

- **HTTPS Implementation**: Need to fully configure Caddy for automatic HTTPS.
- **Domain Acquisition**: Consider obtaining a custom domain for better SSL certificate management and a more professional web presence.
- **Browser Warnings**: Address any browser warnings related to security and ensure a seamless user experience.

### Visual Representation

![Current Setup2](https://shreyask-website.s3.eu-north-1.amazonaws.com/github-images/Screenshot+2024-06-03+182744.png) ![Current Setup](https://shreyask-website.s3.eu-north-1.amazonaws.com/github-images/Screenshot+2024-06-03+182716.png)

### Conclusion

This project demonstrates the setup of a basic website hosted on AWS EC2, utilizing Docker and Nginx, and transitioning to Caddy for improved HTTPS support. Future improvements will focus on acquiring a custom domain and optimizing security configurations.

## Version 0.1 (04/06/2024)

### Overview

This update outlines the steps taken to transition from Nginx to Caddy for easier HTTPS implementation and the issues encountered with SSL certification due to the lack of a custom domain.

<details>
  <summary><h3>Steps</h3></summary>

1. **Stopping Nginx and Installing Caddy**
   - **Stopped Nginx**: As part of transitioning to Caddy, the existing Nginx service was stopped.
   - **Installing Caddy**:
     - Caddy was chosen due to its simplicity and features such as automatic HTTPS, HTTP/2 support, and easy configuration.
     - Installation steps for Caddy included:
       1. Adding the Caddy repository to the system.
       2. Installing Caddy using the package manager.
       3. Starting the Caddy service and configuring it to start on boot.

2. **Understanding Caddy's Automatic HTTPS**
   - Caddy simplifies the process of setting up HTTPS by automatically obtaining and renewing SSL certificates.
   - Caddy uses Let's Encrypt to issue SSL certificates, which requires ownership of a valid domain.

3. **Challenges with SSL Certification**
   - **Requirement of a Valid Domain**: Let's Encrypt, the service Caddy uses for automatic HTTPS, requires a valid domain name.
   - **Current Setup Limitations**: The website currently uses an Elastic IP and the default domain provided by AWS, which are not sufficient for obtaining SSL certificates from Let's Encrypt.
   - **SSL Certificate Options**: 
     - Since there is no custom domain, Let's Encrypt cannot issue SSL certificates for the current setup.
     - This limitation means that Caddy's automatic HTTPS feature cannot be fully utilized without acquiring a custom domain.

4. **Shifting Focus to HTTP**
   - **Abandoning HTTPS for Now**: Due to the limitations with SSL certification, the focus was shifted back to HTTP.
   - **Browser Defaults to HTTPS**: Noticed that most browsers default to HTTPS when entering a domain name. This resulted in errors because there was no valid SSL certificate.
   - **Redirecting HTTPS to HTTP**:
     - Configured the server to handle HTTPS requests by redirecting them to HTTP.
     - This workaround ensures that the website loads instantly without requiring users to manually change HTTPS to HTTP in the URL.

</details>

### Current Configuration

- **Instance Type**: t2.micro
- **Operating System**: Ubuntu
- **Web Server**: Reverted back to Nginx with a configuration to handle HTTPS requests and redirect to HTTP.
- **Static IP**: Assigned via AWS Elastic IP

### Challenges and Next Steps

- **Domain Acquisition**: Consider acquiring a custom domain for better SSL certificate management and a more professional web presence.
- **HTTPS Implementation**: Once a custom domain is acquired, reconfigure Caddy for automatic HTTPS.
- **User Experience**: Ensure that the user experience is seamless by addressing browser warnings and redirects.

### Conclusion

This update highlights the challenges encountered with SSL certification using Caddy and the decision to revert to HTTP due to the lack of a custom domain. Future improvements will focus on acquiring a custom domain and reconfiguring the server for HTTPS support.
