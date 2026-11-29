NOTE: consider using 'ansible-galaxy install geerlingguy.security' instead

# 5minbootstrap

Bootstrap and secure your server in 5 minutes flat using Ansible on another Unix box you control, referred to as "yourmachine". On a minimal Debian install, you might have to run first  

	yourmachine$ apt-get update && apt-get install git ansible nano sshpass

A riff on http://www.consumedconsumer.org/2014/08/how-to-quickly-set-up-your-vps.html

## [obvious] Step 1: Set the root password, Step 2: fetch recipe

Run:

    yourmachine$ ssh root@server

Enter the initial root password from your hosting provider, then run (this is the only thing you might want to run on the remote server, but you don't really need to as the password is already given to you and the playbook will also update):

	root@server# passwd
	root@server# apt-get update && apt-get upgrade

[https://github.com/ibonobo/5minbootstrap/](https://github.com/ibonobo/5minbootstrap/)

    yourmachine ~$ git clone https://github.com/ibonobo/5minbootstrap.git
	yourmachine ~$ cd 5minbootstrap
(the above is quite obvious and may be skipped especially if you're not doing this for the first time)

## Step 3: Edit hosts.ini

Ansible needs to know about the servers you want to manage.  There is no fancy central database, just a text file with a list of
servers.  Oh, it's called an "inventory file."

Edit the `hosts.ini` that came with the repository.  Replace `127.0.0.1` with your IP address, and `:2222` with your SSH port.

    [newservers]
	127.0.0.1:2222
I have added here the settings for an outside SMTP (email) server so that your logs can get emailed to you. I use Mailgun as it provides 3000 monthly emails on its free tier, but you may change that to anything else you want.

## Step 4: Update the SSH public key.

    yourmachine ~/5minbootstrap$ cp ~/.ssh/id_dsa.pub ./ibonobo.pub

For simplicity I provided my public key in the repo.  Unless you want to grant me login access to your server, you probably want to change
that. :-)


## Step 5: Modify the playbook variables.

Modify the email accordingly as well as the passwords > bootstrap.yml


## Step 6: Run the playbook

If you are logging into a fresh Linode, or another system where you only have the `root` user, you need to run this command:

    yourmachine ~/5minbootstrap$ ansible-playbook -i hosts.ini bootstrap.yml --user root --ask-pass
(otherwise, on Vagrant, --ask-pass --sudo after .yml)

IB note: On a minimal Debian install I get this error.  
	"Using a SSH password instead of a key is not possible because Host Key checking is enabled and sshpass does not support this.  Please add this host's fingerprint to your known_hosts file to manage this host."  
To get key:  
	$ ssh-keyscan -t rsa server_ip >> ~/.ssh/known_hosts
That finally got the ball rolling, but then it hang at update, so when first logging in and changing password, an update+upg may be necessary.
	
## Step 7: Go get a cup of coffee because you're DONE.

I prefer hand-ground French pressed coffee myself.  Tea is also fine.


## IB TO DO:  
  
1. ADD / modify port + 45-44  
  
2. If you want logging, or more info, pass the -v flag to ansible-playbook on the command line and you'll see the stdout and stderr for each task executed:  
	$ ansible-playbook -v playbook.yaml  
Ansible also has built-in support for logging. Add the following lines to your ansible configuration file:  
	[defaults]  
	log_path=/path/to/logfile  
Ansible will look in several places for the config file:  
	1. ansible.cfg in the current directory where you ran ansible-playbook  
	2. ~/.ansible.cfg  
	3. /etc/ansible/ansible.cfg  
  
3. Some servers have the time zone off, which messes up the logs. To change the timezone interactively, do  
	$ dpkg-reconfigure tzdata  
to do it non-interactively (scripted), use in ansible  
	$ echo "US/Eastern" > /etc/timezone && dpkg-reconfigure -f noninteractive tzdata  
	
4. Regenerate SSHD keys
/bin/rm -v /etc/ssh/ssh_host_*

Sample outputs:

removed '/etc/ssh/ssh_host_dsa_key'
removed '/etc/ssh/ssh_host_dsa_key.pub'
removed '/etc/ssh/ssh_host_ecdsa_key'
removed '/etc/ssh/ssh_host_ecdsa_key.pub'
removed '/etc/ssh/ssh_host_ed25519_key'
removed '/etc/ssh/ssh_host_ed25519_key.pub'
removed '/etc/ssh/ssh_host_rsa_key'
removed '/etc/ssh/ssh_host_rsa_key.pub'
Step 2 – Debian or Ubuntu Linux Regenerate OpenSSH Host Keys
Now create a new set of keys on your SSHD server, enter:
dpkg-reconfigure openssh-server
service ssh restart
 on host machine: $ ssh-keygen -R remote-server-name-here

## Updated through PrplP
### Key Changes
#### Syntax Updates
Deprecated action: keyword removed — modern Ansible uses module names directly

Variable syntax — changed from $variable to {{ variable }} (Jinja2 template syntax, required since Ansible 2.x)

Fully qualified collection names — all modules now use FQCN like ansible.builtin.apt, ansible.posix.authorized_key

Added become: true at play level instead of using --sudo flag

#### Security Improvements
Added validate: parameter to sudoers modifications to prevent breaking sudo

Changed deploy user to NOPASSWD:ALL — since you're disabling password auth, sudo prompts would lock you out

SSH service name — changed from sshd to ssh (Debian/Ubuntu standard)

File modes — added explicit mode: parameters for security

#### Functional Fixes
$FILE() lookup — replaced with lookup('file', 'ibonobo.pub')

apt upgrade — changed from raw command to proper apt module with upgrade: dist

Ubuntu release — updated from lucid (10.04, EOL 2015) to focal (20.04 LTS)

Added changed_when: false to debconf command (it's idempotent but doesn't report state)

### How to run
#Initial bootstrap (as root with password):
ansible-playbook -i hosts.ini bootstrap.yml -u root -k

#Or with key-based root access:
ansible-playbook -i hosts.ini bootstrap.yml -u root

#After bootstrap, connect as deploy user:
ansible-playbook -i hosts.ini playbook.yml -u deploy
