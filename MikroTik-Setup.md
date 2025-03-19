# 📟 MikroTik PXE Boot Setup

### Step 1: Define DHCP Options
```bash
/ip dhcp-server option
add name=pxe-tftp-server code=66 value="'192.168.88.254'"

# BIOS (Legacy PXE Boot)
add name=pxe-arch-bios code=93 value=0x00000000
add name=pxe-boot-bios code=67 value="'pxelinux.0'"

# UEFI 64-bit
add name=pxe-arch-uefi64 code=93 value=0x00000007
add name=pxe-boot-uefi64 code=67 value="'bootx64.efi'"
```

### Step 2: Assign Options to the DHCP Network

```
/ip dhcp-server network
set [find address=192.168.88.0/24] dhcp-option=pxe-tftp-server,pxe-boot-bios,pxe-boot-uefi64
```