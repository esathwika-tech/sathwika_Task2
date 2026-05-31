# Task 2: Basic Firewall Configuration with UFW

## Objective

Set up a basic firewall using UFW (Uncomplicated Firewall) on a Linux system and configure firewall rules.

## Tool Used

* Ubuntu 24.04 (WSL)
* UFW (Uncomplicated Firewall)

## Installation

```bash
sudo apt update
sudo apt install ufw -y
```

## Configuration Commands

```bash
sudo ufw allow ssh
sudo ufw deny http
sudo ufw enable
sudo ufw status verbose
```

## Firewall Rules

* SSH (Port 22): Allowed
* HTTP (Port 80): Denied

## Verification

The firewall status was verified using:

```bash
sudo ufw status verbose
```

Output confirmed:

* Status: active
* 22/tcp ALLOW IN Anywhere
* 80/tcp DENY IN Anywhere

## Conclusion

UFW was successfully configured on Ubuntu. SSH access was permitted while HTTP traffic was blocked, demonstrating basic firewall configuration and rule management.
