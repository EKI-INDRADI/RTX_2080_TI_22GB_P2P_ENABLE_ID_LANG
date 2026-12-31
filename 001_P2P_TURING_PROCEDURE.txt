
https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus/blob/main/docs/turing.md

T1-T2 -> STEP 5-STEP 8  000_REBAR_TURING.md


T3. Reboot and check the windows


sudo reboot
sudo journalctl -b -u geforce-bar1-resize --no-pager -o cat | grep -E 'gpu-usbc-off|armed and resized'

```sh
(base) ubuntu@srv-ai-rnd7:~$ sudo journalctl -b -u geforce-bar1-resize --no-pager -o cat | grep -E 'gpu-usbc-off|armed and resized'
gpu-usbc-off: removing 0000:02:00.2 (class 0x0c0330) next to GPU 0000:02:00.0
gpu-usbc-off: removing 0000:02:00.3 (class 0x0c8000) next to GPU 0000:02:00.0
gpu-usbc-off: removing 0000:03:00.2 (class 0x0c0330) next to GPU 0000:03:00.0
gpu-usbc-off: removing 0000:03:00.3 (class 0x0c8000) next to GPU 0000:03:00.0
2026-12-31T23:39:25+07:00 0000:02:00.0 armed and resized to 32768 MiB
2026-12-31T23:39:25+07:00 0000:03:00.0 armed and resized to 32768 MiB
```

for d in $(lspci -D -d 10de::0300 | awk '{print $1}'); do echo "$d $(sudo lspci -vv -s $d | grep -oE 'Region 1:.*')"; done

```sh
0000:02:00.0 Region 1: Memory at 380000000000 (64-bit, prefetchable) [size=32G]
0000:03:00.0 Region 1: Memory at 381000000000 (64-bit, prefetchable) [size=32G]
```

sudo dmesg | grep -E 'RmInitAdapter failed|kbusVerifyBar2' || echo clean

```sh
clean
```


LANJUT KE
GUIDE A1 : https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus/blob/main/docs/procedure.md#t2-add-the-usb-c-pre-step


GUIDE B1 : https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus/blob/main/docs/procedure.md#t2-add-the-usb-c-pre-step

# B STEP
# 5. CUDA Toolkit 13.5 sudah terinstall 
INSTALL_NVIDIA_TOOLKIT_DEBIAN.md

nano ~/.bashrc
export CUDA_HOME=/home/ubuntu/SSD1/CUDA_TOOLKIT/cuda-13.5
export PATH=$CUDA_HOME/bin:$PATH
export LD_LIBRARY_PATH=$CUDA_HOME/lib64:$LD_LIBRARY_PATH

source ~/.bashrc

# 6. Baseline: P2P is off with the stock driver (HANYA PE)

# CLONE DENGAN FOLDER BARU p2p-procedure 
cd /home/ubuntu/SSD1/DL
git clone --branch v2026.12.20.2 https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus.git p2p-procedure

cd p2p-procedure
```sh
nvcc -O2 -arch=native tools/p2p_access.cu -o tools/p2p_access
nvcc -O2 -arch=native tools/p2p_bandwidth.cu -o tools/p2p_bandwidth
nvcc -O2 -arch=native tools/pcie_bandwidth.cu -o tools/pcie_bandwidth -lnvidia-ml
```

nvidia-smi topo -p2p r
```sh
        GPU0    GPU1
 GPU0   X       GNS
 GPU1   GNS     X

Legend:

  X    = Self
  OK   = Status Ok
  CNS  = Chipset not supported
  GNS  = GPU not supported
  TNS  = Topology not supported
  NS   = Not supported
  DR   = Disabled by regkey
  U    = Unknown
```
./tools/p2p_access

```sh
GPU 0 -> GPU 1: NO
GPU 1 -> GPU 0: NO
```


# 7. Build prerequisites

```sh
sudo apt install -y git build-essential dkms linux-headers-$(uname -r) pciutils pahole

dpkg -s git build-essential dkms linux-headers-$(uname -r) pciutils pahole | grep -c '^Status: install ok installed'

6
```
Expected: 6.


# 8. Get the patched driver source


cd /home/ubuntu/SSD1/DL/
git clone https://github.com/Cinderella-Man/geforce-dynbar1-p2p.git

cd geforce-dynbar1-p2p
```sh

# DRIVER 6.15
git checkout b226eb0cb299f1f8df6768789f7b89296b19175d

# DRIVER 6.20
# git checkout 35e997e03a2370d24232965a650f8992aa663e60
```

git log --oneline -3
```sh
# 35e997e0 (HEAD) contrib: integrity build finds /usr/local/cuda under sudo; p2p-enable.sh counts no PASS older than the build
# 6a58f0e5 README: two RTX 3060 reports (GA104 on a B550; GA106 + GA104 with the chip shim on an X570)
# a4afe2ef contrib: p2p-check.sh --integrity says NO P2P when the driver refuses every pair

# DRIVER 6.15
b226eb0c (HEAD) README: three compatibility reports from this repository's issues (3x RTX 3090 H12SSL-i; RTX 3070 + Quadro RTX 4000; 4x RTX 3060, GA106 PASS); CUDA refuses two different chips (the P2P guide's shim)
13533a2e contrib, tests: shellcheck 0.11 clean (SC2001 on the two sed lines that bracket several characters at once)
2d07df99 contrib: name the verified cards by their device id (every one was "RTX 3080 20GB"); p2p-install.sh warns when installed 615 packages are not held


```

# 9. What the fork changes compared to upstream (nothing to do)
 skip

# 10. Build (mirip proses 2_INSTALL_P2P.md)
cd /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p
make modules -j"$(nproc)"

(cd kernel-open && sha256sum nvidia*.ko > SHA256SUMS)
```sh
(base) ubuntu@srv-ai-rnd7:~/SSD1/DL/geforce-dynbar1-p2p$ ls -lh kernel-open/nvidia*.ko
-rw-rw-r-- 1 ubuntu ubuntu 5.3M Jan  1 00:47 kernel-open/nvidia-drm.ko
-rw-rw-r-- 1 ubuntu ubuntu  42M Jan  1 00:47 kernel-open/nvidia.ko
-rw-rw-r-- 1 ubuntu ubuntu 4.6M Jan  1 00:47 kernel-open/nvidia-modeset.ko
-rw-rw-r-- 1 ubuntu ubuntu 371K Jan  1 00:47 kernel-open/nvidia-peermem.ko
-rw-rw-r-- 1 ubuntu ubuntu  53M Jan  1 00:47 kernel-open/nvidia-uvm.ko

(base) ubuntu@srv-ai-rnd7:~/SSD1/DL/geforce-dynbar1-p2p$ ls -lh kernel-open/SHA256SUMS
-rw-rw-r-- 1 ubuntu ubuntu 404 Jan  1 00:47 kernel-open/SHA256SUMS
```

cd /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open
sha256sum -c SHA256SUMS
```sh
nvidia-drm.ko: OK
nvidia.ko: OK
nvidia-modeset.ko: OK
nvidia-peermem.ko: OK
nvidia-uvm.ko: OK
```
cd /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open
for f in nvidia*.ko; do
    echo "== $f"
    modinfo "$f" | grep -E '^(version|vermagic):'
done
```sh
== nvidia-drm.ko
version:        615.71.09
vermagic:       6.12.122+deb13-amd64 SMP preempt mod_unload modversions
== nvidia.ko
version:        615.71.09
vermagic:       6.12.122+deb13-amd64 SMP preempt mod_unload modversions
== nvidia-modeset.ko
version:        615.71.09
vermagic:       6.12.122+deb13-amd64 SMP preempt mod_unload modversions
== nvidia-peermem.ko
version:        615.71.09
vermagic:       6.12.122+deb13-amd64 SMP preempt mod_unload modversions
== nvidia-uvm.ko
version:        615.71.09
vermagic:       6.12.122+deb13-amd64 SMP preempt mod_unload modversions
```

# 11. Configure

# Step 11a – Scripts: which cards, which build

cd /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p
```sh
cat >> contrib/config.sh <<EOF

# --- local settings ---
GPUS="$(lspci -D -d 10de::0300 | awk '{print $1}' | xargs)"
OUT="$PWD/kernel-open"
EOF
```

Verifikasi:
```sh
tail -3 contrib/config.sh
```

```sh
# --- local settings ---
GPUS="0000:02:00.0 0000:03:00.0"
OUT="/home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open"
```

# Step 11b – Driver: dynamic BAR1


```sh
cd /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p
sudo modprobe -c | grep NVreg_RegistryDwordsPerDevice

options nvidia NVreg_RegistryDwordsPerDevice="pci=0000:02:00.0;RMForceStaticBar1=0;pci=0000:03:00.0;RMForceStaticBar1=0;"
```

# Step 11c – Read-only check
```sh
contrib/p2p-check.sh --pairs

(per-card options of the running driver)
== cards and pairs
0000:02:00.0 10de:1e07/10de:12fa TU102 (opt-in), BAR1 32768 MiB, VRAM 22528 MiB, RMDynBar1P2PEnable running '' next load ''
0000:03:00.0 10de:1e07/10de:12fa TU102 (opt-in), BAR1 32768 MiB, VRAM 22528 MiB, RMDynBar1P2PEnable running '' next load ''
0000:02:00.0 <-> 0000:03:00.0: untested (TU102 + TU102): run p2p-check.sh --integrity on a trial load (README, Opt-in), then enable with: p2p-enable.sh --yes 0000:02:00.0 0000:03:00.0
```
Status P2P
UNTESTED

Ini bukan berarti P2P gagal.

Artinya:
- Driver mengenali kedua GPU.
- Dynamic BAR1 tersedia.
- P2P belum menjalani pengujian integrity pada trial load.
- P2P belum diaktifkan.


# 12. Prepare the live swap: stop everything that reloads the stock driver

Kerjakan step

1. Step 12a
2. Step 12b
3. Step 12c

agar driver patched yang sudah dimuat tidak diganti kembali oleh driver stock.

https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus/blob/main/docs/procedure.md#why-step-12-is-needed ( untuk ubuntu )

# 12a. Disable the remove rules (override in /etc, the package file stays untouched) - SKIP DEBIAN 13.8

- SKIP DEBIAN 13.8
```sh
# (base) ubuntu@srv-ai-rnd7:~/SSD1/DL/geforce-dynbar1-p2p$ ls -l /usr/lib/udev/rules.d/*nvidia*.rules
# ls: cannot access '/usr/lib/udev/rules.d/*nvidia*.rules': No such file or directory

# (base) ubuntu@srv-ai-rnd7:~/SSD1/DL/geforce-dynbar1-p2p$ grep -n -B 3 -A 5 'ACTION=="remove"' /usr/lib/udev/rules.d/*nvidia*.rules
# grep: /usr/lib/udev/rules.d/*nvidia*.rules: No such file or directory

# (base) ubuntu@srv-ai-rnd7:~/SSD1/DL/geforce-dynbar1-p2p$ sudo find /etc/udev/rules.d /usr/lib/udev/rules.d /lib/udev/rules.d -maxdepth 1 -type f -iname '*nvidia*.rules' -print 2>/dev/null
# (base) ubuntu@srv-ai-rnd7:~/SSD1/DL/geforce-dynbar1-p2p$ sudo grep -nH 'ACTION=="remove".*modprobe -r' /etc/udev/rules.d/* /usr/lib/udev/rules.d/* /lib/udev/rules.d/* 2>/dev/null
```



# 12b. Stop and mask nvidia-persistenced - SKIP DEBIAN 13.8

- SKIP DEBIAN 13.8
```sh
# sudo systemctl stop nvidia-persistenced
# Failed to stop nvidia-persistenced.service: Unit nvidia-persistenced.service not loaded.
# sudo systemctl mask nvidia-persistenced
```

# 12c. Stop the desktop and check that nothing holds the GPUs - (FOR DEBIAN 13.8)

sudo systemctl status display-manager

```sh
● lightdm.service - Light Display Manager
     Loaded: loaded (/usr/lib/systemd/system/lightdm.service; enabled; preset: enabled)
     Active: active (running) since Thu 2026-12-31 23:39:30 WIB; 1h 34min ago
 Invocation: 1031462b6a78453b87a38d9e7872eac6
       Docs: man:lightdm(1)
   Main PID: 1918 (lightdm)
      Tasks: 7 (limit: 76704)
     Memory: 111.4M (peak: 113.8M)
        CPU: 2.077s
     CGroup: /system.slice/lightdm.service
             ├─1918 /usr/sbin/lightdm
             ├─1975 /usr/lib/xorg/Xorg :0 -seat seat0 -auth /var/run/lightdm/root/:0 -nolisten tcp vt7 -novtswitch
             └─2155 lightdm --session-child 13 20

Dec 31 23:39:30 srv-ai-rnd7 systemd[1]: Starting lightdm.service - Light Display Manager...
Dec 31 23:39:30 srv-ai-rnd7 systemd[1]: Started lightdm.service - Light Display Manager.
Dec 31 23:39:33 srv-ai-rnd7 lightdm[2047]: pam_unix(lightdm-greeter:session): session opened for user lightdm(uid=106) by (uid=0)
Dec 31 23:39:33 srv-ai-rnd7 lightdm[2047]: pam_unix(lightdm-greeter:session): session opened for user lightdm(uid=106) by (uid=0)
```

```sh
sudo systemctl stop lightdm
sudo systemctl stop display-manager
```

```sh
sudo apt install -y psmisc
sudo fuser -v /dev/nvidia* /dev/dri/* 2>&1
```

```sh
(base) ubuntu@srv-ai-rnd7:~/SSD1/DL/geforce-dynbar1-p2p$ sudo systemctl status display-manager
○ lightdm.service - Light Display Manager
     Loaded: loaded (/usr/lib/systemd/system/lightdm.service; enabled; preset: enabled)
     Active: inactive (dead) since Fri 2027-01-01 01:16:11 WIB; 1min 24s ago
   Duration: 1h 36min 40.448s
 Invocation: 1031462b6a78453b87a38d9e7872eac6
       Docs: man:lightdm(1)
    Process: 1918 ExecStart=/usr/sbin/lightdm (code=exited, status=0/SUCCESS)
   Main PID: 1918 (code=exited, status=0/SUCCESS)
   Mem peak: 113.8M
        CPU: 2.639s

Dec 31 23:39:30 srv-ai-rnd7 systemd[1]: Starting lightdm.service - Light Display Manager...
Dec 31 23:39:30 srv-ai-rnd7 systemd[1]: Started lightdm.service - Light Display Manager.
Dec 31 23:39:33 srv-ai-rnd7 lightdm[2047]: pam_unix(lightdm-greeter:session): session opened for user lightdm(uid=106) by (uid=0)
Dec 31 23:39:33 srv-ai-rnd7 lightdm[2047]: pam_unix(lightdm-greeter:session): session opened for user lightdm(uid=106) by (uid=0)
Jan 01 01:16:10 srv-ai-rnd7 systemd[1]: Stopping lightdm.service - Light Display Manager...
Jan 01 01:16:11 srv-ai-rnd7 systemd[1]: lightdm.service: Deactivated successfully.
Jan 01 01:16:11 srv-ai-rnd7 systemd[1]: Stopped lightdm.service - Light Display Manager.
Jan 01 01:16:11 srv-ai-rnd7 systemd[1]: lightdm.service: Consumed 2.639s CPU time, 113.8M memory peak.

```


# 13. Trial load (nothing is installed; a reboot returns to stock)

cd /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p
sudo env P2P_ENABLE=1 contrib/p2p-load.sh --dry-run

```sh
== preflight (read-only)
0000:02:00.0: TU102 (10de:1e07/10de:12fa), opt-in: P2P only with RMDynBar1P2PEnable=1 for the card (P2P_ENABLE=1 or p2p-enable.sh)
0000:03:00.0: TU102 (10de:1e07/10de:12fa), opt-in: P2P only with RMDynBar1P2PEnable=1 for the card (P2P_ENABLE=1 or p2p-enable.sh)
/home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia.ko sha256 ok, version 615.71.09, vermagic 6.12.122+deb13-amd64
/home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-modeset.ko sha256 ok, version 615.71.09, vermagic 6.12.122+deb13-amd64
/home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-drm.ko sha256 ok, version 615.71.09, vermagic 6.12.122+deb13-amd64
/home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-uvm.ko sha256 ok, version 615.71.09, vermagic 6.12.122+deb13-amd64
/home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-peermem.ko sha256 ok, version 615.71.09, vermagic 6.12.122+deb13-amd64
GSP firmware: /lib/firmware/nvidia/615.71.09/gsp_tu10x.bin
GSP firmware: /lib/firmware/nvidia/615.71.09/ucodes_tu10x.bin
start: the stock driver (/lib/modules/6.12.122+deb13-amd64/updates/dkms)
events before: Xid 0 AER 0 DMAR 0 RmInitAdapter 0 DynBar1P2P 0 uvm_bar1_gate_trips  nv_dynbar1_rm_p2p_refused
== drain
holders: none
== swap
+ udevadm control --stop-exec-queue
+ rmmod nvidia_drm
+ rmmod nvidia_modeset
+ rmmod nvidia_uvm
+ rmmod nvidia
+ modprobe -a drm drm_display_helper drm_kms_helper drm_ttm_helper video
+ insmod /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia.ko NVreg_RegistryDwordsPerDevice=pci=0000:02:00.0;RMForceStaticBar1=0;RMDynBar1P2PEnable=1;pci=0000:03:00.0;RMForceStaticBar1=0;RMDynBar1P2PEnable=1; NVreg_EnableResizableBar=0
+ insmod /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-modeset.ko
+ insmod /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-drm.ko
+ insmod /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-uvm.ko uvm_disable_hmm=1
+ udevadm control --start-exec-queue
+ udevadm settle -t 30
== state
(dry run: nothing changed; end of plan)
```

sudo env P2P_ENABLE=1 contrib/p2p-load.sh --yes

```sh
(base) ubuntu@srv-ai-rnd7:~/SSD1/DL/geforce-dynbar1-p2p$ sudo env P2P_ENABLE=1 contrib/p2p-load.sh --yes
== preflight (read-only)
0000:02:00.0: TU102 (10de:1e07/10de:12fa), opt-in: P2P only with RMDynBar1P2PEnable=1 for the card (P2P_ENABLE=1 or p2p-enable.sh)
0000:03:00.0: TU102 (10de:1e07/10de:12fa), opt-in: P2P only with RMDynBar1P2PEnable=1 for the card (P2P_ENABLE=1 or p2p-enable.sh)
/home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia.ko sha256 ok, version 615.71.09, vermagic 6.12.122+deb13-amd64
/home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-modeset.ko sha256 ok, version 615.71.09, vermagic 6.12.122+deb13-amd64
/home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-drm.ko sha256 ok, version 615.71.09, vermagic 6.12.122+deb13-amd64
/home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-uvm.ko sha256 ok, version 615.71.09, vermagic 6.12.122+deb13-amd64
/home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-peermem.ko sha256 ok, version 615.71.09, vermagic 6.12.122+deb13-amd64
GSP firmware: /lib/firmware/nvidia/615.71.09/gsp_tu10x.bin
GSP firmware: /lib/firmware/nvidia/615.71.09/ucodes_tu10x.bin
start: the stock driver (/lib/modules/6.12.122+deb13-amd64/updates/dkms)
events before: Xid 0 AER 0 DMAR 0 RmInitAdapter 0 DynBar1P2P 0 uvm_bar1_gate_trips  nv_dynbar1_rm_p2p_refused
== drain
holders: none
== swap
+ udevadm control --stop-exec-queue
+ rmmod nvidia_drm
+ rmmod nvidia_modeset
+ rmmod nvidia_uvm
+ rmmod nvidia
+ modprobe -a drm drm_display_helper drm_kms_helper drm_ttm_helper video
+ insmod /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia.ko NVreg_RegistryDwordsPerDevice=pci=0000:02:00.0;RMForceStaticBar1=0;RMDynBar1P2PEnable=1;pci=0000:03:00.0;RMForceStaticBar1=0;RMDynBar1P2PEnable=1; NVreg_EnableResizableBar=0
+ insmod /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-modeset.ko
+ insmod /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-drm.ko
+ insmod /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-uvm.ko uvm_disable_hmm=1
check EnableResizableBar: EnableResizableBar: 0
check nv_dynbar1_calib: 0
check nv_dynbar1_delta: 0
check uvm_disable_hmm: Y
check uvm_bar1_gate_trips: 0
check nvidia srcversion: 2D6A480709C93CEC1965E71
check nvidia_modeset srcversion: CCBAFC541F2389A746AE374
check nvidia_drm srcversion: 9DA117AD1DFAE8171257C3B
check nvidia_uvm srcversion: A51867BD1502B1C518A7721
check 0000:02:00.0 driver: nvidia
check 0000:03:00.0 driver: nvidia
+ udevadm control --start-exec-queue
+ udevadm settle -t 30
== state
NVRM version: NVIDIA UNIX Open Kernel Module for x86_64  615.71.09  Release Build  (ubuntu@srv-ai-rnd7)  Fri Jan  1 12:46:29 AM WIB 2027
EnableResizableBar: 0
RegistryDwords: ""
RegistryDwordsPerDevice: "pci=0000:02:00.0;RMForceStaticBar1=0;RMDynBar1P2PEnable=1;pci=0000:03:00.0;RMForceStaticBar1=0;RMDynBar1P2PEnable=1;"
0000:02:00.0  Total : 22528 MiB  Total : 32768 MiB  Used : 3 MiB
0000:03:00.0  Total : 22528 MiB  Total : 32768 MiB  Used : 11 MiB
        GPU0    GPU1
 GPU0   X       OK
 GPU1   OK      X

Legend:

  X    = Self
  OK   = Status Ok
  CNS  = Chipset not supported
  GNS  = GPU not supported
  TNS  = Topology not supported
  NS   = Not supported
  DR   = Disabled by regkey
  U    = Unknown
        GPU0    GPU1
 GPU0   X       OK
 GPU1   OK      X

Legend:

  X    = Self
  OK   = Status Ok
  CNS  = Chipset not supported
  GNS  = GPU not supported
  TNS  = Topology not supported
  NS   = Not supported
  DR   = Disabled by regkey
  U    = Unknown
events after: Xid 0 AER 0 DMAR 0 RmInitAdapter 0 DynBar1P2P 0 uvm_bar1_gate_trips 0 nv_dynbar1_rm_p2p_refused 0
Back to stock: /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/contrib/p2p-rollback.sh --yes
(base) ubuntu@srv-ai-rnd7:~/SSD1/DL/geforce-dynbar1-p2p$
```

```sh
cd /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p

for m in nvidia nvidia_modeset nvidia_drm nvidia_uvm; do
    printf '%-16s loaded=%-26s build=%s\n' \
    "$m" \
    "$(cat /sys/module/$m/srcversion 2>/dev/null || echo NOT_LOADED)" \
    "$(modinfo -F srcversion kernel-open/${m//_/-}.ko)"
done

nvidia           loaded=2D6A480709C93CEC1965E71    build=2D6A480709C93CEC1965E71
nvidia_modeset   loaded=CCBAFC541F2389A746AE374    build=CCBAFC541F2389A746AE374
nvidia_drm       loaded=9DA117AD1DFAE8171257C3B    build=9DA117AD1DFAE8171257C3B
nvidia_uvm       loaded=A51867BD1502B1C518A7721    build=A51867BD1502B1C518A7721
```

# 14. Integrity test

cd /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p
```sh
sudo contrib/p2p-check.sh --integrity
```

PROSES AGAK LAMA

SAMPAI
```sh
This output is in /var/lib/geforce-dynbar1-p2p/reports/20261231T182233Z/report.txt. Please attach it to a compatibility report: https://github.com/Cinderella-Man/geforce-dynbar1-p2p/issues/new?template=compatibility-report.md
It has no serial numbers or GPU UUIDs; check paths and names in it before posting.
To keep P2P on for these cards from the next boot (RMDynBar1P2PEnable=1 for opt-in chips, driver_option=on where geforce-bar1-resize keeps static BAR1): sudo /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/contrib/p2p-enable.sh --yes 0000:02:00.0 0000:03:00.0
ALL PASS
```

memeriksa apakah pengujian P2P menimbulkan error pada kernel Linux, GPU NVIDIA, atau jalur PCIe/IOMMU.
```sh
sudo dmesg | grep -E 'Xid|PCIe Bus Error|AER: .*error|IO_PAGE_FAULT|DMAR: \[DMA'
(base) ubuntu@srv-ai-rnd7:~/SSD1/DL/geforce-dynbar1-p2p$ sudo dmesg | grep -E 'Xid|PCIe Bus Error|AER: .*error|IO_PAGE_FAULT|DMAR: \[DMA'
(base) ubuntu@srv-ai-rnd7:~/SSD1/DL/geforce-dynbar1-p2p$
```


nvidia-smi topo -p2p r
```sh
        GPU0    GPU1
 GPU0   X       OK
 GPU1   OK      X

Legend:

  X    = Self
  OK   = Status Ok
  CNS  = Chipset not supported
  GNS  = GPU not supported
  TNS  = Topology not supported
  NS   = Not supported
  DR   = Disabled by regkey
  U    = Unknown
```

# 15. Quick checks with the test programs

cd /home/ubuntu/SSD1/DL/p2p-procedure
```sh
./tools/p2p_access
GPU 0 -> GPU 1: YES
GPU 1 -> GPU 0: YES

./tools/p2p_bandwidth
CanAccessPeer 0->1: 1, 1->0: 1
P2P GPU0 -> GPU1: 10.271 GB/s
P2P GPU1 -> GPU0: 10.2711 GB/s

./tools/pcie_bandwidth
Detected GPUs: 2

====================================
CUDA GPU ID: 0
Name:        NVIDIA GeForce RTX 2080 Ti
UUID:        GPU-d0a6f6d9-41e8-3d21-c640-0a023dc17e65
PCI Bus ID:  00000000:02:00.0
====================================
Host -> GPU: 12.14 GB/s
GPU -> Host: 13.1712 GB/s

====================================
CUDA GPU ID: 1
Name:        NVIDIA GeForce RTX 2080 Ti
UUID:        GPU-2b57d8bb-69e0-5fc9-c0b3-2d94b47a8bae
PCI Bus ID:  00000000:03:00.0
====================================
Host -> GPU: 12.1757 GB/s
GPU -> Host: 13.1726 GB/s
```


python3 tools/which-setup.py --test

```sh
which-setup: the NVIDIA cards in this machine, the setup that fits them, and what is left to install

Driver 615.71.09, NVIDIA's open kernel modules (CUDA 13.4 and older). VRAMShare's option (peer_vidmem_dmabuf): not loaded. CPU: Intel.

GPU 0  NVIDIA GeForce RTX 2080 Ti  Turing (7.5)  0000:02:00.0  22 GiB, BAR1 32 GiB
       on CPU lanes (directly on a CPU root port), PCIe 3.0 x16; IOMMU passthrough
GPU 1  NVIDIA GeForce RTX 2080 Ti  Turing (7.5)  0000:03:00.0  22 GiB, BAR1 32 GiB
       on CPU lanes (directly on a CPU root port), PCIe 3.0 x16; IOMMU passthrough

Driver and software
  [done] driver 615.71.09 (open modules) runs every card
  [done] CUDA toolkit, to build for these cards:
          CUDA 13.5 (/home/ubuntu/SSD1/CUDA_TOOLKIT/cuda-13.5/bin/nvcc): builds for every card
  [check] PyTorch: not in this Python (/home/ubuntu/SSD1/miniconda3/bin/python3); to check yours: --python <venv>/bin/python

Pairs
GPU 0 + GPU 1: same generation, both on CPU lanes; CUDA P2P now: yes (nvidia-smi: read OK, write OK)
    copy check GPU 0 -> GPU 1: 64 MiB, every byte right, 10.24 GB/s
    copy check GPU 1 -> GPU 0: 64 MiB, every byte right, 10.24 GB/s
    -> CUDA P2P (stock NCCL through VRAM)

Your setup
  Full CUDA P2P: CUDA reaches the other card's memory directly; every CUDA program (NCCL, PyTorch, vLLM, llama.cpp) uses it.
  CUDA offers P2P between every pair already and the copy check passed. It checks copies; the reads and writes that programs on the cards make themselves (NCCL's way) are checked by tools/p2p_patterns r01 and r10.
  [done] unlock BAR1 (each card's window at least as large as its memory): every card (https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus/blob/main/docs/procedure.md, step 4b)
  [done] the USB-C hack for the RTX 20 cards (GPU 0, GPU 1): remove the card's USB-C functions before the resize (https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus/blob/main/docs/turing.md)
  [done] the P2P guide's patched driver, built on driver 620 with the open modules: https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus/blob/main/docs/procedure.md
  [to do] the opt-in for GPU 0, GPU 1 (TU102): RMDynBar1P2PEnable=1 switches P2P on for these cards; P2P_ENABLE=1 sets it for the trial load (step 13), p2p-enable.sh for every boot after the integrity test (https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus/blob/main/docs/procedure.md#cards-that-need-the-opt-in)
  [done] the IOMMU off or in passthrough mode (iommu=pt, with intel_iommu=on)
  then stock NCCL, through VRAM: PyTorch's and vLLM's own NCCL use P2P by themselves (NCCL_DEBUG=INFO says "via P2P"). On an Intel CPU set NCCL_P2P_LEVEL=PHB.
  with every card on CPU lanes, NCCL_P2P_READ_ENABLE=1 (each card reads from the other instead of writing into it) is worth timing with your own program, not a setting to take over. Two RTX 3090s in the CPU slots of an AMD X570 gained with it (prompts and training about 6 %, large all-reduces +19 %). Both readers who set it with every card on CPU lanes lost on llama.cpp's prompts: 45 % on three RTX 3090s on an EPYC board, 15 % on an RTX 5070 Ti + RTX 5060 Ti

The same questions as a picture: https://github.com/Cinderella-Man/vramshare#which-setup-for-your-cards. Something wrong with VRAMShare? https://github.com/Cinderella-Man/vramshare/issues, and plain NCCL through system RAM meanwhile: slower, never wrong.
```



# 16. Boot install: make it survive a reboot

# 16a. Keep the NVIDIA driver out of the initramfs - DEBIAN 13.8
Karena sistem kamu Debian 13.8, jangan langsung menerapkan konfigurasi dracut dari contoh Ubuntu 26.04. Kita periksa kondisi aktual dahulu.

sudo lsinitramfs /boot/initrd.img-$(uname -r) | grep -E '(^|/)nvidia(-drm|-modeset|-uvm|-peermem)?\.ko' || echo none
none

PASS


# T6. Switch P2P on for every boot
```sh
sudo contrib/p2p-enable.sh --dry-run 0000:02:00.0 0000:03:00.0
== preflight (read-only)
build that boots: /lib/modules/6.12.122+deb13-amd64/updates/p2p/nvidia.ko (srcversion 2D6A480709C93CEC1965E71); only an integrity PASS made with it counts
0000:02:00.0: TU102 (10de:1e07/10de:12fa); no CARD[] entry yet
0000:02:00.0: add CARD[0000:02:00.0]="ids=10de:1e07/10de:12fa keys=RMDynBar1P2PEnable=1;"
0000:03:00.0: TU102 (10de:1e07/10de:12fa); no CARD[] entry yet
0000:03:00.0: add CARD[0000:03:00.0]="ids=10de:1e07/10de:12fa keys=RMDynBar1P2PEnable=1;"
== change to /etc/geforce-bar1-resize.conf
@@ -10,4 +10,6 @@
 LOG=/var/log/geforce-bar1-resize.log
 RECORD_DELAY=60
 declare -A CARD=(
+  [0000:03:00.0]="ids=10de:1e07/10de:12fa keys=RMDynBar1P2PEnable=1;"
+  [0000:02:00.0]="ids=10de:1e07/10de:12fa keys=RMDynBar1P2PEnable=1;"
 )
== preview: GBR_CONF=<new config> /usr/local/sbin/geforce-bar1-resize driver-option --print
0000:02:00.0: RMDynBar1P2PEnable 1 in the preview
0000:02:00.0: RMForceStaticBar1=0 in the preview
0000:03:00.0: RMDynBar1P2PEnable 1 in the preview
0000:03:00.0: RMForceStaticBar1=0 in the preview
+ /usr/local/sbin/geforce-bar1-resize driver-option --write
(dry run: nothing changed; end of plan)
```

cd /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p
sudo contrib/p2p-enable.sh --yes 0000:02:00.0 0000:03:00.0
```sh
== preflight (read-only)
build that boots: /lib/modules/6.12.122+deb13-amd64/updates/p2p/nvidia.ko (srcversion 2D6A480709C93CEC1965E71); only an integrity PASS made with it counts
0000:02:00.0: TU102 (10de:1e07/10de:12fa); no CARD[] entry yet
0000:02:00.0: add CARD[0000:02:00.0]="ids=10de:1e07/10de:12fa keys=RMDynBar1P2PEnable=1;"
0000:03:00.0: TU102 (10de:1e07/10de:12fa); no CARD[] entry yet
0000:03:00.0: add CARD[0000:03:00.0]="ids=10de:1e07/10de:12fa keys=RMDynBar1P2PEnable=1;"
== change to /etc/geforce-bar1-resize.conf
@@ -10,4 +10,6 @@
 LOG=/var/log/geforce-bar1-resize.log
 RECORD_DELAY=60
 declare -A CARD=(
+  [0000:03:00.0]="ids=10de:1e07/10de:12fa keys=RMDynBar1P2PEnable=1;"
+  [0000:02:00.0]="ids=10de:1e07/10de:12fa keys=RMDynBar1P2PEnable=1;"
 )
== preview: GBR_CONF=<new config> /usr/local/sbin/geforce-bar1-resize driver-option --print
0000:02:00.0: RMDynBar1P2PEnable 1 in the preview
0000:02:00.0: RMForceStaticBar1=0 in the preview
0000:03:00.0: RMDynBar1P2PEnable 1 in the preview
0000:03:00.0: RMForceStaticBar1=0 in the preview
== write
backup: /var/backups/geforce-dynbar1-p2p/20270101-014715.X0to
+ /usr/local/sbin/geforce-bar1-resize driver-option --write
backed up /etc/modprobe.d/zz-geforce-bar1-resize.conf -> /var/backups/geforce-bar1-resize/20270101-014715/etc/modprobe.d/zz-geforce-bar1-resize.conf
wrote /etc/modprobe.d/zz-geforce-bar1-resize.conf: pci=0000:02:00.0;RMForceStaticBar1=0;RMDynBar1P2PEnable=1;pci=0000:03:00.0;RMForceStaticBar1=0;RMDynBar1P2PEnable=1;
the option applies at the next load of the nvidia module (reboot)
== verify
0000:02:00.0: RMDynBar1P2PEnable 1 at the next load of nvidia
0000:02:00.0: RMForceStaticBar1=0 at the next load of nvidia
0000:03:00.0: RMDynBar1P2PEnable 1 at the next load of nvidia
0000:03:00.0: RMForceStaticBar1=0 at the next load of nvidia
DONE; backup in /var/backups/geforce-dynbar1-p2p/20270101-014715.X0to. The running driver is unchanged: reboot (with p2p-install.sh in place), then run /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/contrib/p2p-check.sh
```

# 16b. Install and reboot  - DEBIAN 13.8
cd /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p

sudo contrib/p2p-install.sh --dry-run

```sh
== preflight (read-only)
0000:02:00.0: TU102 (10de:1e07/10de:12fa), opt-in: P2P only with RMDynBar1P2PEnable=1 for the card (P2P_ENABLE=1 or p2p-enable.sh)
0000:03:00.0: TU102 (10de:1e07/10de:12fa), opt-in: P2P only with RMDynBar1P2PEnable=1 for the card (P2P_ENABLE=1 or p2p-enable.sh)
/home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia.ko sha256 ok, version 615.71.09, vermagic 6.12.122+deb13-amd64
/home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-modeset.ko sha256 ok, version 615.71.09, vermagic 6.12.122+deb13-amd64
/home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-drm.ko sha256 ok, version 615.71.09, vermagic 6.12.122+deb13-amd64
/home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-uvm.ko sha256 ok, version 615.71.09, vermagic 6.12.122+deb13-amd64
/home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-peermem.ko sha256 ok, version 615.71.09, vermagic 6.12.122+deb13-amd64
GSP firmware: /lib/firmware/nvidia/615.71.09/gsp_tu10x.bin
GSP firmware: /lib/firmware/nvidia/615.71.09/ucodes_tu10x.bin
stock fallback: /lib/modules/6.12.122+deb13-amd64/updates/dkms
modules.dep resolves:
  nvidia updates/dkms/nvidia.ko
  nvidia-modeset updates/dkms/nvidia-modeset.ko
  nvidia-drm updates/dkms/nvidia-drm.ko
  nvidia-uvm updates/dkms/nvidia-uvm.ko
  nvidia-peermem updates/dkms/nvidia-peermem.ko
== backup to /var/backups/p2p-modules/20270101-014155
+ mkdir -p /var/backups/p2p-modules/20270101-014155/lib/modules/6.12.122+deb13-amd64
+ cp -a /lib/modules/6.12.122+deb13-amd64/modules.alias /lib/modules/6.12.122+deb13-amd64/modules.alias.bin /lib/modules/6.12.122+deb13-amd64/modules.builtin /lib/modules/6.12.122+deb13-amd64/modules.builtin.alias.bin /lib/modules/6.12.122+deb13-amd64/modules.builtin.bin /lib/modules/6.12.122+deb13-amd64/modules.builtin.modinfo /lib/modules/6.12.122+deb13-amd64/modules.dep /lib/modules/6.12.122+deb13-amd64/modules.dep.bin /lib/modules/6.12.122+deb13-amd64/modules.devname /lib/modules/6.12.122+deb13-amd64/modules.order /lib/modules/6.12.122+deb13-amd64/modules.softdep /lib/modules/6.12.122+deb13-amd64/modules.symbols /lib/modules/6.12.122+deb13-amd64/modules.symbols.bin /lib/modules/6.12.122+deb13-amd64/modules.weakdep /var/backups/p2p-modules/20270101-014155/lib/modules/6.12.122+deb13-amd64/
== install
+ install -D -m 0644 /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia.ko /lib/modules/6.12.122+deb13-amd64/updates/p2p/nvidia.ko
+ install -D -m 0644 /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-modeset.ko /lib/modules/6.12.122+deb13-amd64/updates/p2p/nvidia-modeset.ko
+ install -D -m 0644 /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-drm.ko /lib/modules/6.12.122+deb13-amd64/updates/p2p/nvidia-drm.ko
+ install -D -m 0644 /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-uvm.ko /lib/modules/6.12.122+deb13-amd64/updates/p2p/nvidia-uvm.ko
+ install -D -m 0644 /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-peermem.ko /lib/modules/6.12.122+deb13-amd64/updates/p2p/nvidia-peermem.ko
+ install -m 0644 /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/SHA256SUMS /lib/modules/6.12.122+deb13-amd64/updates/p2p/SHA256SUMS
+ write /etc/depmod.d/p2p.conf:
    # Written by p2p-install.sh. Kernel 6.12.122+deb13-amd64 only: load the patched NVIDIA modules from updates/p2p.
    # Names must be the file names (with dashes). The kernel field is a regular expression ([.] and [+] are the characters
    # themselves). Remove with p2p-fallback.sh --yes.
    override nvidia ^6[.]12[.]122[+]deb13-amd64$ updates/p2p
    override nvidia-modeset ^6[.]12[.]122[+]deb13-amd64$ updates/p2p
    override nvidia-drm ^6[.]12[.]122[+]deb13-amd64$ updates/p2p
    override nvidia-uvm ^6[.]12[.]122[+]deb13-amd64$ updates/p2p
    override nvidia-peermem ^6[.]12[.]122[+]deb13-amd64$ updates/p2p
+ write /etc/modprobe.d/zz-nvidia-p2p.conf:
    # Written by p2p-install.sh. The per-device line (RMForceStaticBar1=0; RMDynBar1P2PEnable=1 for an opt-in card, =0 for P2P off)
    # stays in its own file; no global NVreg_RegistryDwords. Remove with p2p-fallback.sh --yes.
    options nvidia NVreg_EnableResizableBar=0
    options nvidia_uvm uvm_disable_hmm=1
+ depmod -a 6.12.122+deb13-amd64
== verify
(dry run: nothing changed; end of plan)
````

sudo contrib/p2p-install.sh --yes

```sh
== preflight (read-only)
0000:02:00.0: TU102 (10de:1e07/10de:12fa), opt-in: P2P only with RMDynBar1P2PEnable=1 for the card (P2P_ENABLE=1 or p2p-enable.sh)
0000:03:00.0: TU102 (10de:1e07/10de:12fa), opt-in: P2P only with RMDynBar1P2PEnable=1 for the card (P2P_ENABLE=1 or p2p-enable.sh)
/home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia.ko sha256 ok, version 615.71.09, vermagic 6.12.122+deb13-amd64
/home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-modeset.ko sha256 ok, version 615.71.09, vermagic 6.12.122+deb13-amd64
/home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-drm.ko sha256 ok, version 615.71.09, vermagic 6.12.122+deb13-amd64
/home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-uvm.ko sha256 ok, version 615.71.09, vermagic 6.12.122+deb13-amd64
/home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-peermem.ko sha256 ok, version 615.71.09, vermagic 6.12.122+deb13-amd64
GSP firmware: /lib/firmware/nvidia/615.71.09/gsp_tu10x.bin
GSP firmware: /lib/firmware/nvidia/615.71.09/ucodes_tu10x.bin
stock fallback: /lib/modules/6.12.122+deb13-amd64/updates/dkms
modules.dep resolves:
  nvidia updates/dkms/nvidia.ko
  nvidia-modeset updates/dkms/nvidia-modeset.ko
  nvidia-drm updates/dkms/nvidia-drm.ko
  nvidia-uvm updates/dkms/nvidia-uvm.ko
  nvidia-peermem updates/dkms/nvidia-peermem.ko
== backup to /var/backups/p2p-modules/20270101-014155
+ mkdir -p /var/backups/p2p-modules/20270101-014155/lib/modules/6.12.122+deb13-amd64
+ cp -a /lib/modules/6.12.122+deb13-amd64/modules.alias /lib/modules/6.12.122+deb13-amd64/modules.alias.bin /lib/modules/6.12.122+deb13-amd64/modules.builtin /lib/modules/6.12.122+deb13-amd64/modules.builtin.alias.bin /lib/modules/6.12.122+deb13-amd64/modules.builtin.bin /lib/modules/6.12.122+deb13-amd64/modules.builtin.modinfo /lib/modules/6.12.122+deb13-amd64/modules.dep /lib/modules/6.12.122+deb13-amd64/modules.dep.bin /lib/modules/6.12.122+deb13-amd64/modules.devname /lib/modules/6.12.122+deb13-amd64/modules.order /lib/modules/6.12.122+deb13-amd64/modules.softdep /lib/modules/6.12.122+deb13-amd64/modules.symbols /lib/modules/6.12.122+deb13-amd64/modules.symbols.bin /lib/modules/6.12.122+deb13-amd64/modules.weakdep /var/backups/p2p-modules/20270101-014155/lib/modules/6.12.122+deb13-amd64/
== install
+ install -D -m 0644 /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia.ko /lib/modules/6.12.122+deb13-amd64/updates/p2p/nvidia.ko
+ install -D -m 0644 /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-modeset.ko /lib/modules/6.12.122+deb13-amd64/updates/p2p/nvidia-modeset.ko
+ install -D -m 0644 /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-drm.ko /lib/modules/6.12.122+deb13-amd64/updates/p2p/nvidia-drm.ko
+ install -D -m 0644 /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-uvm.ko /lib/modules/6.12.122+deb13-amd64/updates/p2p/nvidia-uvm.ko
+ install -D -m 0644 /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-peermem.ko /lib/modules/6.12.122+deb13-amd64/updates/p2p/nvidia-peermem.ko
+ install -m 0644 /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/SHA256SUMS /lib/modules/6.12.122+deb13-amd64/updates/p2p/SHA256SUMS
+ write /etc/depmod.d/p2p.conf:
    # Written by p2p-install.sh. Kernel 6.12.122+deb13-amd64 only: load the patched NVIDIA modules from updates/p2p.
    # Names must be the file names (with dashes). The kernel field is a regular expression ([.] and [+] are the characters
    # themselves). Remove with p2p-fallback.sh --yes.
    override nvidia ^6[.]12[.]122[+]deb13-amd64$ updates/p2p
    override nvidia-modeset ^6[.]12[.]122[+]deb13-amd64$ updates/p2p
    override nvidia-drm ^6[.]12[.]122[+]deb13-amd64$ updates/p2p
    override nvidia-uvm ^6[.]12[.]122[+]deb13-amd64$ updates/p2p
    override nvidia-peermem ^6[.]12[.]122[+]deb13-amd64$ updates/p2p
+ write /etc/modprobe.d/zz-nvidia-p2p.conf:
    # Written by p2p-install.sh. The per-device line (RMForceStaticBar1=0; RMDynBar1P2PEnable=1 for an opt-in card, =0 for P2P off)
    # stays in its own file; no global NVreg_RegistryDwords. Remove with p2p-fallback.sh --yes.
    options nvidia NVreg_EnableResizableBar=0
    options nvidia_uvm uvm_disable_hmm=1
+ depmod -a 6.12.122+deb13-amd64
== verify
(dry run: nothing changed; end of plan)
(base) ubuntu@srv-ai-rnd7:~/SSD1/DL/geforce-dynbar1-p2p$ sudo contrib/p2p-install.sh --yes
== preflight (read-only)
0000:02:00.0: TU102 (10de:1e07/10de:12fa), opt-in: P2P only with RMDynBar1P2PEnable=1 for the card (P2P_ENABLE=1 or p2p-enable.sh)
0000:03:00.0: TU102 (10de:1e07/10de:12fa), opt-in: P2P only with RMDynBar1P2PEnable=1 for the card (P2P_ENABLE=1 or p2p-enable.sh)
/home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia.ko sha256 ok, version 615.71.09, vermagic 6.12.122+deb13-amd64
/home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-modeset.ko sha256 ok, version 615.71.09, vermagic 6.12.122+deb13-amd64
/home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-drm.ko sha256 ok, version 615.71.09, vermagic 6.12.122+deb13-amd64
/home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-uvm.ko sha256 ok, version 615.71.09, vermagic 6.12.122+deb13-amd64
/home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-peermem.ko sha256 ok, version 615.71.09, vermagic 6.12.122+deb13-amd64
GSP firmware: /lib/firmware/nvidia/615.71.09/gsp_tu10x.bin
GSP firmware: /lib/firmware/nvidia/615.71.09/ucodes_tu10x.bin
stock fallback: /lib/modules/6.12.122+deb13-amd64/updates/dkms
modules.dep resolves:
  nvidia updates/dkms/nvidia.ko
  nvidia-modeset updates/dkms/nvidia-modeset.ko
  nvidia-drm updates/dkms/nvidia-drm.ko
  nvidia-uvm updates/dkms/nvidia-uvm.ko
  nvidia-peermem updates/dkms/nvidia-peermem.ko
== backup to /var/backups/p2p-modules/20270101-014251
+ mkdir -p /var/backups/p2p-modules/20270101-014251/lib/modules/6.12.122+deb13-amd64
+ cp -a /lib/modules/6.12.122+deb13-amd64/modules.alias /lib/modules/6.12.122+deb13-amd64/modules.alias.bin /lib/modules/6.12.122+deb13-amd64/modules.builtin /lib/modules/6.12.122+deb13-amd64/modules.builtin.alias.bin /lib/modules/6.12.122+deb13-amd64/modules.builtin.bin /lib/modules/6.12.122+deb13-amd64/modules.builtin.modinfo /lib/modules/6.12.122+deb13-amd64/modules.dep /lib/modules/6.12.122+deb13-amd64/modules.dep.bin /lib/modules/6.12.122+deb13-amd64/modules.devname /lib/modules/6.12.122+deb13-amd64/modules.order /lib/modules/6.12.122+deb13-amd64/modules.softdep /lib/modules/6.12.122+deb13-amd64/modules.symbols /lib/modules/6.12.122+deb13-amd64/modules.symbols.bin /lib/modules/6.12.122+deb13-amd64/modules.weakdep /var/backups/p2p-modules/20270101-014251/lib/modules/6.12.122+deb13-amd64/
== install
+ install -D -m 0644 /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia.ko /lib/modules/6.12.122+deb13-amd64/updates/p2p/nvidia.ko
+ install -D -m 0644 /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-modeset.ko /lib/modules/6.12.122+deb13-amd64/updates/p2p/nvidia-modeset.ko
+ install -D -m 0644 /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-drm.ko /lib/modules/6.12.122+deb13-amd64/updates/p2p/nvidia-drm.ko
+ install -D -m 0644 /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-uvm.ko /lib/modules/6.12.122+deb13-amd64/updates/p2p/nvidia-uvm.ko
+ install -D -m 0644 /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/nvidia-peermem.ko /lib/modules/6.12.122+deb13-amd64/updates/p2p/nvidia-peermem.ko
+ install -m 0644 /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/kernel-open/SHA256SUMS /lib/modules/6.12.122+deb13-amd64/updates/p2p/SHA256SUMS
+ write /etc/depmod.d/p2p.conf:
    # Written by p2p-install.sh. Kernel 6.12.122+deb13-amd64 only: load the patched NVIDIA modules from updates/p2p.
    # Names must be the file names (with dashes). The kernel field is a regular expression ([.] and [+] are the characters
    # themselves). Remove with p2p-fallback.sh --yes.
    override nvidia ^6[.]12[.]122[+]deb13-amd64$ updates/p2p
    override nvidia-modeset ^6[.]12[.]122[+]deb13-amd64$ updates/p2p
    override nvidia-drm ^6[.]12[.]122[+]deb13-amd64$ updates/p2p
    override nvidia-uvm ^6[.]12[.]122[+]deb13-amd64$ updates/p2p
    override nvidia-peermem ^6[.]12[.]122[+]deb13-amd64$ updates/p2p
+ write /etc/modprobe.d/zz-nvidia-p2p.conf:
    # Written by p2p-install.sh. The per-device line (RMForceStaticBar1=0; RMDynBar1P2PEnable=1 for an opt-in card, =0 for P2P off)
    # stays in its own file; no global NVreg_RegistryDwords. Remove with p2p-fallback.sh --yes.
    options nvidia NVreg_EnableResizableBar=0
    options nvidia_uvm uvm_disable_hmm=1
+ depmod -a 6.12.122+deb13-amd64
== verify
  nvidia -> updates/p2p/nvidia.ko
  nvidia-modeset -> updates/p2p/nvidia-modeset.ko
  nvidia-drm -> updates/p2p/nvidia-drm.ko
  nvidia-uvm -> updates/p2p/nvidia-uvm.ko
  nvidia-peermem -> updates/p2p/nvidia-peermem.ko
  insmod /lib/modules/6.12.122+deb13-amd64/updates/p2p/nvidia.ko NVreg_RegistryDwordsPerDevice="pci=0000:02:00.0;RMForceStaticBar1=0;pci=0000:03:00.0;RMForceStaticBar1=0;" NVreg_EnableResizableBar=0
  insmod /lib/modules/6.12.122+deb13-amd64/updates/p2p/nvidia-uvm.ko uvm_disable_hmm=1
INSTALLED for 6.12.122+deb13-amd64; the running driver is unchanged. Reboot, then run /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/contrib/p2p-check.sh
Back to stock: /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/contrib/p2p-fallback.sh --yes   (add --live to swap the running driver too)
```




sudo reboot

cd /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p

sudo contrib/p2p-check.sh

```sh
(base) ubuntu@srv-ai-rnd7:~/SSD1/DL/geforce-dynbar1-p2p$ sudo contrib/p2p-check.sh
== modules (kernel 6.12.122+deb13-amd64)
PASS nvidia loaded from the patched build (/lib/modules/6.12.122+deb13-amd64/updates/p2p)
PASS nvidia-modeset loaded from the patched build (/lib/modules/6.12.122+deb13-amd64/updates/p2p)
PASS nvidia-drm loaded from the patched build (/lib/modules/6.12.122+deb13-amd64/updates/p2p)
PASS nvidia-uvm loaded from the patched build (/lib/modules/6.12.122+deb13-amd64/updates/p2p)
PASS modprobe resolves nvidia to /lib/modules/6.12.122+deb13-amd64/updates/p2p/nvidia.ko
PASS modprobe resolves nvidia-modeset to /lib/modules/6.12.122+deb13-amd64/updates/p2p/nvidia-modeset.ko
PASS modprobe resolves nvidia-drm to /lib/modules/6.12.122+deb13-amd64/updates/p2p/nvidia-drm.ko
PASS modprobe resolves nvidia-uvm to /lib/modules/6.12.122+deb13-amd64/updates/p2p/nvidia-uvm.ko
PASS modprobe resolves nvidia-peermem to /lib/modules/6.12.122+deb13-amd64/updates/p2p/nvidia-peermem.ko
NVRM version: NVIDIA UNIX Open Kernel Module for x86_64  615.71.09  Release Build  (ubuntu@srv-ai-rnd7)  Fri Jan  1 12:46:29 AM WIB 2027
== driver parameters
EnableResizableBar: 0
RegistryDwords: ""
RegistryDwordsPerDevice: "pci=0000:02:00.0;RMForceStaticBar1=0;RMDynBar1P2PEnable=1;pci=0000:03:00.0;RMForceStaticBar1=0;RMDynBar1P2PEnable=1;"
PASS per-device entry for 0000:02:00.0 (P2P_ENABLE='')
PASS per-device entry for 0000:03:00.0 (P2P_ENABLE='')
PASS no global RMDynBar1P2PEnable
PASS EnableResizableBar: 0
PASS nvidia.nv_dynbar1_calib=0
PASS nvidia.nv_dynbar1_delta=0
PASS nvidia.nv_hugetlb_pin_fast_path=0
PASS nvidia_uvm.uvm_disable_hmm=Y
PASS nvidia_uvm.uvm_bar1_gate_trips=0
counters: nvidia.nv_dynbar1_rm_p2p_refused=0 nvidia_uvm.uvm_bar1_gate_pairs=1
== GPUs
0000:02:00.0 driver nvidia, VRAM 22528 MiB, BAR1 Total 32768 MiB, lspci size=32G
PASS 0000:02:00.0 bound to nvidia
PASS 0000:02:00.0 BAR1 32768 MiB >= VRAM 22528 MiB
0000:03:00.0 driver nvidia, VRAM 22528 MiB, BAR1 Total 32768 MiB, lspci size=32G
PASS 0000:03:00.0 bound to nvidia
PASS 0000:03:00.0 BAR1 32768 MiB >= VRAM 22528 MiB
== cards and pairs
0000:02:00.0 10de:1e07/10de:12fa TU102 (opt-in), BAR1 32768 MiB, VRAM 22528 MiB, RMDynBar1P2PEnable running '1' next load '1'
0000:03:00.0 10de:1e07/10de:12fa TU102 (opt-in), BAR1 32768 MiB, VRAM 22528 MiB, RMDynBar1P2PEnable running '1' next load '1'
0000:02:00.0 <-> 0000:03:00.0: opted in (on, TU102 + TU102: RMDynBar1P2PEnable=1; not verified yet, please send a compatibility report)
== P2P (nvidia-smi topo)
        GPU0    GPU1
 GPU0   X       OK
 GPU1   OK      X

Legend:

  X    = Self
  OK   = Status Ok
  CNS  = Chipset not supported
  GNS  = GPU not supported
  TNS  = Topology not supported
  NS   = Not supported
  DR   = Disabled by regkey
  U    = Unknown
PASS topo -p2p r 0000:02:00.0 <-> 0000:03:00.0: OK (P2P offered; no data check)
        GPU0    GPU1
 GPU0   X       OK
 GPU1   OK      X

Legend:

  X    = Self
  OK   = Status Ok
  CNS  = Chipset not supported
  GNS  = GPU not supported
  TNS  = Topology not supported
  NS   = Not supported
  DR   = Disabled by regkey
  U    = Unknown
PASS topo -p2p w 0000:02:00.0 <-> 0000:03:00.0: OK (P2P offered; no data check)
== kernel log this boot
PASS Xid lines: 0
PASS AER lines: 0
PASS DMAR lines: 0
PASS init failures lines: 0
DynBar1P2P refusal lines: 0
unixCallVideoBIOS 'vesa call failed' lines: 0 (benign, logged at nvidia_drm unload)
SETUP OK, DATA NOT CHECKED: nothing above moves data; /home/ubuntu/SSD1/DL/geforce-dynbar1-p2p/contrib/p2p-check.sh --integrity checks every byte
```


# ======= SUDAH AMAN


## 16c. VRAMShare too: one build, one install  (SKIP VRAMSHARE)

https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus/blob/main/docs/procedure.md#why-step-12-is-needed
SKIP VRAMSHARE

https://github.com/Cinderella-Man/vramshare
https://github.com/Cinderella-Man/ComfyUI-GPU-Offload

MENGGABUNGKAN VRAM GPU

EX : AMD+NVIDIA (PAKE CROSS FIRE X NVLINK)
AMD/INTEL pake CUDA LOL

## 17. Kernel and driver updates

UNTUK DISABLE UPDATE DEBIAN_DISABLE_UPDATE.md
HANYA UNTUK  UPDATE
https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus/blob/main/docs/procedure.md#why-step-12-is-needed



# FINISH


cd /home/ubuntu/SSD1/DL/cuda-samples/build/Samples/5_Domain_Specific/p2pBandwidthLatencyTest

sudo ./p2pBandwidthLatencyTest

































