# Scalable-Enterprise-Network-Architecture-VLAN-EIGRP-DHCP-DNS-HTTP-

##  Project Overview

This project demonstrates a scalable enterprise network built in Cisco Packet Tracer. The network includes multiple VLANs, dynamic routing using EIGRP, centralized DHCP configuration, DNS resolution, HTTP web hosting, and remote management using Telnet (VTY lines).

The objective was to simulate real-world enterprise communication between departments while ensuring proper segmentation, routing, and service accessibility.

---

##  Technologies Used

- VLAN Configuration  
- Inter-VLAN Routing  
- EIGRP (Enhanced Interior Gateway Routing Protocol)  
- DHCP (Dynamic Host Configuration Protocol)  
- DNS Server Configuration  
- HTTP Web Server  
- Telnet (VTY Line Configuration)  
- Cisco Router & Switch CLI  

---

## 🌐 Network Features

### 1️⃣ VLAN Segmentation

- Multiple VLANs created for departmental isolation  
- Access ports assigned appropriately  
- Trunk links configured between switches  

### 2️⃣ Dynamic Routing (EIGRP)

- EIGRP configured between routers  
- Automatic route advertisement  
- Verified using `show ip route`  

### 3️⃣ DHCP Configuration

- Automatic IP allocation for client devices  
- Proper default gateway and DNS assignment  

### 4️⃣ DNS & HTTP Server

- DNS A Record configured (`www.ab.in → 172.16.18.4`)  
- Web server hosted and accessed via browser  

### 5️⃣ Telnet Remote Access

- VTY line configuration enabled  
- Password authentication configured  
- Remote router login verified  

---

##  Testing & Verification

- Successful inter-VLAN communication using ICMP  
- EIGRP routes visible in routing table  
- DHCP IP assignment verified  
- Website accessible via domain name  
- Telnet login successful between routers  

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

