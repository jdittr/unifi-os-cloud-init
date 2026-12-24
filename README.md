# UniFi OS Server in a VM with cloud-init

Runs [UniFi OS Server](https://ui.com/download/releases/unifi-os-server) in its own KVM virtual machine, based on the Ubuntu 26.04 LTS cloud image. cloud-init does the whole setup on first boot.

Loosely based on the [Crosstalk Solutions guide](https://www.crosstalksolutions.com/complete-unifi-os-server-installation-on-linux-best-practices/).

| File | Purpose |
| --- | --- |
| `user-data` | User, packages, swap, firewall and UniFi OS Server installation (comments are in German) |
| `meta-data` | Instance ID and hostname |

On first boot, the VM:

- installs updates and Podman
- creates a 2 GB swap file
- enables UFW with the ports UniFi needs
- downloads the latest UniFi OS Server from Ubiquiti's firmware API, checks its SHA-256 sum and installs it

## Requirements

- A Linux host with KVM and libvirt
- 2 vCPUs, 4 GB RAM and 50 GB of disk for the VM
- A wired network connection on the host

On a Debian or Ubuntu host:

```bash
sudo apt install -y virtinst libvirt-daemon-system qemu-system-x86 qemu-utils cloud-image-utils
```

## 1. Personalise the configuration

This is a template. Edit a copy in `local/`, which git ignores:

```bash
git clone https://github.com/jdittr/unifi-os-cloud-init.git
cd unifi-os-cloud-init
mkdir -p local
cp user-data meta-data local/
```

In `local/user-data`, change every place marked `ANPASSEN` ("adjust"):

- **SSH key:** put your public key under `unifiadmin`. Password login is disabled, so without a key you cannot log in.
- **`fqdn`:** the name of your server.
- **`ADMIN_NETS`:** the networks allowed to reach SSH and the web UI. The default is all private ranges. Narrow it to your LAN.

## 2. Prepare the disk and seed ISO

```bash
wget https://cloud-images.ubuntu.com/resolute/current/resolute-server-cloudimg-amd64.img

sudo cp resolute-server-cloudimg-amd64.img /var/lib/libvirt/images/unifi.qcow2
sudo qemu-img resize /var/lib/libvirt/images/unifi.qcow2 50G

cloud-localds local/seed.iso local/user-data local/meta-data
sudo cp local/seed.iso /var/lib/libvirt/images/unifi-seed.iso
```

Don't skip the resize. The image is too small for the installation as it comes.

The `amd64v3` image also works if the CPU supports x86-64-v3. To check:

```bash
/lib64/ld-linux-x86-64.so.2 --help | grep x86-64-v3
```

## 3. Create the VM

This connects the VM directly to the host's network card (macvtap), so it gets its own IP address on the LAN:

```bash
IFACE=$(ip route show default | awk '{print $5; exit}'); echo "$IFACE"

sudo virt-install \
  --name unifi \
  --memory 4096 \
  --vcpus 2 \
  --cpu host-passthrough \
  --import \
  --disk path=/var/lib/libvirt/images/unifi.qcow2,format=qcow2,bus=virtio \
  --disk path=/var/lib/libvirt/images/unifi-seed.iso,device=cdrom \
  --network type=direct,source="$IFACE",source_mode=bridge,model=virtio \
  --osinfo detect=on,require=off \
  --graphics none \
  --autostart \
  --noautoconsole
```

A warning about falling back to the `generic` OS is harmless.

### Network notes

- **With macvtap, the host and the VM cannot reach each other.** Use another device on the LAN for SSH and the web UI.
- **macvtap usually doesn't work over Wi-Fi.**
- **If the host already has a LAN bridge,** use `--network bridge=br0,model=virtio` with your bridge's name. The host can then reach the VM too.
- **Don't use libvirt's `default` network (`virbr0`).** It uses NAT, so UniFi devices on the LAN cannot reach the server.

## 4. Follow the installation

From the host:

```bash
sudo virsh console unifi                    # leave with Ctrl+]
sudo virsh domiflist unifi                  # MAC address, for a DHCP reservation
sudo virsh domifaddr unifi --source agent   # IP address, once the guest agent runs
```

Inside the VM (`ssh unifiadmin@<VM-IP>` from another device):

```bash
cloud-init status --wait --long
sudo tail -f /var/log/cloud-init-output.log
```

The VM may reboot once at the end if an update requires it. Then open `https://<VM-IP>:11443` and accept the certificate warning. Reserve the IP address in your DHCP server so that devices can always find the UniFi server.

## Firewall

| Port | Purpose | Allowed from |
| --- | --- | --- |
| 22/tcp | SSH | `ADMIN_NETS` |
| 11443/tcp | Web UI | `ADMIN_NETS` |
| 8080/tcp | Device inform | anywhere |
| 3478/udp | STUN | anywhere |
| 10001/udp, 10003/udp | Device discovery | anywhere |
| 6789/tcp | Speed test | anywhere |
| 5514/udp | Syslog | anywhere |
| 28082/tcp | Packet captures and support files | anywhere |

Rules for the guest portal (8444/tcp, 8880-8882/tcp) and UXG traffic flows (5671/tcp) are included but commented out. See Ubiquiti's [port reference](https://help.ui.com/hc/en-us/articles/218506997).

## Troubleshooting

- **The installation failed:** read `/var/log/cloud-init-output.log`, then run `sudo /usr/local/sbin/setup-uosserver` again. It is safe to repeat.
- **`Cannot get interface MTU on 'br0'`:** the host has no bridge with that name. Use the macvtap command above.
- **The web UI connects but hangs:** check `systemctl status uosserver` and `sudo ss -tulnp`. One user [reported this](https://community.ui.com/releases/UniFi-OS-Server-5-1-37/ca9003ca-2c3f-42e6-9a1c-0a4f8edc0854) for version 5.1.37 on Ubuntu 26.04 and worked around it with pasta's `--no-splice` option.

## Changing the configuration or starting over

cloud-init applies most settings only on first boot. To apply changes to `user-data`, recreate the VM.

**This deletes the VM and all its UniFi data. Download a backup from the web UI first.**

```bash
sudo virsh destroy unifi
sudo virsh undefine unifi
sudo rm /var/lib/libvirt/images/unifi.qcow2 /var/lib/libvirt/images/unifi-seed.iso
```

Then repeat steps 2 and 3.

Don't clone an installed VM to get a second server. Clones share their remote access tokens, [according to Ubiquiti](https://help.ui.com/hc/en-us/articles/34210126298775-Self-Hosting-UniFi). Create a new VM with its own `instance-id` in `meta-data` instead.

## License

[MIT](LICENSE)
