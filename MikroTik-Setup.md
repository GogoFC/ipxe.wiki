# 📟 MikroTik PXE Boot Setup

## ⚙️ Step 1: Define DHCP Options

### 📡 **Set TFTP & PXE Boot Options**
```bash
/ip dhcp-server option
# TFTP Server (Option 66)
add name=pxe-tftp-server code=66 value="'192.168.88.254'"

# BIOS (Legacy PXE Boot)
add name=pxe-arch-bios code=93 value=0x00000000
add name=pxe-boot-bios code=67 value="'pxelinux.0'"

# UEFI 32-bit (Intel x86)
add name=pxe-arch-uefi32 code=93 value=0x00000006
add name=pxe-boot-uefi32 code=67 value="'bootia32.efi'"

# UEFI 64-bit (Intel x86_64)
add name=pxe-arch-uefi64 code=93 value=0x00000007
add name=pxe-boot-uefi64 code=67 value="'bootx64.efi'"

# UEFI 64-bit Secure Boot (Intel x86_64)
add name=pxe-arch-uefi64-secure code=93 value=0x00000009
add name=pxe-boot-uefi64-secure code=67 value="'bootx64.efi'"

# UEFI 32-bit (ARM)
add name=pxe-arch-arm32 code=93 value=0x0000000B
add name=pxe-boot-arm32 code=67 value="'bootarm.efi'"

# UEFI 64-bit (ARM)
add name=pxe-arch-arm64 code=93 value=0x0000000C
add name=pxe-boot-arm64 code=67 value="'bootaa64.efi'"
```

## 🏗️ Step 2: Assign DHCP Options to the Network

```
/ip dhcp-server network
set [find address=192.168.88.0/24] \
    dhcp-option=pxe-tftp-server, \
                pxe-arch-bios, pxe-boot-bios, \
                pxe-arch-uefi32, pxe-boot-uefi32, \
                pxe-arch-uefi64, pxe-boot-uefi64, \
                pxe-arch-uefi64-secure, pxe-boot-uefi64-secure, \
                pxe-arch-arm32, pxe-boot-arm32, \
                pxe-arch-arm64, pxe-boot-arm64
```

