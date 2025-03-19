## PXE and Network Boot-Specific DHCP Options

| **Option Code** | **Name**                     | **Description** |
|---------------|--------------------------|----------------|
| **93**        | Client System Architecture | Specifies the client’s CPU/firmware type (e.g., BIOS/UEFI). |
| **94**        | Client Network Device      | Identifies the network interface type. |
| **97**        | UUID/GUID                  | Identifies the client's unique hardware UUID. |
| **128-135**   | PXE Vendor-Specific Options | Used by PXE boot firmware (rarely needed in MikroTik). |
