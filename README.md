# Scalable-Enterprise-Network-Architecture-VLAN-EIGRP-DHCP-DNS-HTTP-

## 📌 Project Overview

This project demonstrates a large-scale enterprise network built in Cisco Packet Tracer. The topology consists of:

- 4 Routers  
- 14 Switches (7 distribution/client switches + 7 access switches)  
- Centralized Server Infrastructure  
- 33 VLAN Networks  

The network implements VLAN segmentation, inter-VLAN routing, dynamic routing using EIGRP, centralized DHCP configuration, DNS resolution, HTTP web hosting, and remote management using Telnet (VTY lines).

All routers are remotely accessible via Telnet for administrative control.

The objective was to simulate real-world enterprise communication between multiple departments while ensuring scalability, segmentation, routing efficiency, and service accessibility across 33 VLAN networks.

---

## 🛠 Technologies Used

- VLAN Configuration (33 VLAN Networks)  
- Inter-VLAN Routing  
- EIGRP (Enhanced Interior Gateway Routing Protocol)  
- DHCP (Dynamic Host Configuration Protocol)  
- DNS Server Configuration  
- HTTP Web Server  
- Telnet (VTY Line Configuration for Remote Management)  
- Cisco Router & Switch CLI  

---

## 🌐 Network Features

### 1️⃣ Large-Scale VLAN Segmentation

- 33 VLANs created for departmental and logical segmentation  
- 14 switches deployed for structured access and distribution  
- Access and trunk ports configured appropriately  
- Traffic isolation between multiple network segments  

### 2️⃣ Dynamic Routing (EIGRP)

- EIGRP configured across 4 routers  
- Automatic route advertisement between VLAN networks  
- Verified using `show ip route`  
- Ensured scalable and efficient inter-network communication  

### 3️⃣ Centralized DHCP Configuration

- Automatic IP allocation for all VLAN networks  
- Proper default gateway and DNS assignment  
- Reduced manual configuration overhead  

### 4️⃣ DNS & HTTP Services

- DNS A Record configured (`www.ab.in → 172.16.18.4`)  
- Web server hosted within server VLAN  
- Domain-based access verified through browser  

### 5️⃣ Remote Router Management

- VTY line configuration enabled on all 4 routers  
- Password-based Telnet authentication configured  
- Remote administrative access successfully tested  

---

## 🧪 Testing & Verification

- Successful communication across 33 VLAN networks  
- EIGRP routes visible for all remote networks  
- DHCP IP assignment verified across multiple VLANs  
- Website accessible via domain name resolution  
- Remote Telnet login verified on all routers

---

##  Screenshots

### 🔹 Network Topology  
<img width="1829" height="635" alt="Screenshot 2026-02-20 221733" src="https://github.com/user-attachments/assets/0849c16c-ee62-4c64-8b20-5d3535f929b6" />


### 🔹 VLAN Configuration (`show vlan`)  
<img width="1064" height="997" alt="Screenshot 2026-02-20 171249" src="https://github.com/user-attachments/assets/bfc52e52-f345-4b95-a0f6-f73ed31f751c" />


### 🔹 EIGRP Routing Table  (Part 1)
<img width="1066" height="985" alt="Screenshot 2026-02-20 171047" src="https://github.com/user-attachments/assets/eb46f9ca-644d-49ea-94fa-789b874b0982" />


### 🔹 EIGRP Routing Table (Part 2)
<img width="1073" height="987" alt="Screenshot 2026-02-20 171114" src="https://github.com/user-attachments/assets/cf2ff872-0c70-4a3c-9266-dfee5e679d36" />


### 🔹 EIGRP Routing Table (Part 3)
<img width="1051" height="965" alt="Screenshot 2026-02-20 171128" src="https://github.com/user-attachments/assets/2fde1044-8708-4dad-b960-756757e80141" />


### 🔹 Telnet VTY Configuration 
<img width="1053" height="995" alt="Screenshot 2026-02-20 220842" src="https://github.com/user-attachments/assets/ac78f430-6d08-48ba-9267-fbb438d09d23" />


### 🔹 Telnet Sucessful Access  
<img width="1119" height="978" alt="Screenshot 2026-02-20 221215" src="https://github.com/user-attachments/assets/d614e684-9c5a-4a99-8375-f26da250f3d2" />


### 🔹 DHCP IP Assignment  
<img width="1067" height="1003" alt="Screenshot 2026-02-20 171314" src="https://github.com/user-attachments/assets/67827055-3054-4e88-bed2-b03efb919931" />


### 🔹 DNS A Record Configuration  
<img width="1061" height="999" alt="Screenshot 2026-02-20 171334" src="https://github.com/user-attachments/assets/b1b55f23-4c66-42e6-ab94-2f66fd442caa" />


### 🔹 HTTP Web Access  
<img width="1119" height="1004" alt="Screenshot 2026-02-20 222414" src="https://github.com/user-attachments/assets/f2f35a7f-1cbc-407a-a1ec-1ff03d6070ce" />


### 🔹 Successful Ping Test  
<img width="1130" height="1008" alt="Screenshot 2026-02-20 222254" src="https://github.com/user-attachments/assets/979d1949-b0bf-4704-9dac-58f153d94ea2" />


### 🔹 Router CLI Configuration  
<img width="906" height="101" alt="Screenshot 2026-02-20 222043" src="https://github.com/user-attachments/assets/71f40665-99fa-474d-84d7-d15c218194ea" />


---

##  Skills Demonstrated

- Enterprise Network Design  
- VLAN Segmentation  
- Dynamic Routing Implementation  
- Network Service Configuration  
- Troubleshooting & Verification  
- CLI-Based Configuration  

---

## 📂 Tools Used

- Cisco Packet Tracer  

