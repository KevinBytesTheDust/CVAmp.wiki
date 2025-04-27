# Run on a Cloud Server

Offload all of CVAmp’s browser instances to a remote VPS so **your own PC stays free** for streaming, gaming or any other work. By running on a Windows Server 2022 machine in the cloud with RDP enabled, you avoid tying up CPU, RAM and network bandwidth locally—and your stream remains perfectly smooth.

![image](https://github.com/user-attachments/assets/d1100aa3-e180-43d2-b2de-ada4f4256092)

---

## ⭐ Recommended [Space Hosting Plans](https://clientarea.space-hosting.net/aff.php?aff=476)  

Each CVAmp browser instance uses **~300 MB** of RAM. Estimate your concurrent viewers by dividing total RAM by 0.3 GB.

| Plan               | Price (EUR/mo) | CPU Cores | RAM   | SSD NVMe | Est. Instances |
|--------------------|----------------|-----------|-------|----------|----------------|
| **R9-KVM-VPS-M+**  | € 19.99        | 4         | 8 GB  | 45 GB    | ~ 25           |
| **R9-KVM-VPS-L**   | € 39.99        | 8         | 16 GB | 80 GB    | ~ 50           |
| **R9-KVM-VPS-L++** | € 64.99        | 16        | 32 GB | 100 GB   | ~ 100          |

---

## How to Buy Your VPS  
_Fill in the blanks below with your chosen settings and links._

1. **Link:** Navigate to [our recommended Space Hosting provider](https://clientarea.space-hosting.net/aff.php?aff=476).
2. **Category:** Scroll down and select the _VPS & RDP Hosting_ section.
3. **Select Plan:** Select your plan based on your instance needs, see above. 
4. **Operating System:** Select _Windows Server 2022_ in the dropdown menu.
5. **Finish:** Complete the order.

---

## Connect via Remote Desktop

0. Use the IP and credentials from your order mail from [Space Hosting](https://clientarea.space-hosting.net/aff.php?aff=476).
1. On your Windows PC press **Win + R**, type `mstsc` → **Enter**  
2. In **Computer**, enter your VPS’s **public IP**  
3. Click **Connect**, then log in as **Administrator** with your credentials  
4. Accept any certificate/security prompts to start the session.  

---

## Configuration, Download & Run CVAmp

1. After connecting via RDP, close the Server Manager window.
1. Open the preinstalled Edge browser to:  
   `https://github.com/KevinBytesTheDust/CVAmp/releases`  
2. Download the latest `CVAmp_<version>_Windows.zip`  
3. Extract to the folder of your choice and add proxies to the proxy_list.txt.
4. Start CVAmp and spawn instances. In the task manager, monitor the CPU and RAM usage.

---

## Tips & Scaling

- **Monitor** Task Manager’s memory tab in your RDP session.  
- **Upgrade** to the next tier of [Space Hosting](https://clientarea.space-hosting.net/aff.php?aff=476) for more instances.  
