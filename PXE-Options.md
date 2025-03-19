# 📜 PXE Options

### **Common PXE Boot-Specific DHCP Options**
| **Option Code** | **Name**                     | **Description** |
|---------------|--------------------------|----------------|
| **93**        | Client System Architecture | Identifies PXE boot type (BIOS/UEFI/ARM). |
| **94**        | Client Network Device      | Identifies the network interface type. |
| **97**        | UUID/GUID                  | Identifies the client's unique hardware UUID. |
| **128-135**   | PXE Vendor-Specific Options | Used by PXE firmware (rarely needed in MikroTik). |

[Arch Values](Arch-Values)
