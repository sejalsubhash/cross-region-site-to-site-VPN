
# 🔐 AWS Site-to-Site VPN (Cross-Region VPC Connectivity)

## 📖 Project Description

This project demonstrates the design and implementation of a **secure Site-to-Site VPN connection between two AWS VPCs located in different regions** using IPSec.

The VPN enables **private, encrypted communication** between EC2 instances deployed in:
- **Mumbai Region (ap-south-1)**
- **Ohio Region (us-east-2)**

The setup uses AWS-native networking components along with **Libreswan (OpenSwan)** running on an EC2 instance as the **Customer Gateway**.

---

## 🎯 Project Objective

- Establish a secure IPSec tunnel between two AWS regions
- Enable private cross-region communication
- Validate connectivity using ICMP (ping)
- Understand real-world hybrid and multi-region networking

---

## 🏗️ Architecture Diagram

```mermaid
flowchart LR
    subgraph Mumbai["Mumbai Region (ap-south-1)"]
        MVPC["VPC<br/>10.0.0.0/16"]
        MSUB["Public Subnet<br/>10.0.0.0/20"]
        MEC2["EC2 Test Server<br/>(Mumbai)"]
        VGW["Virtual Private Gateway"]

        MVPC --> MSUB
        MSUB --> MEC2
        MVPC --> VGW
    end

    subgraph Ohio["Ohio Region (us-east-2)"]
        OVPC["VPC<br/>172.31.0.0/16"]
        OSUB["Public Subnet<br/>172.31.0.0/20"]
        OEC2["EC2 Test Server<br/>(Ohio)"]
        OPENSWAN["OpenSwan / Libreswan EC2<br/>(Customer Gateway)"]
        IGW["Internet Gateway"]

        OVPC --> OSUB
        OSUB --> OEC2
        OSUB --> OPENSWAN
        OVPC --> IGW
    end

    VGW ==>|"Encrypted IPSec Site-to-Site VPN"| OPENSWAN
````



## 🛠️ Services & Tools Used

* Amazon VPC
* Amazon EC2
* Virtual Private Gateway (VGW)
* Customer Gateway (CGW)
* Site-to-Site VPN
* Libreswan (OpenSwan)
* Ubuntu / Amazon Linux
* Route Tables & Security Groups

---

## 🌐 Network Details

### Mumbai Region (ap-south-1)

* VPC CIDR: `10.0.0.0/16`
* Subnet CIDR: `10.0.0.0/20`
* EC2 Instance: Test Server
* VPN Component: Virtual Private Gateway

### Ohio Region (us-east-2)

* VPC CIDR: `172.31.0.0/16`
* Subnet CIDR: `172.31.0.0/20`
* EC2 Instances:

  * Test Server
  * OpenSwan (Customer Gateway)

---

## 🚀 Implementation Steps

### Step 1: Create VPC in Mumbai

* Create VPC (10.0.0.0/16)
* Create public subnet
* Attach Internet Gateway
* Configure route table
* Launch EC2 test server

---

### Step 2: Create VPC in Ohio

* Create VPC (172.31.0.0/16)
* Create public subnet
* Attach Internet Gateway
* Launch EC2 test server
* Launch OpenSwan EC2 instance

---

### Step 3: Configure Customer Gateway

* Use public IP of OpenSwan EC2
* Routing type: Static

---

### Step 4: Create Virtual Private Gateway

* Create VGW in Mumbai
* Attach to Mumbai VPC

---

### Step 5: Create Site-to-Site VPN

* Attach VGW and CGW
* Configure static routes:

  * `10.0.0.0/16`
  * `172.31.0.0/16`
* Download VPN configuration file

---

### Step 6: Configure OpenSwan (Libreswan)

Install Libreswan:

```bash
# Ubuntu
sudo apt install libreswan -y

# Amazon Linux
sudo yum install libreswan -y
```

Enable IP forwarding:

```bash
sudo vi /etc/sysctl.conf
sudo sysctl -p
```

Configure IPSec:

* `/etc/ipsec.d/aws.conf`
* `/etc/ipsec.d/aws.secrets`

Start service:

```bash
sudo systemctl start ipsec
sudo systemctl status ipsec
```

---

## 🔍 Verification & Testing

From Mumbai EC2:

```bash
ping <Private-IP-of-Ohio-EC2>
```

From Ohio EC2:

```bash
ping <Private-IP-of-Mumbai-EC2>
```

✔ Successful ping confirms VPN tunnel is active.

---

## ⚠️ Troubleshooting

### Issue:

```
IKE DH algorithm 'modp1024' is not supported
```

### Fix:

Edit `/etc/ipsec.d/aws.conf`

```conf
ike=aes128-sha1;modp2048
phase2alg=aes128-sha1
```

Restart IPSec:

```bash
sudo systemctl restart ipsec
```

---

## 📚 Key Learnings

* AWS VPC & routing concepts
* IPSec VPN fundamentals
* Cross-region connectivity
* Libreswan configuration
* Troubleshooting encryption algorithms

---

## ✅ Project Outcome

* Secure Site-to-Site VPN established
* Encrypted cross-region communication verified
* Real-world enterprise networking scenario implemented

---

## 👩‍💻 Author

**Sejal Pawar**
AWS | DevOps | Cloud Networking

```
