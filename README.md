# 🛡️ pfSense VirtualBox Segmentation Lab
### Deployed a dual-homed firewall to implement network segmentation and secure internal gateway services in a virtualized corporate environment.

## 📝 Project Overview
This project involved building a functional network security lab using **Oracle VirtualBox**. I deployed a **pfSense Community Edition** firewall to act as the primary gatekeeper, separating a "Public" WAN zone from a private "Corporate" LAN zone. 
By implementing strict network segmentation, I created an isolated environment where internal traffic is shielded from the host network while maintaining controlled outbound access through a dedicated gateway.

---

## 🛠️ Environments & Tools Used
- **Oracle VirtualBox** (Hypervisor)
- **pfSense CE 2.8.1** (FreeBSD-based Firewall)
- **Networking:** Bridged Adapters (WAN) & Internal Network (LAN)
- **Services:** DHCP Server, DNS, NAT, Static Routing

---

## 🚀 Step-by-Step Walkthrough

### 1. Provisioning the Virtual Hardware
Before installing the OS, I had to create the "building". I configured the VM with two distinct network interfaces to ensure traffic isolation.

![VirtualBox Ready](./img/virtualbox_and_iso_ready.png)
*Image 1: Initializing the VirtualBox environment and mounting the pfSense ISO.*

![OS Selection](./img/pfsense_OS_type_selection.png)
*Image 2: Defining the VM as a FreeBSD 64-bit instance.*

![Network Adapter 1](./img/network_zone_segmentation_adapter1.png)
*Image 3: Configured **Adapter 1** as **Bridged** to pull a live IP from my physical router (WAN).*

![Network Adapter 2](./img/network_zone_segmentation_adapter2.png)
*Image 4: Configured **Adapter 2** as an **Internal Network** (LAN) named `Internal_Zone`.*

---

### 2. System Installation & Disk Partitioning
After the initial setup, I booted the VM to install the pfSense kernel onto the virtual hard drive.

![Initial Boot](./img/firewall_initial_boot.png)
*Image 5: Successful boot into the pfSense installer.*

![Installation Agreement](./img/installation_agreement.png)
*Image 6: Accepting the standard Netgate/pfSense distribution notice.*

![Product Selection](./img/product_selection.png)
*Image 7: Selecting the Community Edition (CE) for the lab deployment.*

![Disk Selection](./img/disk_selection_confirmed.png)
*Image 8: Verifying the 16GB virtual disk (`ada0`) for the system installation.*

![Installation Confirmation](./img/final_installation_confirmation.png)
*Image 9: Final confirmation before formatting the virtual drive.*

![Progress Summary](./img/final_installation_progress_summary.png)
*Image 10: Successful completion of the base OS installation.*

---

### 3. Interface Mapping & Console Configuration
After the reboot, the technical work moved to the pfSense command-line interface (CLI). I had to manually tell the software which virtual adapter belonged to the WAN (front dooe) and which belonged to the LAN (back door).

![Interface Assignment](./img/interface_assignment.png)
*Image 11: Identifying the active interfaces (`em0` and `em1`).*

![Mapping Final](./img/interface_mapping_final.png)
*Image 12: Finalizing the logic: **em0 -> WAN** | **em1 -> LAN**.*

![Active Interfaces](./img/active_firewall_interfaces.png)
*Image 13: Verification that both interfaces are now active and recognized by the OS.*

---

### 4. Establishing the Gateway & DHCP Services
The final step was giving the internal network an identity and setting up the DHCP (aka the "welcome committee") to automate future "neighbor" onboarding.

![IP Setup](./img/lan_ip_and_dhcp_setup.png)
*Image 14: Assigning a Static IPv4 address (`192.168.1.1`) to the LAN gateway.*

![DHCP Config](./img/lan_configuration_complete.png)
*Image 15: Enabling the DHCP server with a pool of `.10` to `.100`.*

---

## 🏁 Final Status & Results

The firewall is now officially "Dual-Homed." It is successfully pulling an IP from my home network for the WAN side and providing a secure, private gateway for the LAN side.

![Final Console Status](./img/firewall_final_console_status.png)
*Image 16: The final console view showing the operational WAN/LAN status and the WebGUI URL.*

---

## 🛑 Challenges & Troubleshooting

**Issue 1: Adapter Mapping Confusion**
Initially, it was unclear which `em` adapter in pfSense corresponded to the "Bridged" vs "Internal" adapters in VirtualBox. 

**Solution:**
1. I went back into the VirtualBox **Network Settings** and checked the **MAC Addresses** for both adapters. 
2. I matched the MAC address suffix (`0F` for WAN and `1F` for LAN) so I could manually assign the interfaces in the console without using the "auto-detect" feature.

**Issue 2: The "Infinite Installer" Boot Loop**
After completing the installation, the VM rebooted and went straight back into the "Netgate Installer" menu instead of the pfSense OS.

**Solution:**
1. I had to manually **unmount the ISO** (the virtual disk) from the VirtualBox settings after the installation finished.
2. Once the "installer" disk was removed, I had to manually reset the VirtualBox so that it was forced to boot from the actual hard drive where the OS was just installed.

---

## 🧠 Lessons Learned
- **Network Segmentation:** I learned how to create a "virtual air-gap." Using an Internal Network ensures that even if I run malware on a future workstation VM, it cannot "leak" onto my physical home devices.
- **CLI Proficiency:** Setting up a firewall through a terminal before accessing the WebGUI is a critical skill for any network security professional.
- **The Planning:** Documentation helped a lot! Without tracking the IP range and adapter roles, it would've been hard to configure the firewall rules.

## 🚀 Next Steps
The infrastructure is ready. The next phase involves moving a **Corporate Workstation** (Windows 10 or Kali Linux) into the `Internal_Zone` to test firewall rules and monitor live traffic through the **pfSense WebGUI**.
