Setting up a Node.js application on Linode involves several steps. Linode offers a variety of Linux distributions as well as the option to manually configure your server. Here's a overview of how to set up a basic Node.js application on Linode using Ubuntu as the operating system:

### Prerequisites:

Linode Account: You'll need a Linode account and a Linode instance to host your Node.js application.

SSH Access: Ensure you have SSH access to your Linode server. You can get this information from your Linode dashboard.

**Step 1: Create a Linode Instance**

- Log in to your Linode account.
- Click on "Create Linode" and follow the setup wizard. Choose the appropriate region, instance type, and operating system (Ubuntu is a popular choice for Node.js).
- Set up SSH key authentication during the creation process. This is more secure than using passwords.

Now the ubuntu OS Setup is done. 


**Step 2: SSH/Login into Your Linode Server**

Use an SSH client to connect to your Linode instance using the provided IP address and your private SSH key.

```
ssh your_username@your_server_ip

ssh root@123.42.65.154

```
Ubuntu OS is empty, so we need to install required application as follows


### Install the necessary software to the server

**Step 3: Update the System**

It's a good practice to update your system's package list and upgrade installed packages:

```
sudo apt update 
sudo apt upgrade
```

**Step 4: Install Node.js , npm, zip, unzip**

You can install Node.js and npm (Node Package Manager) using the following commands:

```
sudo apt install nodejs 
sudo apt install npm
sudo apt install zip 
sudo apt install unzip 
```

Verify the installation with: 

```
node -v npm -v

```

At initial the Ubuntu Linux server is empty , we need to create directory based on our need. 

**For app1**
- `mkdir -p /var/www/nodeapp1` 

**For app2**
- `mkdir -p /var/www/nodeapp2` 

Now, Two required folders are created 

**Server setup is completed.**


### Configure Firewall:

If you haven't already, configure your firewall to allow traffic to the ports your applications are running on. 
For example, if you're using UFW:

```
sudo ufw allow 3000
sudo ufw allow 5000
sudo ufw allow 9090

```

