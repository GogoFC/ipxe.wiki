### PXE Boot Documentation

## 📌 DHCP Options

| **Option Code** | **Name**                           | **Description** |
|---------------|--------------------------------|----------------|
| **1**         | Subnet Mask                   | Specifies the client's subnet mask. |
| **3**         | Router (Default Gateway)      | Specifies the default gateway IP address. |
| **6**         | DNS Server                    | Specifies one or more DNS servers. |
| **15**        | Domain Name                   | Specifies the domain name for the client. |
| **66**        | TFTP Server Name              | Specifies the TFTP server IP or hostname. |
| **67**        | Boot File Name                | Defines the PXE boot file (e.g., `pxelinux.0`, `bootx64.efi`). |
| **93**        | Client System Architecture | Differentiates between BIOS and UEFI clients. |

🔗 [Full List of DHCP Options](DHCP-Options)

---

## 🔧 PXE Options

| **Option Code** | **Name**                     | **Description** |
|---------------|--------------------------|----------------|
| **93**        | Client System Architecture | Identifies PXE boot type (BIOS/UEFI/ARM). |
| **94**        | Client Network Device      | Identifies the network interface type. |
| **97**        | UUID/GUID                  | Identifies the client's unique hardware UUID. |
| **128-135**   | PXE Vendor-Specific Options | Used by PXE firmware (rarely needed in MikroTik). |

🔗 [Full PXE Option Codes](PXE-Options)

---

## 🎯 Arch Values

| **Value (Hex)** | **Architecture Type** |
|--------------|----------------------|
| `0x00000000` | Intel x86 BIOS (Legacy) |
| `0x00000006` | Intel x86 UEFI 32-bit |
| `0x00000007` | Intel x86 UEFI 64-bit |
| `0x00000009` | Intel x86 UEFI 64-bit (Secure Boot) |
| `0x0000000B` | ARM UEFI 32-bit |
| `0x0000000C` | ARM UEFI 64-bit |

🔗 [Full Architecture Values](Arch-Values)

---

## 🚀 iPXE Options

| **Option Code** | **Name**                     | **Description** |
|---------------|--------------------------|----------------|
| **175**       | iPXE Version              | Specifies iPXE client version. |
| **176**       | iPXE No-Prompt            | Forces iPXE to skip the boot menu. |
| **177**       | iPXE Boot URL             | Defines the boot script location (e.g., `http://192.168.88.254/boot.ipxe`). |

🔗 [Full iPXE Option Codes](iPXE-Options)

---

## 📜 PXE Boot Table

| **Architecture** | **Option 93 Value** | **Boot File (Option 67)** |
|----------------|----------------|----------------|
| Legacy BIOS (x86/x64) | `0x00000000` | `pxelinux.0` |
| UEFI 32-bit (x86) | `0x00000006` | `bootia32.efi` |
| UEFI 64-bit (x86_64) | `0x00000007` | `bootx64.efi` |
| UEFI 64-bit (x86_64 Secure Boot) | `0x00000009` | `bootx64.efi` |
| UEFI 32-bit (ARM) | `0x0000000B` | `bootarm.efi` |
| UEFI 64-bit (ARM64) | `0x0000000C` | `bootaa64.efi` |
| iPXE (HTTP Boot) | `0x00000007` (UEFI) or `0x00000000` (BIOS) | `http://192.168.88.254/boot.ipxe` |

🔗 [PXE Boot Process Table](PXE-Boot-Table)

---

## ⚙️ MikroTik Setup

### Step 1: Define DHCP Options
```bash
/ip dhcp-server option
add name=pxe-tftp-server code=66 value="'192.168.88.254'"

# BIOS (Legacy PXE Boot)
add name=pxe-arch-bios code=93 value=0x00000000
add name=pxe-boot-bios code=67 value="'pxelinux.0'"

# UEFI 32-bit
add name=pxe-arch-uefi32 code=93 value=0x00000006
add name=pxe-boot-uefi32 code=67 value="'bootia32.efi'"

# UEFI 64-bit
add name=pxe-arch-uefi64 code=93 value=0x00000007
add name=pxe-boot-uefi64 code=67 value="'bootx64.efi'"

# UEFI ARM 64-bit
add name=pxe-arch-arm64 code=93 value=0x0000000C
add name=pxe-boot-arm64 code=67 value="'bootaa64.efi'"

# iPXE (HTTP Boot)
add name=ipxe-script code=67 value="'http://192.168.88.254/boot.ipxe'"
