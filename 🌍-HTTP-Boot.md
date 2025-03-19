# 🌍 HTTP Boot (iPXE)

This guide explains how to **configure MikroTik to use HTTP-based PXE booting** instead of **TFTP**.

---

## ⚡ Step 1: Configure iPXE Boot via HTTP

To enable **iPXE booting over HTTP**, run the following commands on MikroTik:

```
/ip dhcp-server option
add name=ipxe-http code=67 value="'http://192.168.88.254/boot.ipxe'"
/ip dhcp-server network
set [find address=192.168.88.0/24] dhcp-option=ipxe-http
```

---

## ✅ Why Use HTTP Boot?
- 🚀 **Faster than TFTP**
- ⏳ **More reliable file transfers**
- 🔗 **Direct boot using iPXE** (without TFTP delays)
- 🌍 **Supports large boot images**

---

## 🔄 Step 2: Restart DHCP to Apply Changes

After configuring HTTP boot, restart the MikroTik DHCP service:

```
/ip dhcp-server restart
```

---

## 🔗 Related Topics
- **[🏟️ MikroTik Setup](MikroTik-Setup)**
- **[🔍 PXE Boot Table](PXE-Boot-Table)**
- **[🔄 Restart DHCP](Restart-DHCP)**