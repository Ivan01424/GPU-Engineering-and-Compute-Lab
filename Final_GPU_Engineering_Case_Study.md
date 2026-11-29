# Final GPU Engineering Case Study

FINAL ENGINEERING CASE STUDY \| 19 September – 28 November 2026

Phase closeout • 70 elapsed days • Independent research and development

# Executive summary

What began as an investigation into defective graphics cards evolved into a ten-week engineering project spanning board-level repair, hardware recovery, thermal design, Linux infrastructure and heterogeneous computing. A repaired RTX 3070 returned to service in the primary PC. A separate integration exercise combined an RTX 3070 with a Tesla M10 under Ubuntu, with three of five physical processors passing short individual compute tests. The M10 itself remains partially recovered, not fully repaired.

![Project evidence](case-study-assets/media/image18.png)

Figure A1. Final desktop prototype with external Gigabyte GPU and auxiliary power hardware.

Installed GPU memory: 40 GB • Driver-visible: 32 GB • Memory associated with test-passing processors: 24 GB (not a unified pool or full VRAM validation).

# 1. Origins and project chronology

The initial objective was to understand GPU failure mechanisms rather than simply replace faulty boards. Research progressed from equipment selection to electrical measurements, memory diagnostics and practical component recovery. The dated conversation record provides the following milestones; September and October dates are historical summaries rather than independently verified original logs.

- 19 September — Initial equipment and GPU repair research.

- 16 October — Hot-air and flux research; component troubleshooting.

- 24–25 October — Artefacts, no-display faults, RTX 3070 and MATS/MODS test bench.

- 10 November — VRAM resistance investigation and Error 43.

- 13–14 November — Power stages, MOSFETs, capacitors and inductors.

- 16 November — Tesla M10 and Proxmox deployment; efficiency concerns raised.

- 19 November — Successful RTX 3070 testing and structured repair register.

- 22–26 November — Native OS strategy; GTX 970 and Maxwell compatibility investigation.

- 28 November — Ubuntu, custom cooling, mixed architecture and CUDA validation.

# 2. When the test environment became the problem

Unexpected freezes, shutdowns and IRQL_NOT_LESS_OR_EQUAL errors persisted even after removing the dedicated GPU. Memory substitution, motherboard replacement, storage checks and Windows reinstallation complicated the investigation. The user reported losing 16 GB of DDR4 RAM and two HDDs, with an entire weekend consumed by fault finding. The exact failure mechanism of each part was not established. This experience reinforced the need for a reliable diagnostic baseline and independent records for each card.

# 3. Component-level RTX 3070 recovery

A major milestone was the recovery of the RTX 3070 now in the primary PC. Five components were replaced: one power-stage IC, two capacitors and two MOSFETs. The replacement parts were salvaged from a donor board exhibiting graphical artefacts. The user reported using a blowtorch, heat gun and soldering iron to overcome the difficulty of component removal on a thermally massive PCB. This was an experimental method, not a recommended repair procedure: open flame can cause fire, fumes, delamination and latent damage. The repaired card returned to service; the record does not establish that it is the same physical RTX 3070 used in the later Ubuntu benchmark.

No component-level repair was performed on the Tesla M10. The archive does not contain verified close-up photographs of the five replaced components, so none are represented as such.

![Project evidence](case-study-assets/media/image19.png)

Figure A2. Precision tools, mounting hardware and donor cooling assembly.

# 4. From repair bench to enterprise compute

The Tesla M10 introduced four independent Maxwell processors, each with 8 GB GDDR5, behind an onboard PCIe switch. Proxmox was explored for virtualisation and passthrough, but boot and login difficulties prevented a reliable deployment. Windows served as an interim environment. Native Ubuntu ultimately provided direct access to the hardware, avoiding the additional virtualisation layer. The original report in Part II records the exact observed driver and PCIe recovery evidence.

![Project evidence](case-study-assets/media/image20.png)

Figure A3. Internal workstation, liquid CPU cooling, accelerator and chassis ventilation.

# 5. Custom cooling and physical integration

The passively cooled M10 was designed for directed server airflow. Two salvaged Gigabyte GPU fans were mounted on its heatsink, supplemented by chassis ventilation. A powered PCIe riser allowed the RTX 3070 to sit outside the chassis. This arrangement overcame physical space limitations while retaining the RTX factory cooler. Individual M10 tests recorded peak temperatures of 46–49°C; these are encouraging but do not establish full-board thermal safety under concurrent load.

![Project evidence](case-study-assets/media/image21.png)

Figure A4. Repurposed dual-fan assembly on the Tesla M10 heatsink.

![Project evidence](case-study-assets/media/image22.png)

Figure A5. Powered PCIe riser with SFF-8612 connector.

# 6. Final prototype and validation

![Project evidence](case-study-assets/media/image23.png)

Figure A6. External RTX installation and auxiliary power connections.

The final native Ubuntu configuration used NVIDIA 580.178.04 and CUDA compiler 12.0.140. Three M10 endpoints initialised, while the fourth remained unavailable. The RTX and two M10 devices passed short independent GPU Burn tests; another M10 returned calculation errors. Part II preserves the original screenshots, benchmark tables and graphs. These are preliminary individual tests, not simultaneous or production qualification.

# 7. AI-assisted engineering and project closeout

ChatGPT supported component identification, interpretation of measurements, command selection and Linux deployment. On 16 November the user explicitly prioritised efficiency after lengthy repair and virtualisation investigations: one or two actionable steps at a time, no repeated completed tests, clear identification of dead ends and individual GPU tracking. The repair register was formalised on 19 November. Exact prompt counts, token usage and engineering hours are unavailable; no numerical estimates are invented.

The phase closes with a functional heterogeneous compute prototype and a recovered consumer graphics card. Future applications include authorised cybersecurity research, local AI inference subject to software support, CUDA experimentation and parallel workloads. Before unattended use, secure the external card and PSU, verify power cabling and airflow, and perform longer individual and controlled simultaneous validation. Exclude both unvalidated M10 processors from reliable workloads. The fourth processor and the calculation fault remain open for a future phase.

# 8. Evidence and scope

Part II reproduces the supplied 14-page Tesla M10 engineering report, including original diagnostic screenshots and benchmark graphs. Its statement that no component-level repair was performed refers to the M10, not the repaired RTX 3070. The companion image archive contains 32 originals. Early repair history is based on the user’s account and dated conversation milestones. The separate deployment runbook reconstructs the successful baseline and labels installation commands that were not captured verbatim.

Part II \| Original technical evidence

Retained engineering record: Tesla M10 accelerator recovery, 16–28 November 2026. Original figures and technical findings follow.

Tesla M10 accelerator recovery

Technical engineering report • 16–28 November 2026

Final platform: Ubuntu Linux \| Mixed Maxwell / Ampere deployment

# Executive summary

A 32 GB Tesla M10 was integrated into a consumer desktop alongside an 8 GB RTX 3070. After unsuccessful virtualisation and driver initialisation attempts, BIOS resource allocation changes and relocation to the primary PCIe slot enabled three of four M10 processors to initialise. The RTX 3070 and two M10 processors passed individual short CUDA stress tests. One M10 processor produced calculation errors; another remained unavailable. No component-level repair was performed. The result is a partially validated mixed-architecture compute workstation, not a fully repaired M10.

Installed VRAM: 40 GB. Driver-visible VRAM: 32 GB. Initially validated VRAM: 24 GB across three separate processors; memory is not a single shared pool.

![Project evidence](case-study-assets/media/image1.png)

Figure 1. User-supplied photograph of the physical test rig.

# 1. Platform and operating system history

The initial Proxmox deployment used an Intel Core i7 ninth-generation host with 16 GB DDR4. VT-x, VT-d and Above 4G Decoding were explored during virtualisation setup. Boot/network and login difficulties prevented a reliable GPU-backed VM workflow. GPU passthrough and vgpu_unlock-rs were considered but no successful implementation was established. Proxmox was removed in favour of a simpler bare-metal workflow.

Windows 11 was used as an interim environment while preparing storage for Ubuntu. Earlier GPU coexistence and driver installation problems were reported, including reboot/freezing behaviour. The available record does not establish a specific Windows driver root cause or prove that Windows cannot support the M10. Windows Boot Manager remained visible during the later Ubuntu GRUB update.

Ubuntu 24.04.3 LTS installation media is evidenced by the supplied screenshot. Native Linux ultimately provided the successful configuration. NVIDIA proprietary driver 580.178.04 was loaded; nvidia-smi advertised CUDA 13.0 compatibility while the installed compiler was CUDA 12.0 (12.0.140). These are different version indicators. CUDA 12 was used to compile gpu-burn for compute capability 5.0, supporting the Maxwell test path.

![Project evidence](case-study-assets/media/image2.png)

Figure 2. Ubuntu installation media.

# Hardware architecture

Tesla M10: four GM107GL Maxwell GPUs, 8 GB each, 32 GB total, passive cooling requiring directed airflow. RTX 3070: Ampere architecture, 8 GB GDDR6, active cooling and desktop display duties. The M10 uses separate GPU devices behind an onboard PCIe switch. The final host used the primary slot for the M10 and a separate connection for the RTX 3070; exact RTX slot/riser topology is not established by the supplied logs.

# 2. Initial failure and diagnostic approach

All four M10 PCIe endpoints were initially enumerated at 04:00.0 through 07:00.0. The driver loaded but Xid 79 (“GPU has fallen off the bus”) affected all four. Xid 154 requested recovery resets for three, while the fourth repeatedly failed RmInitAdapter with 0x23:0xf:1587 and later 0x24:0x40:1603. nvidia-smi returned unknown device handles and no devices found. PCI enumeration alone therefore did not establish functional compute capability.

![Project evidence](case-study-assets/media/image3.png)

Figure 3. Original Linux failure evidence.

# 3. BIOS and physical configuration

Above 4G Decoding was enabled. The PCIEX16_2 / PCIEX1_1 / PCIEX1_2 switch and M.2_1 / PCIEX1_4 switch were shown in Auto mode; M.2 configuration was Auto. Primary PCIEX16_1 link speed was set to Gen2. After continued power cycling, the M10 was moved to the primary slot. The riser was disconnected during the earlier direct-install diagnostic stage. Because multiple changes preceded recovery, the individual causal contribution of each cannot be isolated.

![Project evidence](case-study-assets/media/image4.png)

Figure 4. BIOS lane-sharing settings.

![Project evidence](case-study-assets/media/image5.png)

Figure 5. Primary PCIe link speed set to Gen2.

# 4. Partial recovery and persistent fourth GPU fault

Following relocation, three M10 processors appeared in nvidia-smi at 03:00.0, 04:00.0 and 05:00.0. All four remained visible in lspci. The fourth at 06:00.0 repeatedly failed RmInitAdapter (0x24:0x40:1603), including after an update and reboot without additional BIOS changes.

Comparison of 05:00.0 and 06:00.0 showed assigned BAR regions, D0 power state, NVIDIA driver binding, identical negotiated endpoint links (2.5 GT/s x8) and no asserted endpoint AER errors in the captured output. The failed endpoint had MSI disabled while the working endpoint had MSI enabled; this may be a consequence rather than a cause of failed initialisation. Its model, UUID and VBIOS were unknown in /proc/driver/nvidia/gpus. No definitive hardware diagnosis follows from these observations.

![Project evidence](case-study-assets/media/image6.png)

Figure 6. Four PCIe devices enumerated; fourth fails driver initialisation.

# 5. Mixed-architecture deployment

The RTX 3070 was added and successfully recognised by the same 580.178.04 driver. nvidia-smi showed three M10 processors and the RTX 3070 at 0A:00.0. The RTX handled the active display and GNOME desktop; M10 devices remained available for compute. NVIDIA Settings enumerated the RTX as GPU 0, unlike nvidia-smi where it was GPU 3. UUID selection was therefore used for isolated CUDA tests.

![Project evidence](case-study-assets/media/image7.png)

Figure 7. Original evidence of concurrent Maxwell and Ampere operation.

# 6. Test tooling and cooling

The CUDA toolkit installation initially encountered an interrupted dpkg transaction and a misspelled build-essential package name. dpkg --configure -a completed the pending kernel and GRUB work. CUDA 12.0 was subsequently installed and gpu-burn compiled using make COMPUTE=50. Manual fan control via NVIDIA Settings and command-line assignments failed even with elevated privileges; automatic control was restored. During the RTX load test the fans started and temperature stabilised at 66°C.

![Project evidence](case-study-assets/media/image8.png)

Figure 8. User-supplied cooling / installed hardware photograph.

![Project evidence](case-study-assets/media/image9.png)

Figure 9. Successful gpu-burn compilation and monitoring.

# 7. Measured benchmark results

Tests were individual FP32 gpu-burn runs, not a simultaneous full-system benchmark. The RTX ran for 30 seconds and each available M10 processor for 60 seconds. Values below are final displayed throughput and maximum observed sample temperature.

| Device / PCIe    | GFLOP/s | Peak °C | Duration | Result          |
|------------------|---------|---------|----------|-----------------|
| RTX 3070 / 0A:00 | 15404   | 66      | 30 s     | OK              |
| M10 / 03:00      | 1131    | 49      | 60 s     | FAULTY          |
| M10 / 04:00      | 1142    | 46      | 60 s     | OK              |
| M10 / 05:00      | 1144    | 46      | 60 s     | OK              |
| M10 / 06:00      | —       | —       | —        | Not initialised |

The first M10 processor reported 2,531 errors at 43.3% and 670 at 93.3%; later zero readings did not negate the failed result. The other two completed with zero reported errors. The RTX also completed with zero errors. Short tests do not establish long-term reliability.

![Project evidence](case-study-assets/media/image10.png)

![Project evidence](case-study-assets/media/image11.png)

\* Failed calculation test. Fourth M10 excluded because no measurement exists. Lower M10 temperatures do not prove superior cooler efficiency: power, architecture and test durations differ.

# 8. Original test evidence

![Project evidence](case-study-assets/media/image12.png)

RTX 3070: 30-second run, zero errors, 66°C plateau.

# 8. Original test evidence

![Project evidence](case-study-assets/media/image13.png)

M10 03:00.0: intermittent calculation errors and FAULTY verdict.

# 8. Original test evidence

![Project evidence](case-study-assets/media/image14.png)

M10 04:00.0: zero errors through 100%.

# 8. Original test evidence

![Project evidence](case-study-assets/media/image15.png)

M10 05:00.0: zero errors; previous device OK verdict also visible.

# 8. Original test evidence

![Project evidence](case-study-assets/media/image16.png)

Final M10 05:00.0 OK verdict and fourth GPU unknown model / UUID / VBIOS.

# 9. Thermal behaviour and remaining work

![Project evidence](case-study-assets/media/image17.png)

Progress is normalised to percentage because durations differ. No unobserved samples were interpolated as measurements.

Next steps: preserve the working BIOS and driver baseline; investigate fourth-device initialisation using software/firmware diagnostics only; retest the error-producing M10 independently; run longer individual tests and then a controlled simultaneous load with directed M10 airflow and power monitoring. Avoid using either unvalidated M10 processor for production workloads. Hardware repair remains a last resort.

# Conclusion

The project demonstrated native Linux GPU integration across Maxwell and Ampere, successful PCIe resource recovery for three M10 endpoints, and validated short compute runs on three processors in total. It provides a foundation for local AI, CUDA experimentation and cyber lab workloads, subject to software compatibility and further stability validation. The fourth M10 remains unresolved.

Evidence basis: supplied screenshots, terminal logs and project history. Earlier Proxmox/Windows stages are historical summaries rather than reproduced original logs; exact failed OS build numbers are not established. No external benchmark figures are used.
