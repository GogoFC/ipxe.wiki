# 🔍 PXE Boot Table

### **PXE Boot Process (BIOS vs. UEFI)**

| **Architecture** | **Option 93 Value** | **Boot File (Option 67)** |
|----------------|----------------|----------------|
| Legacy BIOS (x86/x64) | `0x00000000` | `pxelinux.0` |
| UEFI 32-bit (x86) | `0x00000006` | `bootia32.efi` |
| UEFI 64-bit (x86_64) | `0x00000007` | `bootx64.efi` |
| UEFI 64-bit (x86_64 Secure Boot) | `0x00000009` | `bootx64.efi` |
| UEFI 32-bit (ARM) | `0x0000000B` | `bootarm.efi` |
| UEFI 64-bit (ARM64) | `0x0000000C` | `bootaa64.efi` |
| iPXE (HTTP Boot) | `0x00000007` (UEFI) or `0x00000000` (BIOS) | `http://192.168.88.254/boot.ipxe` |

### **How It Works**
1. **The PXE client sends a DHCP request**, including **Option 93 (Architecture Type)**.
2. **MikroTik or pfSense detects the client architecture** and sends the correct boot file:
   - **Legacy BIOS (x86/x64)** → `pxelinux.0`
   - **UEFI 32-bit (x86)** → `bootia32.efi`
   - **UEFI 64-bit (x86_64)** → `bootx64.efi`
   - **UEFI Secure Boot (x86_64)** → `bootx64.efi`
   - **UEFI 32-bit (ARM)** → `bootarm.efi`
   - **UEFI 64-bit (ARM64)** → `bootaa64.efi`
3. If **iPXE is installed**, the client will request **http://192.168.88.254/boot.ipxe**, skipping TFTP entirely.

### **Related Pages**
- [📜 PXE Options](PXE-Options)
- [📊 Arch Values](Arch-Values)
- [🚀 iPXE Options](iPXE-Options)
