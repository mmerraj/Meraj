Email Server on Local LAN

This project demonstrates setting up a fully functional **email server** on a local network using Linux. It includes configuration for **Postfix** (SMTP server) and **Dovecot** (IMAP/POP3 server) without relying on external domains. This setup is ideal for learning, testing, and documenting email server fundamentals.

---

Features

- SMTP server for sending emails (Postfix)
- IMAP/POP3 server for receiving emails (Dovecot)
- Local user accounts for sending and receiving emails
- LAN-based email communication
- Logs and configurations organized for easy reference

---

Requirements

- Linux VM (Kali, Ubuntu, or Debian-based)
- Postfix
- Dovecot
- Mail client (Thunderbird, Outlook, etc.)
- Root or sudo privileges

------Step-by-Step Procedure------

1. Install Required Packages

type these commands in the bash
sudo apt update
sudo apt install postfix dovecot-imapd dovecot-pop3d

2. Configure Postfix

Edit main.cf to set domain, hostname, and mailbox format. (the config file is posted in the configs dir) 
myhostname = localserver.lan
mydomain = localserver.lan
home_mailbox = Maildir/
inet_interfaces = all

3. Create User Accounts
sudo adduser superman
sudo adduser batman

4. Update Hosts File (LAN Only)

On your host PC, map VM IP to your local domain:

192.168.239.128  localserver.lan
192.168.239.128  mail.localserver.lan
192.168.239.128  smtp.localserver.lan

5. Test Email

I will be using Thunderbird (you can also use ooutlook):
IMAP server: mail.localserver.lan port 143
SMTP server: smtp.localserver.lan port 25
Username: superman or batman
Password: (the password you created for them when setting the account up)

6. Send the email

after sending the email you should see it in the mail box or the mail directory
<img width="1920" height="1080" alt="Screenshot (32)" src="https://github.com/user-attachments/assets/a8bac2ff-ed37-4f46-bae8-c50279cb2c9a" />

