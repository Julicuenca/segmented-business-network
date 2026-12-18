# File server — Ubuntu + Samba (Part 2)

Virtualized file server for the segmented business network.
It uses **the same address the server has in the NET-EMU simulation** (VLAN 10 ADMIN), and gives each of the 5 users a private network folder.

| Item | Value |
|---|---|
| Hypervisor | VirtualBox |
| OS | Ubuntu 26.04 LTS (Desktop) |
| Hostname | `srv-archivos` |
| Service | Samba (`smbd`), standalone server |
| Network | Internal network `LAN-ADMIN` on `enp0s3`, static `192.168.10.10/24`, gateway `192.168.10.1` |
| Users | `julieta`, `alejandro`, `natalia` (Administration) · `nicolas`, `ailen` (Sales) |

> Lab environment. The addresses are the private ones of the simulated design, and no password is published in this repository.

## Build steps

### 1. Hostname and Samba
```bash
sudo hostnamectl set-hostname srv-archivos
# /etc/hosts -> 127.0.1.1  srv-archivos
sudo apt install samba            # temporary NAT adapter used only for this
systemctl status smbd             # active (running), enabled
```

### 2. Static IP, same as in the simulation
```bash
nmcli connection modify LAN-ADMIN \
  ipv4.method manual ipv4.addresses 192.168.10.10/24 \
  ipv4.gateway 192.168.10.1 ipv4.dns 8.8.8.8 ipv6.method disabled
nmcli connection up LAN-ADMIN
ip a show enp0s3
```

### 3. Users without shell access
Users can only reach their files through Samba: they cannot log in to the server.
```bash
sudo useradd -M -s /usr/sbin/nologin julieta   # repeated for each user
sudo smbpasswd -a julieta                      # Samba password (prompted, not stored here)
sudo pdbedit -L                                # list Samba users
getent passwd julieta alejandro natalia nicolas ailen
```

### 4. One private folder per user
```bash
sudo mkdir -p /srv/samba/{julieta,alejandro,natalia,nicolas,ailen}
sudo chown julieta:julieta /srv/samba/julieta   # repeated for each user
sudo chmod 700 /srv/samba/*                     # drwx------ : owner only
ls -l /srv/samba
```

### 5. Shares
```bash
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.bak
sudo nano /etc/samba/smb.conf     # blocks from smb.conf in this folder
testparm -s                       # Loaded services file OK
sudo systemctl restart smbd
```

### 6. Access test
```bash
smbclient //localhost/julieta -U julieta     # OK: ls, mkdir documentos
smbclient //localhost/julieta -U alejandro   # NT_STATUS_ACCESS_DENIED (expected)
```

![Access test](../screenshots/08-access-test.png)

### 7. Isolation
The temporary NAT adapter was disabled after installing packages, so the server is only reachable from the internal network (`ip a` shows only `lo` and `enp0s3`).

## Security decisions

| Decision | Why |
|---|---|
| Users with `/usr/sbin/nologin` | A stolen Samba password does not give a shell on the server |
| `chmod 700` + `valid users` | Two independent locks: filesystem and Samba |
| `browseable = no` | Users don't even see the other shares listed |
| No internet after setup | Smaller attack surface |

## Lessons learned
- The first test failed with `NT_STATUS_LOGON_FAILURE`: a mistyped password, not a configuration error. Reading the exact status code saves time.
- `testparm` warned that weak crypto (NTLM) is allowed. Next step: the `[global]` hardening listed at the end of [`smb.conf`](smb.conf) (SMB3 only, encryption, audit logging).

## Evidence
| Network config | Samba users | Folder permissions |
|---|---|---|
| ![](../screenshots/05-server-network-config.png) | ![](../screenshots/06-samba-users.png) | ![](../screenshots/07-folder-permissions.png) |

| Shares in smb.conf | VirtualBox internal network |
|---|---|
| ![](../screenshots/12-samba-shares-config.png) | ![](../screenshots/13-virtualbox-internal-network.png) |
