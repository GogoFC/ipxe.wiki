## DHCP Option Codes for PXE Boot

| **Option Code** | **Name**                           | **Description** |
|---------------|--------------------------------|----------------|
| **1**         | Subnet Mask                   | Specifies the client's subnet mask. |
| **3**         | Router (Default Gateway)      | Specifies the default gateway IP address. |
| **6**         | DNS Server                    | Specifies one or more DNS servers. |
| **15**        | Domain Name                   | Specifies the domain name for the client. |
| **28**        | Broadcast Address             | Defines the local network broadcast address. |
| **44**        | WINS Servers                  | Specifies WINS (NetBIOS) name servers. |
| **51**        | Lease Time                    | Defines the DHCP lease duration in seconds. |
| **53**        | DHCP Message Type             | Defines the type of DHCP packet (e.g., Discover, Offer, Request). |
| **54**        | DHCP Server Identifier        | Specifies the IP address of the DHCP server. |
| **55**        | Parameter Request List        | Specifies requested options in a DHCP request. |
| **57**        | Maximum DHCP Message Size     | Specifies the max DHCP message size a client can accept. |
| **58**        | Renewal Time (T1)             | Specifies the time until the lease should be renewed. |
| **59**        | Rebinding Time (T2)           | Specifies the time until lease rebinding occurs. |
| **66**        | TFTP Server Name              | Specifies the TFTP server IP or hostname. |
| **67**        | Boot File Name                | Defines the PXE boot file (e.g., `pxelinux.0`, `bootx64.efi`). |
| **69**        | TFTP Server Address           | Specifies the TFTP server's IP address (alternative to 66). |
| **77**        | User Class                    | Used to classify DHCP clients (often for PXE boot policies). |

---

## PXE and Network Boot-Specific DHCP Options

| **Option Code** | **Name**                     | **Description** |
|---------------|--------------------------|----------------|
| **93**        | Client System Architecture | Specifies the client’s CPU/firmware type (e.g., BIOS/UEFI). |
| **94**        | Client Network Device      | Identifies the network interface type. |
| **97**        | UUID/GUID                  | Identifies the client's unique hardware UUID. |
| **128-135**   | PXE Vendor-Specific Options | Used by PXE boot firmware (rarely needed in MikroTik). |

---

## Client System Architecture Values (Option 93)

| **Value (Hex)** | **Architecture Type** |
|--------------|----------------------|
| `0x00000000` | Intel x86 BIOS (Legacy) |
| `0x00000006` | Intel x86 UEFI 32-bit |
| `0x00000007` | Intel x86 UEFI 64-bit |
| `0x00000009` | Intel x86 UEFI 64-bit with Secure Boot |
| `0x0000000B` | ARM UEFI 32-bit |
| `0x0000000C` | ARM UEFI 64-bit |

If you are **booting only UEFI x86_64**, use `0x00000007`.

---

## iPXE-Specific DHCP Options

| **Option Code** | **Name**                     | **Description** |
|---------------|--------------------------|----------------|
| **175**       | iPXE Version              | Specifies iPXE client version. |
| **176**       | iPXE No-Prompt            | Forces iPXE to skip the boot menu. |
| **177**       | iPXE Boot URL             | Defines the boot script location (e.g., `http://192.168.88.254/boot.ipxe`). |

