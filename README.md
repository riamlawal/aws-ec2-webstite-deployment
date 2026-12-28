# aws-ec2-webstite-deployment

# AWS EC2 Website Deployment – Amazon Linux 2023 and Ubuntu

## Project Overview

This project demonstrates how to deploy a personal website on Amazon Web Services (AWS) using Amazon EC2 (Elastic Compute Cloud).

I deployed my CloudSec Portfolio website on two different Linux operating systems:

1. Amazon Linux 2023
2. Ubuntu Server

I explored two methods of deploying website files:

- **Method 1: Manual deployment** – editing the default website file on the EC2 instance and inserting my own HTML code.
- **Method 2: GitHub deployment** – cloning my GitHub repository onto the EC2 instance and copying the website files into the web server directory.

The project also helped me understand EC2 instance creation, SSH connectivity, security groups, Apache installation, Linux commands, and troubleshooting.

## Project Objectives

- Launch and configure an EC2 virtual machine.
- Understand the difference between Amazon Linux and Ubuntu.
- Connect to an EC2 instance using SSH / EC2 Instance Connect.
- Install and configure the Apache web server.
- Deploy a custom HTML website.
- Configure security group inbound rules.
- Access the website through its public IPv4 address.
- Document the deployment process and troubleshooting experience.

## AWS Services and Technologies Used

| Technology | Purpose |
|---|---|
| Amazon EC2 | Provides the virtual server |
| Amazon Linux 2023 | First operating system tested |
| Ubuntu Server | Second operating system tested |
| Apache | Hosts the website |
| Git | Retrieves website files from GitHub |
| GitHub | Stores website code and project documentation |
| Security Groups | Controls network traffic to the EC2 instance |
| SSH | Provides secure remote terminal access |
| HTML and CSS | Builds the portfolio website |

## Architecture

My deployment follows this basic architecture:

```text
                 My Computer
                      |
                      |
                AWS Management
                    Console
                      |
                      |
                 Amazon EC2
                      |
          -------------------------
          |                       |
    Amazon Linux 2023           Ubuntu
          |                       |
        Apache                  Apache
       (httpd)                (apache2)
          |                       |
          -------------------------
                      |
                Website Files
                      |
                CloudSec Portfolio
                      |
               HTTP – Port 80
                      |
                Web Browser
```

## Part 1: Creating the EC2 Instance

I used Amazon EC2 to create virtual machines that act as remote servers.

### Steps

1. Sign in to the AWS Management Console.
2. Open the EC2 service.
3. Select **Launch instances**.
4. Enter an instance name.
5. Choose the operating system:
   - Amazon Linux 2023 for the first deployment.
   - Ubuntu Server for the second deployment.
6. Select an eligible instance type.
7. Select or create an EC2 key pair.
8. Configure the network settings and security group.
9. Review the configuration and launch the instance.
10. Wait until the instance is running and its status checks pass.

**Important:** An EC2 instance can incur charges. Check the current pricing and your account's Free Tier eligibility before launching or keeping an instance running.

### Screenshot

![EC2 instance](screenshots/01-ec2-instance.png)

## Part 2: Configuring the Security Group

A security group acts as a virtual firewall for an EC2 instance. It determines which incoming connections are allowed.

I configured the following inbound rules.

| Type | Protocol | Port | Source | Purpose |
|---|---|---:|---|---|
| SSH | TCP | 22 | My IP address | Allows my computer to connect through SSH |
| SSH | TCP | 22 | AWS EC2 Instance Connect managed prefix list | Allows EC2 Instance Connect to reach the instance |
| HTTP | TCP | 80 | 0.0.0.0/0 | Allows visitors to access the website |
| HTTPS | TCP | 443 | 0.0.0.0/0 | Allows secure web traffic if HTTPS is configured |

### Understanding the SSH rules

This was one of the most important troubleshooting lessons in the project.

Initially, I configured SSH using only the **My IP** option. However, I experienced connection difficulties when attempting to connect through EC2 Instance Connect.

I then added another SSH rule by selecting the AWS-managed EC2 Instance Connect prefix list from the source dropdown.

The additional rule allowed the EC2 Instance Connect service to reach the instance.

My final configuration therefore included:

- An SSH rule for my own public IP address.
- An SSH rule for the AWS-managed EC2 Instance Connect prefix list for the selected AWS region.

The prefix list has a region-specific identifier. In my security group screenshot, it appeared as `pl-0e4bcff02b13bef1e`.

**Important security lessons:**

- Do not expose SSH to everyone using `0.0.0.0/0`.
- Restrict direct SSH access to your trusted IP address.
- Use the correct regional EC2 Instance Connect prefix list when connecting through that service.
- HTTP port 80 must be allowed for visitors to access a website over HTTP.
- Only open HTTPS port 443 when HTTPS is actually configured.

### Screenshot

![Security group inbound rules](screenshots/02-security-group-rules.png)

## Part 3: Deploying the Website on Amazon Linux 2023

Amazon Linux 2023 uses the `dnf` package manager. Its Apache package and service are named `httpd`.

### Step 1: Connect to the instance

Open EC2, select the Amazon Linux instance, and choose **Connect**.

I used EC2 Instance Connect to access the terminal.

The default Amazon Linux username is usually:

```bash
ec2-user
```

### Step 2: Update the system

```bash
sudo dnf update -y
```

This checks for and installs available package updates.

### Step 3: Install Apache

```bash
sudo dnf install httpd -y
```

This installs the Apache web server.

### Step 4: Start Apache

```bash
sudo systemctl start httpd
```

### Step 5: Enable Apache at startup

```bash
sudo systemctl enable httpd
```

This makes Apache start automatically when the server restarts.

### Step 6: Check Apache status

```bash
sudo systemctl status httpd
```

The expected result is:

```text
Active: active (running)
```

### Step 7: Deploy the website files

The default Apache website directory on Amazon Linux is:

```text
/var/www/html/
```

I placed my website's HTML file in this directory.

For example, I could create or edit the homepage with:

```bash
sudo nano /var/www/html/index.html
```

I then inserted my CloudSec Portfolio HTML code, saved the file, and exited the editor.

To save in Nano:

1. Press `Ctrl + O`.
2. Press `Enter`.
3. Press `Ctrl + X`.

### Step 8: Restart Apache

```bash
sudo systemctl restart httpd
```

### Step 9: Test the website

```bash
curl http://localhost
```

I then opened the instance's public IPv4 address in a web browser:

```text
http://YOUR-EC2-PUBLIC-IP
```

The website was accessible after the web server and security group were correctly configured.

### Screenshot

![Amazon Linux deployment](screenshots/03-amazon-linux-apache.png)

## Part 4: Deploying the Website on Ubuntu Server

I repeated the deployment process using Ubuntu to understand the differences between the two operating systems.

Ubuntu uses the `apt` package manager. Its Apache package and service are named `apache2`.

### Step 1: Connect to the Ubuntu instance

I opened the EC2 instance and connected using EC2 Instance Connect.

The default Ubuntu username is usually:

```bash
ubuntu
```

### Step 2: Update the package list

```bash
sudo apt update
```

This refreshes the list of available software packages.

### Step 3: Install Apache

```bash
sudo apt install apache2 -y
```

Apache was already installed on my instance when I checked, so the terminal confirmed that it was already the newest version.

### Step 4: Start Apache

```bash
sudo systemctl start apache2
```

### Step 5: Enable Apache at startup

```bash
sudo systemctl enable apache2
```

### Step 6: Verify Apache is running

```bash
sudo systemctl status apache2
```

The output confirmed:

```text
Active: active (running)
```

It also showed that the service was enabled.

### Screenshot

![Ubuntu Apache installation](screenshots/04-ubuntu-apache-installed.png)

![Ubuntu Apache running](screenshots/05-ubuntu-apache-running.png)

## Part 5: Two Methods of Deploying My Website on Ubuntu

I explored two ways of placing my CloudSec Portfolio files on the Ubuntu web server.

### Method 1: Manual deployment using Nano

This method involves editing the website file directly on the EC2 instance.

#### Step 1: Navigate to the Apache website directory

```bash
cd /var/www/html/
```

This directory contains the files Apache serves to website visitors.

#### Step 2: View the existing files

```bash
ls -la
```

Ubuntu initially displayed its default Apache welcome page.

#### Step 3: Edit the homepage

```bash
sudo nano index.html
```

I replaced the default Ubuntu Apache welcome-page HTML with my own CloudSec Portfolio HTML code.

#### Step 4: Save the changes

Inside Nano:

1. Press `Ctrl + O` to save.
2. Press `Enter` to confirm the filename.
3. Press `Ctrl + X` to exit.

#### Step 5: Test the website locally

```bash
curl http://localhost
```

#### Step 6: Open the website in a browser

I entered the Ubuntu EC2 instance's public IPv4 address:

```text
http://YOUR-UBUNTU-PUBLIC-IP
```

The CloudSec Portfolio website appeared instead of the default Ubuntu Apache page.

**Result:** Manual deployment was successful.

### Screenshot

![Live CloudSec Portfolio website](screenshots/06-ubuntu-website-homepage.png)

![CloudSec Portfolio sections](screenshots/07-ubuntu-website-sections.png)

### Method 2: Deploying from GitHub using Git

This method retrieves the website files from a GitHub repository instead of manually copying and pasting the HTML code.

#### Step 1: Install Git

```bash
sudo apt install git -y
```

#### Step 2: Verify Git installation

```bash
git --version
```

The terminal returned a Git version, confirming that Git was installed.

#### Step 3: Clone the GitHub repository

```bash
git clone https://github.com/riamlawal/aws-static-website-deployment.git
```

This downloads a copy of the repository onto the Ubuntu server.

#### Step 4: Navigate into the repository

```bash
cd ~/aws-static-website-deployment
```

#### Step 5: Inspect the repository files

```bash
ls -la
```

The repository contained:

- `README.md`
- `index.html`
- `screenshot/`

#### Step 6: Copy the website homepage into Apache's web directory

```bash
sudo cp index.html /var/www/html/index.html
```

This copies the website homepage into the directory Apache uses to serve the website.

#### Step 7: Set file permissions

```bash
sudo chmod 644 /var/www/html/index.html
```

This gives the file owner read and write access and allows other users to read it.

#### Step 8: Restart Apache

```bash
sudo systemctl restart apache2
```

#### Step 9: Test the deployment

```bash
curl http://localhost
```

Then open the EC2 public IPv4 address in a browser.

**Result:** This method allows website updates to be retrieved from GitHub without manually pasting the entire HTML document into Nano.

## Part 6: Amazon Linux vs Ubuntu

One of the main lessons from this project was understanding that both operating systems can host the same website, but their commands differ.

| Task | Amazon Linux 2023 | Ubuntu |
|---|---|---|
| Default username | `ec2-user` | `ubuntu` |
| Package manager | `dnf` | `apt` |
| Update packages | `sudo dnf update -y` | `sudo apt update` |
| Install Apache | `sudo dnf install httpd -y` | `sudo apt install apache2 -y` |
| Start Apache | `sudo systemctl start httpd` | `sudo systemctl start apache2` |
| Enable Apache | `sudo systemctl enable httpd` | `sudo systemctl enable apache2` |
| Check Apache | `sudo systemctl status httpd` | `sudo systemctl status apache2` |
| Restart Apache | `sudo systemctl restart httpd` | `sudo systemctl restart apache2` |
| Default web directory | `/var/www/html/` | `/var/www/html/` |

Although the commands and package names differ, both systems can run Apache and serve the same HTML website.

## Part 7: Errors Encountered and How I Debugged Them

This project involved troubleshooting several issues. Documenting these problems helped me understand how to diagnose deployment failures instead of simply repeating commands.

### Error 1: SSH connection problems

**Problem:** I initially configured SSH with only my own IP address as the source, but EC2 Instance Connect did not connect successfully.

**What I investigated:**

- The EC2 instance was running.
- The SSH inbound rule allowed TCP port 22 from my IP.
- I reviewed the security group's inbound rules.

**Solution:** I added the AWS-managed EC2 Instance Connect prefix list for the instance's region as another SSH source.

**Lesson:** SSH access through my own computer and SSH access through EC2 Instance Connect may require different source addresses. The appropriate inbound rule depends on the connection method.

### Error 2: Website timed out

**Problem:** The browser displayed a connection timeout when I tried to access the EC2 public IPv4 address.

**What I investigated:**

- Whether the instance was running.
- Whether Apache was running.
- Whether the security group allowed HTTP traffic.

**Solution:** I added an HTTP inbound rule:

```text
Type: HTTP
Protocol: TCP
Port: 80
Source: 0.0.0.0/0
```

After allowing HTTP traffic, the website became accessible.

**Lesson:** A running web server is not enough. The network must also allow visitors to reach it.

### Error 3: Apache service not found

**Problem:** I encountered an error stating that `httpd.service` could not be found.

**Cause:** I was using the Amazon Linux Apache service name on a different Linux distribution.

**Solution:** I checked the operating system and used the correct service name.

On Amazon Linux:

```bash
sudo systemctl status httpd
```

On Ubuntu:

```bash
sudo systemctl status apache2
```

**Lesson:** Always confirm the operating system before using installation or service commands.

### Error 4: Attempting to execute a directory

**Problem:** I entered:

```bash
/var/www/html/
```

The terminal returned:

```text
Is a directory
```

**Cause:** I entered a directory path as though it were a command.

**Solution:** I used:

```bash
cd /var/www/html/
```

Then I listed the files using:

```bash
ls -la
```

**Lesson:** Use `cd` to navigate into a directory.

### Error 5: Incorrect directory navigation

**Problem:** I initially tried:

```bash
cd /aws-static
```

and received a message that the directory did not exist.

**Solution:** After cloning the repository, I used its actual location:

```bash
cd ~/aws-static-website-deployment
```

**Lesson:** Check the directory name and location before navigating into it.

### Error 6: Default Ubuntu Apache page still displayed

**Problem:** After installing Apache, the browser displayed the Ubuntu Apache default welcome page rather than my own website.

**Cause:** Apache was still serving its default `index.html` file.

**Solution:** I replaced the default homepage with my own HTML code using:

```bash
sudo nano /var/www/html/index.html
```

I saved the file and refreshed the browser.

**Lesson:** Apache serves the homepage file in its configured web directory. Replacing the default page with the correct `index.html` deploys the custom website.

## Part 8: Final Verification

## Part 8: Final Verification – Localhost vs Public IPv4 Address

After deploying my website, I tested it in two different ways: using `localhost` from inside the EC2 instance and using the instance's public IPv4 address from my computer's web browser.

Understanding the difference between these two addresses is important when troubleshooting website deployment.

### 1. Testing with localhost

Inside my Ubuntu EC2 terminal, I ran:

```bash
curl http://localhost
```

**What does localhost mean?**

`localhost` refers to the server itself. In this project, it means the Ubuntu EC2 instance I was connected to.

This command checks whether Apache is running and serving website content locally.

If the command returns my website's HTML code, it confirms that the web server is responding locally.

**Important:** Localhost is not my public IP address. It is a local address used to communicate with the same machine.

### 2. Finding the EC2 public IPv4 address

To access my website over the internet, I needed the EC2 instance's public IPv4 address.

I found it by following these steps:

1. Open the AWS Management Console.
2. Navigate to EC2.
3. Select Instances.
4. Select the Ubuntu instance.
5. Locate the **Public IPv4 address** in the instance details.

The public IPv4 address identifies the instance for external network access.

### 3. Accessing the website through a browser

On my computer, I entered the following address in the browser:

```text
http://YOUR-EC2-PUBLIC-IP
```

For example, if the public IPv4 address were `12.34.56.78`, I would enter:

```text
http://12.34.56.78
```

I used the actual public IPv4 address displayed in my AWS console, not the example above.

The CloudSec Portfolio website appeared in the browser, confirming that it was accessible externally.

### 4. Difference between localhost and public IPv4

| Address | Where I use it | What it tests |
|---|---|---|
| `http://localhost` | Inside the EC2 terminal | Whether Apache serves the website locally |
| `http://YOUR-EC2-PUBLIC-IP` | My computer's web browser | Whether the website is accessible externally |

### 5. What if localhost works but the public IP does not?

If `curl http://localhost` works but the website does not open using the public IPv4 address, I should investigate the network configuration.

I would check:

- Whether the EC2 instance is running.
- Whether the instance has a public IPv4 address.
- Whether Apache is active.
- Whether the security group allows HTTP traffic on TCP port 80 from the intended visitors.
- Whether the instance's network configuration and subnet allow internet traffic.
- Whether the operating system firewall is blocking incoming HTTP connections.

For a publicly accessible HTTP website, the security group should normally include:

```text
Type: HTTP
Protocol: TCP
Port: 80
Source: 0.0.0.0/0
```

### 6. Important note about changing public IP addresses

An EC2 public IPv4 address can change when an instance is stopped and started again.

Therefore, if the website stops opening using an old IP address, I should return to the EC2 console and check the instance's current public IPv4 address.

An Elastic IP can be used when a persistent public IPv4 address is required, although associated AWS charges may apply.

### Final verification commands

For Ubuntu:

```bash
sudo systemctl status apache2
curl http://localhost
```

For Amazon Linux 2023:

```bash
sudo systemctl status httpd
curl http://localhost
```

Finally, I open the current public IPv4 address in my computer's browser to verify external access.

**Key lesson:** `localhost` tests the website from inside the EC2 server, while the public IPv4 address allows me to access the website from outside the server over the internet.

I used the following commands to verify the Ubuntu deployment:

```bash
sudo systemctl status apache2
```

```bash
curl http://localhost
```

I also opened the EC2 public IPv4 address in a browser and confirmed that my CloudSec Portfolio website appeared.

For Amazon Linux, the equivalent Apache status check is:

```bash
sudo systemctl status httpd
```

## Part 9: Security Considerations

During this project, I learned the importance of securing an EC2 web server.

- SSH access should be restricted to trusted IP addresses and the required AWS-managed connection source.
- Do not expose SSH port 22 to the entire internet.
- Allow public HTTP traffic only when the website is intended to be publicly accessible.
- Configure HTTPS before relying on port 443 for secure website access.
- Never upload private SSH keys (`.pem` files), AWS access keys, passwords, or other secrets to GitHub.
- Avoid publishing sensitive AWS account information in screenshots.
- Stop or terminate EC2 instances when they are no longer needed, after checking whether any associated resources or storage may still incur charges.

## What I Learned

By completing this project, I gained practical experience with:

1. Launching EC2 instances.
2. Connecting to remote Linux servers.
3. Understanding SSH and EC2 Instance Connect.
4. Configuring AWS security groups.
5. Installing and managing Apache.
6. Using Linux terminal commands.
7. Deploying HTML websites manually.
8. Deploying website files from GitHub.
9. Understanding the differences between Ubuntu and Amazon Linux.
10. Troubleshooting web server and network connectivity problems.

Most importantly, I learned that successful website deployment requires more than uploading HTML files. The operating system, web server, file location, security group, and network configuration must all work together.

## Project Screenshots

The `screenshots` folder contains evidence of the EC2 setup, Apache installation, security configuration, and live website.

## Conclusion

This project gave me practical experience deploying a website using two Linux distributions on AWS EC2.

I successfully deployed my CloudSec Portfolio website using Apache on Ubuntu and explored the equivalent deployment process on Amazon Linux 2023.

I also learned two approaches to deploying website files: manual editing directly on the server and retrieving files from GitHub.

The troubleshooting process helped me understand SSH access, security groups, web server services, Linux directory navigation, and HTTP connectivity.

This project is part of my ongoing cloud computing and cloud security learning journey.
