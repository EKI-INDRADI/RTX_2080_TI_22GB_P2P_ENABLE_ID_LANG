BALIKIN P2P PATCH nyA KE SEMULA

- REPAIR BACKUP YANG BENAR KE libcuda.so.610.57.04
sudo cp -L /usr/lib/x86_64-linux-gnu/libcuda.so.1.original_before_patch_20261230 /usr/lib/x86_64-linux-gnu/libcuda.so.610.57.04
sudo nano /etc/default/grub

GRUB_CMDLINE_LINUX_DEFAULT="quiet intel_iommu=on iommu=pt"

sudo update-grub
sudo update-initramfs -u -k all
sudo reboot





# ================ START

Periksa BIOS X99:(advanced -> PCIE)
- Above 4G Decoding: Enabled
- CSM: Disabled (boot UEFI)
- PCIe 64-bit resource allocation: Enabled, jika tersedia
- Re-Size BAR: Disabled

https://github.com/Cinderella-Man/how-to-enable-resizable-bar-on-rtx-20-and-gtx-16-gpus
The setting's name differs between board makers. MSI: Above 4G memory/Crypto Currency mining. ASUS, Gigabyte and ASRock: Above 4G Decoding. Turn it on, save, and boot Linux. If your BIOS has a Re-Size BAR Support option, you can leave it as it is: an RTX 20 or GTX 16 card offers no more than 256 MB either way.

Pada bagian Status tertulis:
- RTX 3080 12GB berhasil diperbesar dari 256 MiB menjadi 16 GiB dengan Resizable BAR OFF di BIOS.
- RTX 4080 SUPER juga berhasil dengan Resizable BAR OFF di BIOS.

Untuk prosedur geforce-bar1-resize Turing (RTX 2080 Ti), sementara jangan aktifkan Re-Size BAR di BIOS. Biarkan Disabled/Auto (default).

Alasannya:
- Proyek ini menggunakan mekanisme VSEC NVIDIA melalui route 0x610.
- BAR1 akan diatur melalui mekanisme khusus, bukan mengandalkan Re-Size BAR standar BIOS.




sudo apt install build-essential gcc
sudo apt-get install build-essential libglvnd-dev pkg-config
sudo apt install -y build-essential gcc make linux-headers-$(uname -r)


GUIDE : https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus/blob/main/docs/turing.md

cd  /home/ubuntu/SSD1/DL
git clone https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus


REFERENCE : https://github.com/aikitoria/open-gpu-kernel-modules/tree/615.71.09-p2p
PAKE DRIVER 615.71.09 https://www.nvidia.com/en-us/drivers/details/278450/ (MINIMAL KERNEL 6.12.122+deb13-amd64)
BACA REQUIREMENT DRIVER 615.71.09 : https://docs.nvidia.com/datacenter/tesla/tesla-release-notes-615-71-09/index.html

```sh
uname -r
6.12.122+deb13-amd64

gcc --version
gcc (Debian 14.2.0-19) 14.2.0
Copyright (C) 2024 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.


dkms status
nvidia/610.57.04, 6.12.122+deb13-amd64, x86_64: installed
```


sudo systemctl stop lightdm
sudo nvidia-uninstall

echo "=== NVIDIA MODULE ==="
lsmod | grep nvidia

echo "=== NVIDIA LIBRARY ==="
ls -lh /usr/lib/x86_64-linux-gnu/libcuda.so*

echo "=== NVIDIA COMMAND ==="
which nvidia-smi


cd /home/ubuntu/SSD1/DL
wget https://us.download.nvidia.com/XFree86/Linux-x86_64/615.71.09/NVIDIA-Linux-x86_64-615.71.09.run
sudo chmod +x NVIDIA-Linux-x86_64-615.71.09.run
sudo ./NVIDIA-Linux-x86_64-615.71.09.run

GPL
kdms rebuild

(base) ubuntu@srv-ai-rnd7:~$ nvidia-smi
Thu Dec 31 21:58:23 2026
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 615.71.09              KMD Version: 615.71.09     CUDA UMD Version: 13.4     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA GeForce RTX 2080 Ti     Off |   00000000:02:00.0 Off |                  N/A |
| 46%   50C    P8             23W /  250W |       6MiB /  22528MiB |      0%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+
|   1  NVIDIA GeForce RTX 2080 Ti     Off |   00000000:03:00.0  On |                  N/A |
| 48%   50C    P8             25W /  250W |     108MiB /  22528MiB |      0%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|    0   N/A  N/A            1240      G   /usr/lib/xorg/Xorg                        4MiB |
|    1   N/A  N/A            1240      G   /usr/lib/xorg/Xorg                       73MiB |
+-----------------------------------------------------------------------------------------+


sudo reboot


# ================= T1

cd /home/ubuntu/SSD1/DL
git clone https://github.com/Cinderella-Man/geforce-bar1-resize.git
cd geforce-bar1-resize
git checkout 0fe3e4b2a62fde1dcf1e0c32ebdead6db1d43737
git rev-parse HEAD
cari tau PCI BUS
```sh
nvidia-smi --query-gpu=name,memory.total,pci.bus_id --format=csv
NVIDIA GeForce RTX 2080 Ti, 22528 MiB, 00000000:02:00.0
NVIDIA GeForce RTX 2080 Ti, 22528 MiB, 00000000:03:00.0

sudo scripts/geforce-bar1-resize check --vram 22G 0000:02:00.0
sudo scripts/geforce-bar1-resize check --vram 22G 0000:03:00.0
```

CEK
```sh
(base) ubuntu@srv-ai-rnd7:~/SSD1/DL/geforce-bar1-resize$ sudo scripts/geforce-bar1-resize check --vram 22G 0000:02:00.0
== 0000:02:00.0
  ids     10de:1e07/10de:12fa class 0x030000 driver nvidia boot_vga 0
  vBIOS   90.02.42.00.f9
  ReBAR   capability 0xbb0, BAR1 entry 0xbbc=00001c00 0xbc0=00000801, lists up to 256 MiB
  BAR1    256 MiB, resource1_resize 00000000000001c0
  VSEC    0x600 9001000b 0x604 02410001 0x60c 00001801 0x610 00001001
  ok   S1 VSEC (ID 000b v1) at 0x600 in the capability chain
  ok   S2 VSEC header ID 0001 rev 1 len 024
  ok   S3 0x60c FB_SIZE_OVERRIDE supported, reserved bits 0
  ok   S4 0x610 reserved bits 0, stock or armed
  ok   S5 XVE layout: ReBAR at 0xbb0, BAR1 entry at 0xbbc
  ok   S6 type 0 endpoint
  size    VRAM 22528 MiB (--vram), target 32768 MiB, BAR1 256 MiB
  console no
  path    0000:00:02.0 8086:2f04 root port, prefetchable window 0x0000383fe0000000..0x0000383ff20fffff (289 MiB, 64-bit)
  switch  behind a PCIe switch: no
  label   untested (no compatibility report matches 10de:1e07/10de:12fa route 0x610 n=9; docs/hardware.md)
  PLAN    arm 0x610 VAL=9, resize to 32768 MiB
  driver  RMForceStaticBar1=0 (0x610 route; docs/driver-option.md)
(base) ubuntu@srv-ai-rnd7:~/SSD1/DL/geforce-bar1-resize$ sudo scripts/geforce-bar1-resize check --vram 22G 0000:03:00.0
== 0000:03:00.0
  ids     10de:1e07/10de:12fa class 0x030000 driver nvidia boot_vga 1
  vBIOS   90.02.42.00.f9
  ReBAR   capability 0xbb0, BAR1 entry 0xbbc=00001c00 0xbc0=00000801, lists up to 256 MiB
  BAR1    256 MiB, resource1_resize 00000000000001c0
  VSEC    0x600 9001000b 0x604 02410001 0x60c 00001801 0x610 00001001
  ok   S1 VSEC (ID 000b v1) at 0x600 in the capability chain
  ok   S2 VSEC header ID 0001 rev 1 len 024
  ok   S3 0x60c FB_SIZE_OVERRIDE supported, reserved bits 0
  ok   S4 0x610 reserved bits 0, stock or armed
  ok   S5 XVE layout: ReBAR at 0xbb0, BAR1 entry at 0xbbc
  ok   S6 type 0 endpoint
  size    VRAM 22528 MiB (--vram), target 32768 MiB, BAR1 256 MiB
  console yes (firmware framebuffer: none found in its BARs)
  path    0000:00:03.0 8086:2f08 root port, prefetchable window 0x0000383fc0000000..0x0000383fd20fffff (289 MiB, 64-bit)
  switch  behind a PCIe switch: no
  label   untested (no compatibility report matches 10de:1e07/10de:12fa route 0x610 n=9; docs/hardware.md)
  PLAN    arm 0x610 VAL=9, resize to 32768 MiB
  driver  RMForceStaticBar1=0 (0x610 route; docs/driver-option.md)
(base) ubuntu@srv-ai-rnd7:~/SSD1/DL/geforce-bar1-resize$
```

```sh
sudo lspci -vv -s 00:02.0

00:02.0 PCI bridge: Intel Corporation Xeon E7 v3/Xeon E5 v3/Core i7 PCI Express Root Port 2 (rev 02) (prog-if 00 [Normal decode])
        Subsystem: Intel Corporation Device 0000
        Control: I/O+ Mem+ BusMaster+ SpecCycle- MemWINV- VGASnoop- ParErr- Stepping- SERR- FastB2B- DisINTx+
        Status: Cap+ 66MHz- UDF- FastB2B- ParErr- DEVSEL=fast >TAbort- <TAbort- <MAbort- >SERR- <PERR- INTx-
        Latency: 0, Cache Line Size: 64 bytes
        Interrupt: pin A routed to IRQ 30
        IOMMU group: 15
        Bus: primary=00, secondary=02, subordinate=02, sec-latency=0
        I/O behind bridge: e000-efff [size=4K] [16-bit]
        Memory behind bridge: fa000000-fb0fffff [size=17M] [32-bit]
        Prefetchable memory behind bridge: 383fe0000000-383ff20fffff [size=289M] [32-bit]
        Secondary status: 66MHz- FastB2B- ParErr- DEVSEL=fast >TAbort- <TAbort- <MAbort- <SERR- <PERR-
        BridgeCtl: Parity- SERR+ NoISA- VGA- VGA16+ MAbort- >Reset- FastB2B-
                PriDiscTmr- SecDiscTmr- DiscTmrStat- DiscTmrSERREn-
        Capabilities: [40] Subsystem: Intel Corporation Device 0000
        Capabilities: [60] MSI: Enable+ Count=1/2 Maskable+ 64bit-
                Address: fee00278  Data: 0000
                Masking: 00000002  Pending: 00000000
        Capabilities: [90] Express (v2) Root Port (Slot+), IntMsgNum 0
                DevCap: MaxPayload 256 bytes, PhantFunc 0
                        ExtTag- RBE+ TEE-IO-
                DevCtl: CorrErr+ NonFatalErr+ FatalErr+ UnsupReq+
                        RlxdOrd- ExtTag- PhantFunc- AuxPwr- NoSnoop-
                        MaxPayload 128 bytes, MaxReadReq 128 bytes
                DevSta: CorrErr- NonFatalErr- FatalErr- UnsupReq- AuxPwr- TransPend-
                LnkCap: Port #3, Speed 8GT/s, Width x16, ASPM L1, Exit Latency L1 <16us
                        ClockPM- Surprise+ LLActRep+ BwNot+ ASPMOptComp+
                LnkCtl: ASPM L1 Enabled; RCB 64 bytes, LnkDisable- CommClk+
                        ExtSynch- ClockPM- AutWidDis- BWInt- AutBWInt-
                LnkSta: Speed 2.5GT/s, Width x16
                        TrErr- Train- SlotClk+ DLActive+ BWMgmt+ ABWMgmt+
                SltCap: AttnBtn- PwrCtrl- MRL- AttnInd- PwrInd- HotPlug- Surprise-
                        Slot #6, PowerLimit 0W; Interlock- NoCompl-
                SltCtl: Enable: AttnBtn- PwrFlt- MRL- PresDet- CmdCplt- HPIrq- LinkChg-
                        Control: AttnInd Off, PwrInd Off, Power- Interlock-
                SltSta: Status: AttnBtn- PowerFlt- MRL- CmdCplt- PresDet+ Interlock-
                        Changed: MRL- PresDet- LinkState-
                RootCap: CRSVisible+
                RootCtl: ErrCorrectable- ErrNon-Fatal- ErrFatal- PMEIntEna+ CRSVisible+
                RootSta: PME ReqID 0000, PMEStatus- PMEPending-
                DevCap2: Completion Timeout: Range BCD, TimeoutDis+ NROPrPrP- LTR-
                         10BitTagComp- 10BitTagReq- OBFF Not Supported, ExtFmt- EETLPPrefix-
                         EmergencyPowerReduction Not Supported, EmergencyPowerReductionInit-
                         FRS- LN System CLS Not Supported, TPHComp+ ExtTPHComp- ARIFwd+
                         AtomicOpsCap: Routing- 32bit+ 64bit+ 128bitCAS+
                DevCtl2: Completion Timeout: 50us to 50ms, TimeoutDis- ARIFwd-
                         AtomicOpsCtl: ReqEn- EgressBlck-
                         IDOReq- IDOCompl- LTR- EmergencyPowerReductionReq-
                         10BitTagReq- OBFF Disabled, EETLPPrefixBlk-
                LnkCap2: Supported Link Speeds: 2.5-8GT/s, Crosslink- Retimer- 2Retimers- DRS-
                LnkCtl2: Target Link Speed: 8GT/s, EnterCompliance- SpeedDis-
                         Transmit Margin: Normal Operating Range, EnterModifiedCompliance- ComplianceSOS-
                         Compliance Preset/De-emphasis: -6dB de-emphasis, 0dB preshoot
                LnkSta2: Current De-emphasis Level: -6dB, EqualizationComplete+ EqualizationPhase1+
                         EqualizationPhase2+ EqualizationPhase3+ LinkEqualizationRequest-
                         Retimer- 2Retimers- CrosslinkRes: unsupported
        Capabilities: [e0] Power Management version 3
                Flags: PMEClk- DSI- D1- D2- AuxCurrent=0mA PME(D0+,D1-,D2-,D3hot+,D3cold+)
                Status: D0 NoSoftRst+ PME-Enable- DSel=0 DScale=0 PME-
        Capabilities: [100 v1] Vendor Specific Information: ID=0002 Rev=0 Len=00c <?>
        Capabilities: [110 v1] Access Control Services
                ACSCap: SrcValid+ TransBlk+ ReqRedir+ CmpltRedir+ UpstreamFwd+ EgressCtrl- DirectTrans-
                ACSCtl: SrcValid+ TransBlk- ReqRedir+ CmpltRedir+ UpstreamFwd+ EgressCtrl- DirectTrans-
        Capabilities: [148 v1] Advanced Error Reporting
                UESta:  DLP- SDES- TLP- FCP- CmpltTO- CmpltAbrt- UnxCmplt- RxOF- MalfTLP-
                        ECRC- UnsupReq- ACSViol- UncorrIntErr- BlockedTLP- AtomicOpBlocked- TLPBlockedErr-
                        PoisonTLPBlocked- DMWrReqBlocked- IDECheck- MisIDETLP- PCRC_CHECK- TLPXlatBlocked-
                UEMsk:  DLP- SDES- TLP- FCP- CmpltTO- CmpltAbrt- UnxCmplt- RxOF- MalfTLP-
                        ECRC- UnsupReq- ACSViol- UncorrIntErr- BlockedTLP- AtomicOpBlocked- TLPBlockedErr-
                        PoisonTLPBlocked- DMWrReqBlocked- IDECheck- MisIDETLP- PCRC_CHECK- TLPXlatBlocked-
                UESvrt: DLP+ SDES+ TLP- FCP+ CmpltTO- CmpltAbrt- UnxCmplt- RxOF+ MalfTLP+
                        ECRC- UnsupReq- ACSViol- UncorrIntErr- BlockedTLP- AtomicOpBlocked- TLPBlockedErr-
                        PoisonTLPBlocked- DMWrReqBlocked- IDECheck- MisIDETLP- PCRC_CHECK- TLPXlatBlocked-
                CESta:  RxErr- BadTLP- BadDLLP- Rollover- Timeout- AdvNonFatalErr- CorrIntErr- HeaderOF-
                CEMsk:  RxErr- BadTLP- BadDLLP- Rollover- Timeout- AdvNonFatalErr+ CorrIntErr- HeaderOF-
                AERCap: First Error Pointer: 00, ECRCGenCap- ECRCGenEn- ECRCChkCap- ECRCChkEn-
                        MultHdrRecCap- MultHdrRecEn- TLPPfxPres- HdrLogCap-
                HeaderLog: 00000000 00000000 00000000 00000000
                RootCmd: CERptEn+ NFERptEn+ FERptEn+
                RootSta: CERcvd- MultCERcvd- UERcvd- MultUERcvd-
                         FirstFatal- NonFatalMsg- FatalMsg- IntMsgNum 0
                ErrorSrc: ERR_COR: 0000 ERR_FATAL/NONFATAL: 0000
        Capabilities: [1d0 v1] Vendor Specific Information: ID=0003 Rev=1 Len=00a <?>
        Capabilities: [250 v1] Secondary PCI Express
                LnkCtl3: LnkEquIntrruptEn- PerformEqu-
                LaneErrStat: LaneErr at lane: 0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15
        Capabilities: [280 v1] Vendor Specific Information: ID=0005 Rev=3 Len=018 <?>
        Capabilities: [300 v1] Vendor Specific Information: ID=0008 Rev=0 Len=038 <?>
        Kernel driver in use: pcieport

sudo lspci -vv -s 00:03.0

00:03.0 PCI bridge: Intel Corporation Xeon E7 v3/Xeon E5 v3/Core i7 PCI Express Root Port 3 (rev 02) (prog-if 00 [Normal decode])
        Subsystem: Intel Corporation Device 0000
        Control: I/O+ Mem+ BusMaster+ SpecCycle- MemWINV- VGASnoop- ParErr- Stepping- SERR- FastB2B- DisINTx+
        Status: Cap+ 66MHz- UDF- FastB2B- ParErr- DEVSEL=fast >TAbort- <TAbort- <MAbort- >SERR- <PERR- INTx-
        Latency: 0, Cache Line Size: 64 bytes
        Interrupt: pin A routed to IRQ 31
        IOMMU group: 16
        Bus: primary=00, secondary=03, subordinate=03, sec-latency=0
        I/O behind bridge: d000-dfff [size=4K] [16-bit]
        Memory behind bridge: f8000000-f90fffff [size=17M] [32-bit]
        Prefetchable memory behind bridge: 383fc0000000-383fd20fffff [size=289M] [32-bit]
        Secondary status: 66MHz- FastB2B- ParErr- DEVSEL=fast >TAbort- <TAbort- <MAbort- <SERR- <PERR-
        BridgeCtl: Parity- SERR+ NoISA- VGA- VGA16+ MAbort- >Reset- FastB2B-
                PriDiscTmr- SecDiscTmr- DiscTmrStat- DiscTmrSERREn-
        Capabilities: [40] Subsystem: Intel Corporation Device 0000
        Capabilities: [60] MSI: Enable+ Count=1/2 Maskable+ 64bit-
                Address: fee00298  Data: 0000
                Masking: 00000002  Pending: 00000000
        Capabilities: [90] Express (v2) Root Port (Slot+), IntMsgNum 0
                DevCap: MaxPayload 256 bytes, PhantFunc 0
                        ExtTag- RBE+ TEE-IO-
                DevCtl: CorrErr+ NonFatalErr+ FatalErr+ UnsupReq+
                        RlxdOrd- ExtTag- PhantFunc- AuxPwr- NoSnoop-
                        MaxPayload 128 bytes, MaxReadReq 128 bytes
                DevSta: CorrErr- NonFatalErr- FatalErr- UnsupReq- AuxPwr- TransPend-
                LnkCap: Port #7, Speed 8GT/s, Width x16, ASPM L1, Exit Latency L1 <16us
                        ClockPM- Surprise+ LLActRep+ BwNot+ ASPMOptComp+
                LnkCtl: ASPM L1 Enabled; RCB 64 bytes, LnkDisable- CommClk+
                        ExtSynch- ClockPM- AutWidDis- BWInt- AutBWInt-
                LnkSta: Speed 2.5GT/s, Width x16
                        TrErr- Train- SlotClk+ DLActive+ BWMgmt+ ABWMgmt+
                SltCap: AttnBtn- PwrCtrl- MRL- AttnInd- PwrInd- HotPlug- Surprise-
                        Slot #4, PowerLimit 0W; Interlock- NoCompl-
                SltCtl: Enable: AttnBtn- PwrFlt- MRL- PresDet- CmdCplt- HPIrq- LinkChg-
                        Control: AttnInd Off, PwrInd Off, Power- Interlock-
                SltSta: Status: AttnBtn- PowerFlt- MRL- CmdCplt- PresDet+ Interlock-
                        Changed: MRL- PresDet- LinkState-
                RootCap: CRSVisible+
                RootCtl: ErrCorrectable- ErrNon-Fatal- ErrFatal- PMEIntEna+ CRSVisible+
                RootSta: PME ReqID 0000, PMEStatus- PMEPending-
                DevCap2: Completion Timeout: Range BCD, TimeoutDis+ NROPrPrP- LTR-
                         10BitTagComp- 10BitTagReq- OBFF Not Supported, ExtFmt- EETLPPrefix-
                         EmergencyPowerReduction Not Supported, EmergencyPowerReductionInit-
                         FRS- LN System CLS Not Supported, TPHComp+ ExtTPHComp- ARIFwd+
                         AtomicOpsCap: Routing- 32bit+ 64bit+ 128bitCAS+
                DevCtl2: Completion Timeout: 50us to 50ms, TimeoutDis- ARIFwd-
                         AtomicOpsCtl: ReqEn- EgressBlck-
                         IDOReq- IDOCompl- LTR- EmergencyPowerReductionReq-
                         10BitTagReq- OBFF Disabled, EETLPPrefixBlk-
                LnkCap2: Supported Link Speeds: 2.5-8GT/s, Crosslink- Retimer- 2Retimers- DRS-
                LnkCtl2: Target Link Speed: 8GT/s, EnterCompliance- SpeedDis-
                         Transmit Margin: Normal Operating Range, EnterModifiedCompliance- ComplianceSOS-
                         Compliance Preset/De-emphasis: -6dB de-emphasis, 0dB preshoot
                LnkSta2: Current De-emphasis Level: -6dB, EqualizationComplete+ EqualizationPhase1+
                         EqualizationPhase2+ EqualizationPhase3+ LinkEqualizationRequest-
                         Retimer- 2Retimers- CrosslinkRes: unsupported
        Capabilities: [e0] Power Management version 3
                Flags: PMEClk- DSI- D1- D2- AuxCurrent=0mA PME(D0+,D1-,D2-,D3hot+,D3cold+)
                Status: D0 NoSoftRst+ PME-Enable- DSel=0 DScale=0 PME-
        Capabilities: [100 v1] Vendor Specific Information: ID=0002 Rev=0 Len=00c <?>
        Capabilities: [110 v1] Access Control Services
                ACSCap: SrcValid+ TransBlk+ ReqRedir+ CmpltRedir+ UpstreamFwd+ EgressCtrl- DirectTrans-
                ACSCtl: SrcValid+ TransBlk- ReqRedir+ CmpltRedir+ UpstreamFwd+ EgressCtrl- DirectTrans-
        Capabilities: [148 v1] Advanced Error Reporting
                UESta:  DLP- SDES- TLP- FCP- CmpltTO- CmpltAbrt- UnxCmplt- RxOF- MalfTLP-
                        ECRC- UnsupReq- ACSViol- UncorrIntErr- BlockedTLP- AtomicOpBlocked- TLPBlockedErr-
                        PoisonTLPBlocked- DMWrReqBlocked- IDECheck- MisIDETLP- PCRC_CHECK- TLPXlatBlocked-
                UEMsk:  DLP- SDES- TLP- FCP- CmpltTO- CmpltAbrt- UnxCmplt- RxOF- MalfTLP-
                        ECRC- UnsupReq- ACSViol- UncorrIntErr- BlockedTLP- AtomicOpBlocked- TLPBlockedErr-
                        PoisonTLPBlocked- DMWrReqBlocked- IDECheck- MisIDETLP- PCRC_CHECK- TLPXlatBlocked-
                UESvrt: DLP+ SDES+ TLP- FCP+ CmpltTO- CmpltAbrt- UnxCmplt- RxOF+ MalfTLP+
                        ECRC- UnsupReq- ACSViol- UncorrIntErr- BlockedTLP- AtomicOpBlocked- TLPBlockedErr-
                        PoisonTLPBlocked- DMWrReqBlocked- IDECheck- MisIDETLP- PCRC_CHECK- TLPXlatBlocked-
                CESta:  RxErr- BadTLP- BadDLLP- Rollover- Timeout- AdvNonFatalErr- CorrIntErr- HeaderOF-
                CEMsk:  RxErr- BadTLP- BadDLLP- Rollover- Timeout- AdvNonFatalErr+ CorrIntErr- HeaderOF-
                AERCap: First Error Pointer: 00, ECRCGenCap- ECRCGenEn- ECRCChkCap- ECRCChkEn-
                        MultHdrRecCap- MultHdrRecEn- TLPPfxPres- HdrLogCap-
                HeaderLog: 00000000 00000000 00000000 00000000
                RootCmd: CERptEn+ NFERptEn+ FERptEn+
                RootSta: CERcvd- MultCERcvd- UERcvd- MultUERcvd-
                         FirstFatal- NonFatalMsg- FatalMsg- IntMsgNum 0
                ErrorSrc: ERR_COR: 0000 ERR_FATAL/NONFATAL: 0000
        Capabilities: [1d0 v1] Vendor Specific Information: ID=0003 Rev=1 Len=00a <?>
        Capabilities: [250 v1] Secondary PCI Express
                LnkCtl3: LnkEquIntrruptEn- PerformEqu-
                LaneErrStat: LaneErr at lane: 0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15
        Capabilities: [280 v1] Vendor Specific Information: ID=0005 Rev=3 Len=018 <?>
        Capabilities: [300 v1] Vendor Specific Information: ID=0008 Rev=0 Len=038 <?>
        Kernel driver in use: pcieport

sudo lspci -vv -s 02:00.0 | grep -E 'Region 1|Resizable BAR'

        Region 1: Memory at 383fe0000000 (64-bit, prefetchable) [size=256M]
        Capabilities: [bb0 v1] Physical Resizable BAR

sudo lspci -vv -s 03:00.0 | grep -E 'Region 1|Resizable BAR'

        Region 1: Memory at 383fc0000000 (64-bit, prefetchable) [size=256M]
        Capabilities: [bb0 v1] Physical Resizable BAR
```





# ================= T2 (DISABLE USB C)

GUIDE : https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus/blob/main/docs/procedure.md#t2-add-the-usb-c-pre-step


INSTALL_NVIDIA_TOOLKIT_DEBIAN.md (toolkit 13.5)

cd /home/ubuntu/SSD1/DL/how-to-enable-p2p-on-nvidia-gpus/tools/turing


```sh
cd /home/ubuntu/SSD1/DL/how-to-enable-p2p-on-nvidia-gpus
sudo install -m 0755 tools/turing/gpu-usbc-off /usr/local/sbin/gpu-usbc-off
sudo mkdir -p /etc/systemd/system/geforce-bar1-resize.service.d
printf '[Service]\nExecStartPre=/usr/local/sbin/gpu-usbc-off\n' | sudo tee /etc/systemd/system/geforce-bar1-resize.service.d/10-gpu-usbc-off.conf
sudo systemctl daemon-reload
```

ls -l /usr/local/sbin/gpu-usbc-off
-rwxr-xr-x 1 root root 1526 Dec 31 22:33 /usr/local/sbin/gpu-usbc-off


# TRIGGER DLU BIAR AMAN
sudo /usr/local/sbin/gpu-usbc-off
echo "Exit code: $?"


GUIDE 5-END
https://github.com/Cinderella-Man/how-to-enable-resizable-bar-on-rtx-20-and-gtx-16-gpus

# NEXT KE 5. Install the tool (DRY RUN)
https://github.com/Cinderella-Man/how-to-enable-resizable-bar-on-rtx-20-and-gtx-16-gpus 

cd /home/ubuntu/SSD1/DL/geforce-bar1-resize

git rev-parse HEAD

harus 
0fe3e4b2a62fde1dcf1e0c32ebdead6db1d43737

Perintah ini hanya memeriksa rencana instalasi, belum mengubah sistem.
```sh
sudo systemctl stop lightdm
sudo ./install.sh --dry-run --layout off --enable
```


```sh
DISCLAIMER: use at your own risk; provided as is, without warranty (MIT).
Writing GPU PCI config registers can hang a GPU or the host. No firmware is flashed and the change is volatile,
but the risk is not zero. Read the scripts first. Not affiliated with NVIDIA.

Config to write (/etc/geforce-bar1-resize.conf):
  # SPDX-License-Identifier: MIT
  # /etc/geforce-bar1-resize.conf, written by install.sh. Sourced by geforce-bar1-resize (bash syntax).
  # Every key and the per-card CARD[] entries: config/geforce-bar1-resize.conf.example, docs/configuration.md.
  CARDS=auto
  EXCLUDE=""
  SIZE=auto
  ROUTE=auto
  LAYOUT=off
  DRIVER_OPTION=auto
  CONSOLE=include
  LOG=/var/log/geforce-bar1-resize.log
  RECORD_DELAY=60
  declare -A CARD=(
  )
  record: 0000:02:00.0 10de:1e07/10de:12fa VRAM 22528 MiB, driver 615.71.09
  record: 0000:03:00.0 10de:1e07/10de:12fa VRAM 22528 MiB, driver 615.71.09

Plan (geforce-bar1-resize plan; nothing is written to any GPU now):
  geforce-bar1-resize 0.2 sha256 39b0ddae50c2 config /tmp/tmp.IKUtxtT45i/conf
  0000:02:00.0 bound to nvidia now; planned as the next boot, before the driver binds
  0000:03:00.0 bound to nvidia now; planned as the next boot, before the driver binds
  0000:02:00.0 10de:1e07/10de:12fa (untested) VRAM 22528 MiB (record), target 32768 MiB, BAR1 256 MiB
  0000:02:00.0 would arm 0x610 VAL=9 and resize BAR1 to 32768 MiB
  0000:03:00.0 10de:1e07/10de:12fa (untested) VRAM 22528 MiB (record), target 32768 MiB, BAR1 256 MiB
  0000:03:00.0 console card: the kernel would remove the firmware framebuffer (none found in its BARs) before the resize
  0000:03:00.0 the console returns when nvidia-drm (fbdev=1) or a display server takes over
  0000:03:00.0 note: on this family, with the firmware framebuffer gone and nvidia-drm modeset/fbdev not configured,
  0000:03:00.0 note: the driver may make VBE int10h calls on unload (a 2-4 min hang reported on Blackwell with CSM)
  0000:03:00.0 note: console=skip leaves this card stock
  0000:03:00.0 would arm 0x610 VAL=9 and resize BAR1 to 32768 MiB
  dry run: nothing was written

  driver option: options nvidia NVreg_RegistryDwordsPerDevice="pci=0000:02:00.0;RMForceStaticBar1=0;pci=0000:03:00.0;RMForceStaticBar1=0;"

  [dry-run] install -D -m 0755 /home/ubuntu/SSD1/DL/geforce-bar1-resize/scripts/geforce-bar1-resize /usr/local/sbin/geforce-bar1-resize
would be installed /usr/local/sbin/geforce-bar1-resize
  [dry-run] install -D -m 0644 /tmp/tmp.IKUtxtT45i/unit /etc/systemd/system/geforce-bar1-resize.service
would be installed /etc/systemd/system/geforce-bar1-resize.service
  [dry-run] install -D -m 0644 /home/ubuntu/SSD1/DL/geforce-bar1-resize/systemd/geforce-bar1-resize-record@.service /etc/systemd/system/geforce-bar1-resize-record@.service
would be installed /etc/systemd/system/geforce-bar1-resize-record@.service
  [dry-run] install -D -m 0644 /home/ubuntu/SSD1/DL/geforce-bar1-resize/udev/90-geforce-bar1-resize.rules /etc/udev/rules.d/90-geforce-bar1-resize.rules
would be installed /etc/udev/rules.d/90-geforce-bar1-resize.rules
  [dry-run] install -D -m 0644 /tmp/tmp.IKUtxtT45i/conf /etc/geforce-bar1-resize.conf
would be installed /etc/geforce-bar1-resize.conf
  [dry-run] install -D -m 0644 /tmp/tmp.IKUtxtT45i/state/vram /etc/geforce-bar1-resize/vram
would be installed /etc/geforce-bar1-resize/vram

Driver option file that would be written:
  # Written by geforce-bar1-resize driver-option. One NVreg_RegistryDwordsPerDevice line for every card: a second
  # line anywhere in modprobe.d would replace this one. RMForceStaticBar1=0 turns off the NVIDIA driver's static BAR1
  # mapping, so host-visible allocations can reach almost all of VRAM (verified on drivers 615.71.09 and 620.73.04). By default
  # (DRIVER_OPTION=auto) only cards enlarged through 0x610 get it; resize-only cards keep static BAR1, which some P2P
  # setups need. Keys you add to a pci= group (e.g. RMDynBar1P2PEnable=0) are kept when the file is rewritten;
  # per-card keys= in /etc/geforce-bar1-resize.conf are added, and removed again when removed there (the line below
  # records them). Read at the next load of the nvidia module.
  options nvidia NVreg_RegistryDwordsPerDevice="pci=0000:02:00.0;RMForceStaticBar1=0;pci=0000:03:00.0;RMForceStaticBar1=0;"

  [dry-run] systemctl daemon-reload
  [dry-run] udevadm control --reload
  [dry-run] systemctl enable geforce-bar1-resize.service
Unit state now: not-found (dry-run: nothing was changed)
To enlarge at every boot: sudo systemctl enable geforce-bar1-resize.service
note: drop-in directory /etc/systemd/system/geforce-bar1-resize.service.d exists and overrides parts of the unit

Nothing was written to any GPU. The service acts at the next boot (if enabled), before the driver binds.
After reboot check: journalctl -b -u geforce-bar1-resize.service; lspci -vv -s <BDF> | grep 'Region 1'
```


## INFO

Karena pada perintah sebelumnya kamu menggunakan:

```bash
sudo scripts/geforce-bar1-resize check --vram 22G 0000:02:00.0
```

dan:

```bash
sudo scripts/geforce-bar1-resize check --vram 22G 0000:03:00.0
```

Tool menghitung target BAR1 berdasarkan VRAM yang kamu berikan.

- VRAM terdeteksi: **22.528 MiB (22 GiB)**
- Target BAR1: **32.768 MiB (32 GiB)**

Jadi target 32 GiB bukan berarti GPU memiliki VRAM 32 GB.

**Mengapa dibuat 32 GiB?**

BAR1 adalah aperture PCIe untuk pemetaan akses memori GPU melalui host. Ukurannya dapat diperbesar agar host dapat memetakan sebagian besar VRAM GPU.

Untuk RTX 2080 Ti modifikasi 22 GB, target 32 GiB merupakan ukuran yang dipilih tool.

Kondisi sekarang:

| Parameter     | Ukuran  |
| ------------- | ------- |
| VRAM fisik    | 22 GiB  |
| BAR1 sekarang | 256 MiB |
| Target BAR1   | 32 GiB  |

**Catatan:** Target 32 GiB masih berupa rencana, belum diterapkan. Ukuran tersebut juga membutuhkan alokasi PCIe 64-bit MMIO yang cukup.






# NEXT KE 5. Install the tool (EXEC)


sudo ./install.sh --layout off --enable --yes

```sh
sudo ./install.sh --layout off --enable --yes
(base) ubuntu@srv-ai-rnd7:~/SSD1/DL/geforce-bar1-resize$ sudo ./install.sh --layout off --enable
DISCLAIMER: use at your own risk; provided as is, without warranty (MIT).
Writing GPU PCI config registers can hang a GPU or the host. No firmware is flashed and the change is volatile,
but the risk is not zero. Read the scripts first. Not affiliated with NVIDIA.

Config to write (/etc/geforce-bar1-resize.conf):
  # SPDX-License-Identifier: MIT
  # /etc/geforce-bar1-resize.conf, written by install.sh. Sourced by geforce-bar1-resize (bash syntax).
  # Every key and the per-card CARD[] entries: config/geforce-bar1-resize.conf.example, docs/configuration.md.
  CARDS=auto
  EXCLUDE=""
  SIZE=auto
  ROUTE=auto
  LAYOUT=off
  DRIVER_OPTION=auto
  CONSOLE=include
  LOG=/var/log/geforce-bar1-resize.log
  RECORD_DELAY=60
  declare -A CARD=(
  )
  record: 0000:02:00.0 10de:1e07/10de:12fa VRAM 22528 MiB, driver 615.71.09
  record: 0000:03:00.0 10de:1e07/10de:12fa VRAM 22528 MiB, driver 615.71.09

Plan (geforce-bar1-resize plan; nothing is written to any GPU now):
  geforce-bar1-resize 0.2 sha256 39b0ddae50c2 config /tmp/tmp.OlBOwbdgit/conf
  0000:02:00.0 bound to nvidia now; planned as the next boot, before the driver binds
  0000:03:00.0 bound to nvidia now; planned as the next boot, before the driver binds
  0000:02:00.0 10de:1e07/10de:12fa (untested) VRAM 22528 MiB (record), target 32768 MiB, BAR1 256 MiB
  0000:02:00.0 would arm 0x610 VAL=9 and resize BAR1 to 32768 MiB
  0000:03:00.0 10de:1e07/10de:12fa (untested) VRAM 22528 MiB (record), target 32768 MiB, BAR1 256 MiB
  0000:03:00.0 console card: the kernel would remove the firmware framebuffer (none found in its BARs) before the resize
  0000:03:00.0 the console returns when nvidia-drm (fbdev=1) or a display server takes over
  0000:03:00.0 note: on this family, with the firmware framebuffer gone and nvidia-drm modeset/fbdev not configured,
  0000:03:00.0 note: the driver may make VBE int10h calls on unload (a 2-4 min hang reported on Blackwell with CSM)
  0000:03:00.0 note: console=skip leaves this card stock
  0000:03:00.0 would arm 0x610 VAL=9 and resize BAR1 to 32768 MiB
  dry run: nothing was written

  driver option: options nvidia NVreg_RegistryDwordsPerDevice="pci=0000:02:00.0;RMForceStaticBar1=0;pci=0000:03:00.0;RMForceStaticBar1=0;"
Install? [y/N] y

installed /usr/local/sbin/geforce-bar1-resize
installed /etc/systemd/system/geforce-bar1-resize.service
installed /etc/systemd/system/geforce-bar1-resize-record@.service
installed /etc/udev/rules.d/90-geforce-bar1-resize.rules
installed /etc/geforce-bar1-resize.conf
installed /etc/geforce-bar1-resize/vram

wrote /etc/modprobe.d/zz-geforce-bar1-resize.conf: pci=0000:02:00.0;RMForceStaticBar1=0;pci=0000:03:00.0;RMForceStaticBar1=0;
the option applies at the next load of the nvidia module (reboot)

Created symlink '/etc/systemd/system/sysinit.target.wants/geforce-bar1-resize.service' → '/etc/systemd/system/geforce-bar1-resize.service'.
Unit state now: enabled
note: drop-in directory /etc/systemd/system/geforce-bar1-resize.service.d exists and overrides parts of the unit

Nothing was written to any GPU. The service acts at the next boot (if enabled), before the driver binds.
After reboot check: journalctl -b -u geforce-bar1-resize.service; lspci -vv -s <BDF> | grep 'Region 1'
```
sudo systemctl status geforce-bar1-resize.service

```sh
sudo systemctl status geforce-bar1-resize.service
○ geforce-bar1-resize.service - Enlarge GeForce BAR1 to at least VRAM before the GPU driver binds
     Loaded: loaded (/etc/systemd/system/geforce-bar1-resize.service; enabled; preset: enabled)
    Drop-In: /etc/systemd/system/geforce-bar1-resize.service.d
             └─10-gpu-usbc-off.conf
     Active: inactive (dead)
```

sudo systemctl cat geforce-bar1-resize.service


```sh

sudo systemctl cat geforce-bar1-resize.service
# /etc/systemd/system/geforce-bar1-resize.service
# SPDX-License-Identifier: MIT
[Unit]
Description=Enlarge GeForce BAR1 to at least VRAM before the GPU driver binds
DefaultDependencies=no
After=systemd-journald.socket
# geforce-sriov removes and rescans its cards before NVIDIA binds them: resize after it, so this run sees (and
# checks) the card's final layout. No effect where geforce-sriov is not installed.
After=geforce-sriov-prepare.service
# before udev coldplug, which autoloads and binds drivers (nvidia, snd_hda_intel) to the cards
Before=systemd-modules-load.service systemd-udev-trigger.service
ConditionPathExists=/etc/geforce-bar1-resize.conf

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/geforce-bar1-resize boot
RemainAfterExit=yes
TimeoutStartSec=60
# SIGTERM (stop, start timeout) to the script only: it lets its setpci/sed helpers finish, then resolves every card
# and the driver hold before it exits; the final SIGKILL still reaches every process.
KillMode=mixed
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=sysinit.target

# /etc/systemd/system/geforce-bar1-resize.service.d/10-gpu-usbc-off.conf
[Service]
ExecStartPre=/usr/local/sbin/gpu-usbc-off
```



# --- NEXT 5. Install the tool DRIVER_OPTION=on
sudo nano /etc/geforce-bar1-resize.conf

# DRIVER_OPTION=auto 
# rubah ke 
DRIVER_OPTION=on

sudo geforce-bar1-resize driver-option --write
```sh
(base) ubuntu@srv-ai-rnd7:~/SSD1/DL/geforce-bar1-resize$ sudo geforce-bar1-resize driver-option --write
unchanged /etc/modprobe.d/zz-geforce-bar1-resize.conf
```

cat /etc/modprobe.d/zz-geforce-bar1-resize.conf

cat /etc/geforce-bar1-resize.conf

grep -R "RMForceStaticBar1" /etc/modprobe.d/

# 6. Keep NVIDIA's driver out of the boot image

```sh

lsinitramfs /boot/initrd.img-$(uname -r) | grep -E '(^|/)nvidia(-drm|-modeset|-uvm|-peermem)?\.ko' || echo none

```

result (LULUS)
```sh
none
```

# Yang diharapkan: none. Jika yang tercantum adalah modul NVIDIA, abaikan saja dan buat ulang image-nya:
```sh
# echo 'omit_drivers+=" nvidia nvidia-drm nvidia-modeset nvidia-uvm nvidia-peermem "' | sudo tee /etc/dracut.conf.d/90-omit-nvidia.conf
# sudo update-initramfs -u -k "$(uname -r)"
```
# Kemudian jalankan pengecekan lagi: hasilnya harus mencetak none.


# 7. Tambahkan langkah USB-C (triknya) - SUDAH DI LAKUKAN SEBELUMNYA (HANYA CEKING)
```sh
ls -l /usr/local/sbin/gpu-usbc-off
-rwxr-xr-x 1 root root 1526 Dec 31 22:33 /usr/local/sbin/gpu-usbc-off
```

```sh
sudo cat /etc/systemd/system/geforce-bar1-resize.service.d/10-gpu-usbc-off.conf
[Service]
ExecStartPre=/usr/local/sbin/gpu-usbc-off
```


```sh
(base) ubuntu@srv-ai-rnd7:~/SSD1/DL/geforce-bar1-resize$ sudo systemctl daemon-reload
(base) ubuntu@srv-ai-rnd7:~/SSD1/DL/geforce-bar1-resize$ sudo systemctl cat geforce-bar1-resize.service
# /etc/systemd/system/geforce-bar1-resize.service
# SPDX-License-Identifier: MIT
[Unit]
Description=Enlarge GeForce BAR1 to at least VRAM before the GPU driver binds
DefaultDependencies=no
After=systemd-journald.socket
# geforce-sriov removes and rescans its cards before NVIDIA binds them: resize after it, so this run sees (and
# checks) the card's final layout. No effect where geforce-sriov is not installed.
After=geforce-sriov-prepare.service
# before udev coldplug, which autoloads and binds drivers (nvidia, snd_hda_intel) to the cards
Before=systemd-modules-load.service systemd-udev-trigger.service
ConditionPathExists=/etc/geforce-bar1-resize.conf

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/geforce-bar1-resize boot
RemainAfterExit=yes
TimeoutStartSec=60
# SIGTERM (stop, start timeout) to the script only: it lets its setpci/sed helpers finish, then resolves every card
# and the driver hold before it exits; the final SIGKILL still reaches every process.
KillMode=mixed
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=sysinit.target
```


```sh
(base) ubuntu@srv-ai-rnd7:~/SSD1/DL/geforce-bar1-resize$ sudo systemctl daemon-reload
(base) ubuntu@srv-ai-rnd7:~/SSD1/DL/geforce-bar1-resize$ sudo systemctl cat geforce-bar1-resize.service
# /etc/systemd/system/geforce-bar1-resize.service
# SPDX-License-Identifier: MIT
[Unit]
Description=Enlarge GeForce BAR1 to at least VRAM before the GPU driver binds
DefaultDependencies=no
After=systemd-journald.socket
# geforce-sriov removes and rescans its cards before NVIDIA binds them: resize after it, so this run sees (and
# checks) the card's final layout. No effect where geforce-sriov is not installed.
After=geforce-sriov-prepare.service
# before udev coldplug, which autoloads and binds drivers (nvidia, snd_hda_intel) to the cards
Before=systemd-modules-load.service systemd-udev-trigger.service
ConditionPathExists=/etc/geforce-bar1-resize.conf

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/geforce-bar1-resize boot
RemainAfterExit=yes
TimeoutStartSec=60
# SIGTERM (stop, start timeout) to the script only: it lets its setpci/sed helpers finish, then resolves every card
# and the driver hold before it exits; the final SIGKILL still reaches every process.
KillMode=mixed
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=sysinit.target

# /etc/systemd/system/geforce-bar1-resize.service.d/10-gpu-usbc-off.conf
[Service]
ExecStartPre=/usr/local/sbin/gpu-usbc-off
(base) ubuntu@srv-ai-rnd7:~/SSD1/DL/geforce-bar1-resize$ lspci -Dnn | grep -E '10de:|USB controller|USB'
0000:00:14.0 USB controller [0c03]: Intel Corporation C610/X99 series chipset USB xHCI Host Controller [8086:8d31] (rev 05)
0000:00:1a.0 USB controller [0c03]: Intel Corporation C610/X99 series chipset USB Enhanced Host Controller #2 [8086:8d2d] (rev 05)
0000:00:1d.0 USB controller [0c03]: Intel Corporation C610/X99 series chipset USB Enhanced Host Controller #1 [8086:8d26] (rev 05)
0000:02:00.0 VGA compatible controller [0300]: NVIDIA Corporation TU102 [GeForce RTX 2080 Ti Rev. A] [10de:1e07] (rev a1)
0000:02:00.1 Audio device [0403]: NVIDIA Corporation TU102 High Definition Audio Controller [10de:10f7] (rev a1)
0000:03:00.0 VGA compatible controller [0300]: NVIDIA Corporation TU102 [GeForce RTX 2080 Ti Rev. A] [10de:1e07] (rev a1)
0000:03:00.1 Audio device [0403]: NVIDIA Corporation TU102 High Definition Audio Controller [10de:10f7] (rev a1)
```

```sh
(base) ubuntu@srv-ai-rnd7:~/SSD1/DL/geforce-bar1-resize$ sudo systemctl is-enabled geforce-bar1-resize.service
enabled
```


## 8. Reboot and check


sudo reboot


sudo journalctl -b -u geforce-bar1-resize --no-pager -o cat | grep -E 'gpu-usbc-off|resized|skip|failed'
```sh
gpu-usbc-off: removing 0000:02:00.2 (class 0x0c0330) next to GPU 0000:02:00.0
gpu-usbc-off: removing 0000:02:00.3 (class 0x0c8000) next to GPU 0000:02:00.0
gpu-usbc-off: removing 0000:03:00.2 (class 0x0c0330) next to GPU 0000:03:00.0
gpu-usbc-off: removing 0000:03:00.3 (class 0x0c8000) next to GPU 0000:03:00.0
2026-12-31T23:39:25+07:00 0000:02:00.0 armed and resized to 32768 MiB
2026-12-31T23:39:25+07:00 0000:03:00.0 note: console=skip leaves this card stock
2026-12-31T23:39:25+07:00 0000:03:00.0 armed and resized to 32768 MiB
```



## FINISH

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

sudo dmesg | grep -E 'RmInitAdapter failed|kbusVerifyBar2' || echo clean






# FINISH













#  UNTUK UNDO

sudo rm -r /etc/systemd/system/geforce-bar1-resize.service.d /usr/local/sbin/gpu-usbc-off
cd ~/geforce-bar1-resize && sudo ./uninstall.sh
sudo rm -f /etc/dracut.conf.d/90-omit-nvidia.conf
sudo update-initramfs -u -k "$(uname -r)"
sudo reboot

# -----------------------------






















Tidak perlu membuat gpu-usbc-off.service terpisah.
# ------------- JALANKAN DISABLE USBC (KARENA DEBIAN TIDAK INSTALL SERVICE SETELAH REBOOT) ------- DONT USE 

<!-- sudo systemctl disable --now gpu-usbc-off.service 2>/dev/null || true
sudo rm -f /etc/systemd/system/gpu-usbc-off.service
sudo rm -f /etc/systemd/system/multi-user.target.wants/gpu-usbc-off.service
sudo systemctl daemon-reload


sudo /usr/local/sbin/gpu-usbc-off
echo "Exit code: $?"

BIAR OTOMATIS
```sh
sudo nano /etc/systemd/system/gpu-usbc-off.service

[Unit]
Description=Disable NVIDIA GPU USB-C Controllers
Documentation=https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus
Wants=systemd-udev-settle.service
After=systemd-udev-settle.service
Before=display-manager.service

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/gpu-usbc-off
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```
Aktifkan service
```sh
sudo systemctl daemon-reload
sudo systemctl enable gpu-usbc-off.service -->
```
# ---------------------------- / DONT USE 

# ------------- PASTIKAN USBC DISABLE 

JIKA TIDAK ADA USBC  ARTINYA BERHASIL DI HAPUS
```sh
lspci -nn -s 02:00

02:00.0 VGA compatible controller [0300]: NVIDIA Corporation TU102 [GeForce RTX 2080 Ti Rev. A] [10de:1e07] (rev a1)
02:00.1 Audio device [0403]: NVIDIA Corporation TU102 High Definition Audio Controller [10de:10f7] (rev a1)

lspci -nn -s 03:00

03:00.0 VGA compatible controller [0300]: NVIDIA Corporation TU102 [GeForce RTX 2080 Ti Rev. A] [10de:1e07] (rev a1)
03:00.1 Audio device [0403]: NVIDIA Corporation TU102 High Definition Audio Controller [10de:10f7] (rev a1)

# ARTINYA BERHASIL DI HAPUS
```


SERVICE BELUM TERINSTALL
sudo reboot

CEK USBC
journalctl -b -u gpu-usbc-off --no-pager -o cat | grep -E 'armed and resized|resized to|skip|failed'
journalctl -b -u geforce-bar1-resize --no-pager -o cat | grep -E 'armed and resized|resized to|skip|failed'



# =============





https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus

https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus/blob/main/docs/procedure.md

https://github.com/aikitoria/open-gpu-kernel-modules (NOT SUPPORT TURRING)


sudo lspci -vv -s 02:00.0 | grep -E 'Region 1|BAR 1'




Bisa. Resizable BAR (ReBAR) pada GPU NVIDIA Turing (RTX 20 Series) seperti RTX 2080 Ti dapat diaktifkan, tetapi ada perbedaan antara dukungan hardware, BIOS, VBIOS, dan driver.

Untuk konfigurasi RTX 2080 Ti di motherboard X99, kita perlu memastikan dukungan ReBAR benar-benar aktif, bukan sekadar mengubah ukuran BAR di PCIe.

### Hal penting dari dokumentasi Turing

Saya sudah membaca [turing.md](https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus/blob/main/docs/turing.md?utm_source=chatgpt.com).

Dokumentasi tersebut menjelaskan bahwa:

* RTX 2080 Ti (TU102) tidak mendapatkan dukungan NVIDIA Resizable BAR resmi seperti RTX 30 tertentu.

* BAR1 bawaan Turing umumnya hanya 256 MB.

* Repository menggunakan geforce-bar1-resize untuk memperbesar BAR1 secara software saat boot.

* Setelah BAR1 diperbesar, driver NVIDIA yang telah dipatch mengaktifkan P2P secara per GPU.

Jadi, ini bukan mengaktifkan ReBAR native di BIOS. Ini adalah mekanisme Dynamic BAR1 Resize untuk memungkinkan GPU Turing melakukan P2P. GitHub

### Pengaturan BIOS X99

Untuk RTX 2080 Ti, periksa pengaturan berikut:

| BIOS              | Pengaturan                                         |
| ----------------- | -------------------------------------------------- |
| Above 4G Decoding | Enabled                                            |
| Intel VT-d        | Enabled                                            |
| PCIe              | Gen3                                               |
| CSM               | Tidak wajib dimatikan untuk metode software resize |
| Re-Size BAR       | Jika tersedia, Enabled                             |
| Secure Boot       | Disabled                                           |

Khusus X99, Above 4G Decoding wajib aktif. VT-d juga harus aktif, kemudian Linux menggunakan intel_iommu=on iommu=pt. GitHub

### Tahapan metode Turing

* Pastikan BAR1 awal terdeteksi 256 MB.

* Install geforce-bar1-resize dan konfigurasi USB-C pre-step.

* Resize BAR1 menjadi 24 GB untuk RTX 2080 Ti.

* Gunakan patched NVIDIA open kernel driver.

* Aktifkan P2P per GPU dan jalankan integrity test.

* Jika lolos, pasang konfigurasi P2P permanen saat boot.

Perlu diperhatikan: panduan terbaru menggunakan driver 620.73.04 dan Ubuntu 26.04. Jangan langsung menerapkan seluruh perintahnya pada instalasi yang berbeda. GitHub +1

### Saya ingin cek kondisi srv-ai-rnd7 dahulu

Jalankan ini dan kirim hasilnya:

bash
echo "=== OS ==="
cat /etc/os-release | grep -E 'PRETTY_NAME|VERSION_ID'

echo "=== KERNEL ==="
uname -r

echo "=== NVIDIA DRIVER ==="
nvidia-smi

echo "=== GPU BAR1 ==="
for d in $(lspci -D -d 10de::0300 | awk '{print $1}'); do
    echo "=== $d ==="
    sudo lspci -vv -s "$d" | grep -E 'Region 1:|BAR 1:'
done

echo "=== PCIe TOPOLOGY ==="
sudo lspci -tv

echo "=== IOMMU ==="
cat /proc/cmdline


Saya ingin menerapkan metode ini pada RTX 2080 Ti TU102 di X99 milikmu dengan urutan yang benar, tanpa flashing VBIOS.

Targetnya BAR1 24 GB per GPU dan P2P antarkartu benar-benar lolos integrity test, bukan hanya muncul OK pada CUDA.