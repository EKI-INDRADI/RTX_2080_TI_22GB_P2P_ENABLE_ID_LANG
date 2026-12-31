E5 2673 V3
DDR3 1866 ECC - 16GB X4 (64GB) 
<details>
<summary>X99 DDR3 (ODM CHINA)</summary>

![X99 DDR3 (ODM CHINA)](https://p16-images-sign-sg.tokopedia-static.net/tos-alisg-i-aphluv4xwc-sg/img/VqbcmM/2023/11/23/8dc6429d-4190-4e5d-8c34-664661df1f8d.jpg~tplv-aphluv4xwc-resize-jpeg:700:0.jpeg?lk3s=0ccea506&x-expires=1798747686&x-signature=VFGASV0W7zCZAyAA2WRlQ1OFlMU%3D&x-signature-webp=6bjmc8aSeVSqC9%2F2k1sfE5%2BnDxs%3D)

</details>





```sh
(base) ubuntu@srv-ai-rnd7:~$ cat /etc/os-release
PRETTY_NAME="Debian GNU/Linux 13 (trixie)"
NAME="Debian GNU/Linux"
VERSION_ID="13"
VERSION="13 (trixie)"
VERSION_CODENAME=trixie
DEBIAN_VERSION_FULL=13.8
ID=debian
HOME_URL="https://www.debian.org/"
SUPPORT_URL="https://www.debian.org/support"
BUG_REPORT_URL="https://bugs.debian.org/"

(base) ubuntu@srv-ai-rnd7:~$ lsb_release -a
No LSB modules are available.
Distributor ID: Debian
Description:    Debian GNU/Linux 13 (trixie)
Release:        13
Codename:       trixie
```

```sh
(base) ubuntu@srv-ai-rnd7:~$ sudo lspci -vv -s 02:00.0 | grep -E 'Region 1|BAR 1'
        Region 1: Memory at 380000000000 (64-bit, prefetchable) [size=32G]
                BAR 1: current size: 32GB, supported: 64MB 128MB 256MB 512MB 1GB 2GB 4GB 8GB 16GB 32GB
(base) ubuntu@srv-ai-rnd7:~$ sudo lspci -vv -s 03:00.0 | grep -E 'Region 1|BAR 1'
        Region 1: Memory at 381000000000 (64-bit, prefetchable) [size=32G]
                BAR 1: current size: 32GB, supported: 64MB 128MB 256MB 512MB 1GB 2GB 4GB 8GB 16GB 32GB
```

```sh
(base) ubuntu@srv-ai-rnd7:~$ nvidia-smi
Thu Dec 31 23:44:28 2026
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 615.71.09              KMD Version: 615.71.09     CUDA UMD Version: 13.4     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA GeForce RTX 2080 Ti     Off |   00000000:02:00.0 Off |                  N/A |
| 31%   37C    P8             23W /  250W |       6MiB /  22528MiB |      0%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+
|   1  NVIDIA GeForce RTX 2080 Ti     Off |   00000000:03:00.0  On |                  N/A |
| 33%   39C    P8             22W /  250W |      46MiB /  22528MiB |      0%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|    0   N/A  N/A            1975      G   /usr/lib/xorg/Xorg                        4MiB |
|    1   N/A  N/A            1975      G   /usr/lib/xorg/Xorg                       35MiB |
+-----------------------------------------------------------------------------------------+
```


```sh
(base) ubuntu@srv-ai-rnd7:~/SSD1/DL/cuda-samples/build/Samples/5_Domain_Specific/p2pBandwidthLatencyTest$ sudo ./p2pBandwidthLatencyTest
[P2P (Peer-to-Peer) GPU Bandwidth Latency Test]
Device: 0, NVIDIA GeForce RTX 2080 Ti, pciBusID: 2, pciDeviceID: 0, pciDomainID:0
Device: 1, NVIDIA GeForce RTX 2080 Ti, pciBusID: 3, pciDeviceID: 0, pciDomainID:0
Device=0 CAN Access Peer Device=1
Device=1 CAN Access Peer Device=0

***NOTE: In case a device doesn't have P2P access to other one, it falls back to normal memcopy procedure.
So you can see lesser Bandwidth (GB/s) and unstable Latency (us) in those cases.

P2P Connectivity Matrix
     D\D     0     1
     0       1     1
     1       1     1
Unidirectional P2P=Disabled Bandwidth Matrix (GB/s)
   D\D     0      1
     0 486.86   5.85
     1   5.87 483.94
Unidirectional P2P=Enabled Bandwidth (P2P Writes) Matrix (GB/s)
   D\D     0      1
     0 489.83  10.27
     1  10.27 484.55
Bidirectional P2P=Disabled Bandwidth Matrix (GB/s)
   D\D     0      1
     0 490.43   8.64
     1   8.66 486.74
Bidirectional P2P=Enabled Bandwidth Matrix (GB/s)
   D\D     0      1
     0 483.73  18.03
     1  18.05 486.29
P2P=Disabled Latency Matrix (us)
   GPU     0      1
     0   1.33  20.08
     1  11.73   1.38

   CPU     0      1
     0   2.83   6.73
     1   6.85   2.95
P2P=Enabled Latency (P2P Writes) Matrix (us)
   GPU     0      1
     0   1.36   0.94
     1   0.99   1.37

   CPU     0      1
     0   2.81   2.21
     1   2.23   2.79

NOTE: The CUDA Samples are not meant for performance measurements. Results may vary when GPU Boost is enabled.
```

GUIDE : 
000_REBAR_TURING.txt
001_P2P_TURING_PROCEDURE.txt


## **5. References & Special Thanks**

Special thanks to the developers and contributors behind the following projects for their research, tools, and contributions to NVIDIA GPU P2P, NVLink, and Resizable BAR support.

1\. **How to Enable P2P on NVIDIA GPUs (Cinderella-Man)**\
[https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus](https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus?utm_source=chatgpt.com)

2\. **GeForce BAR1 Resize (Cinderella-Man)**\
[https://github.com/Cinderella-Man/geforce-bar1-resize](https://github.com/Cinderella-Man/geforce-bar1-resize?utm_source=chatgpt.com)

3\. **GeForce Dynamic BAR1 P2P (Cinderella-Man)**\
[https://github.com/Cinderella-Man/geforce-dynbar1-p2p](https://github.com/Cinderella-Man/geforce-dynbar1-p2p?utm_source=chatgpt.com)

**Thanks to all developers and contributors for making these experiments and performance improvements possible.**