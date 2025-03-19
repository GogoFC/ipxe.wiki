## PXE Boot Process (BIOS vs. UEFI)

| **Architecture** | **Option 93 Value** | **Boot File (Option 67)** |
|----------------|----------------|----------------|
| Legacy BIOS (x86/x64) | `0x00000000` | `pxelinux.0` |
| UEFI 32-bit (x86) | `0x00000006` | `bootia32.efi` |
| UEFI 64-bit (x86_64) | `0x00000007` | `bootx64.efi` |
| UEFI 64-bit (x86_64 Secure Boot) | `0x00000009` | `bootx64.efi` |
| UEFI 32-bit (ARM) | `0x0000000B` | `bootarm.efi` |
| UEFI 64-bit (ARM64) | `0x0000000C` | `bootaa64.efi` |
| iPXE (HTTP Boot) | `0x00000007` (UEFI) or `0x00000000` (BIOS) | `http://192.168.88.254/boot.ipxe` |

---

## MikroTik DHCP Configuration for PXE Boot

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

# UEFI 64-bit Secure Boot
add name=pxe-arch-uefi64-secure code=93 value=0x00000009
add name=pxe-boot-uefi64-secure code=67 value="'bootx64.efi'"

# UEFI ARM 32-bit
add name=pxe-arch-arm32 code=93 value=0x0000000B
add name=pxe-boot-arm32 code=67 value="'bootarm.efi'"

# UEFI ARM 64-bit
add name=pxe-arch-arm64 code=93 value=0x0000000C
add name=pxe-boot-arm64 code=67 value="'bootaa64.efi'"

# iPXE (HTTP Boot)
add name=ipxe-script code=67 value="'http://192.168.88.254/boot.ipxe'"
add name=ipxe-version code=175 value="'iPXE'"
