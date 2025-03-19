# 📡 DHCP Options

### **Common DHCP Options Used for PXE Booting**

| **Option Code** | **Name**                           | **Description** |
|---------------|--------------------------------|----------------|
| **1**         | Subnet Mask                   | Specifies the client's subnet mask. |
| **3**         | Router (Default Gateway)      | Specifies the default gateway IP address. |
| **6**         | DNS Server                    | Specifies one or more DNS servers. |
| **15**        | Domain Name                   | Specifies the domain name for the client. |
| **66**        | TFTP Server Name              | Specifies the TFTP server IP or hostname. |
| **67**        | Boot File Name                | Defines the PXE boot file (e.g., `pxelinux.0`, `bootx64.efi`). |
| **93**        | Client System Architecture    | Differentiates between BIOS and UEFI clients. |

[PXE Options](PXE-Options)
