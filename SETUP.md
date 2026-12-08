# Set up Drishyam CTF in VirtualBox

Use an x86-64 computer with [Oracle VirtualBox](https://www.virtualbox.org/wiki/Downloads), enough memory to give the guest 4 GB, and at least 12 GiB of free disk space. The VM needs no internet connection to play.

## 1. Verify the download

Download `Drishyam-CTF.ova` and `SHA256SUMS.txt` from the [GitHub release](https://github.com/JijoShibu/Drishyam-CTF-VM/releases/tag/v1.0.0). Keep the two files in the same folder. Use a terminal in that folder.

On Windows, run this in PowerShell and compare the result with the first value in `SHA256SUMS.txt`. Uppercase and lowercase letters count as the same hash.

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath .\Drishyam-CTF.ova).Hash
```

On Linux, run `sha256sum -c SHA256SUMS.txt`. On macOS, run `shasum -a 256 -c SHA256SUMS.txt`. If the hashes differ, download the OVA again before importing it.

## 2. Import and isolate the VM

1. In VirtualBox Manager, choose **Import** and select `Drishyam-CTF.ova`. Keep the default 2 CPUs and 4 GB of memory. Finish the import and leave the VM powered off.
2. In VirtualBox’s **Network** tool, make sure a host-only network exists and its DHCP server is enabled. Create one if needed. See [Oracle’s host-only networking guide](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html) for the host-specific options.
3. Select the imported VM and open **Settings → Network → Adapter 1**. Change **Attached to** from **Bridged Adapter** to **Host-only Adapter**. On hosts that show **Host-only Network**, use that option. Select the host-only network you checked in the previous step.
4. Make sure **Cable Connected** is on and any other network adapters are disabled. If you use a separate player VM, connect it to the same host-only network.

## 3. Open the challenge

Start the imported VM. Give it a minute to request an address from the host-only DHCP server. Look up its lease using the MAC address shown in **Settings → Network → Adapter 1 → Advanced**.

For example, on Windows, use the adapter name and MAC address shown on your computer.

```powershell
$VBoxManage = "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe"
& $VBoxManage dhcpserver findlease `
  --interface "VirtualBox Host-Only Ethernet Adapter" `
  --mac-address "08:00:27:00:00:00"
```

On Linux or macOS, run `VBoxManage list dhcpservers` to find the host-only server’s network name. Use `VBoxManage dhcpserver findlease --network "NETWORK NAME" --mac-address "VM MAC ADDRESS"` to find the lease.

Open `http://VM-IP/` in a browser on your host or player VM. Replace `VM-IP` with the address from the lease. Start with the landing page. You can take a VirtualBox snapshot before you begin if you want an easy reset point.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Import fails | Check the SHA-256 hash and free disk space. Use the `.ova` file directly in VirtualBox. |
| The lease is missing | Check that the VM is running, Adapter 1 is on the right host-only network, **Cable Connected** is on, and that network’s DHCP server is enabled. Check the VM MAC address, then wait a minute and retry. |
| The page does not load | Confirm the IP, use `http://`, and check that your player VM shares the host-only network. |
