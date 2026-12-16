# Officially-Supported Servers
The following enterprise-grade servers are officially supported by Pextra CloudEnvironment®. These servers are recommended for production environments.

| Server Model | Manufacturer | CPU | Memory | Storage[^1] |
|--------------|--------------|-------------|----------------|----------------|
| UCS C220 M8 | Cisco | Dual Intel Xeon 6 Scalable | Up to 8 TB DDR5-6400 (16 DIMMs/CPU) | 1RU, SFF or EDSFF E3.S configurations |
| UCS C225 M8 | Cisco | Single AMD EPYC (4th/5th Gen) | DDR5 | 1RU high-density, SFF configurations |
| UCS C240 M8 | Cisco | Dual Intel Xeon 6 Scalable | Up to 8 TB DDR5-6400 (16 DIMMs/CPU) | 2RU, up to 28 hot-swap bays (SFF/LFF/EDSFF) |
| UCS C245 M8 | Cisco | Dual AMD EPYC (4th/5th Gen, up to 160c/socket) | 24 DDR5 DIMMs, up to 6000 MT/s | 2RU, up to 28×2.5″ SAS/SATA/NVMe bays |
| UCS C220 M7 | Cisco | Dual Intel Xeon Scalable | DDR4 | 1RU, 2-socket general-purpose |
| UCS C225 M7 | Cisco | Single AMD EPYC | DDR4 | 1RU high-density |
| UCS C240 M7 | Cisco | Dual Intel Xeon Scalable | DDR4 | 2RU, SFF/LFF configurations |
| UCS C245 M7 | Cisco | Dual AMD EPYC | DDR4 | 2RU, SAS/SATA/NVMe bays |
| PowerEdge R770 | Dell EMC | Dual Intel Xeon 6 (up to 144c) | Up to 8 TB DDR5 (32 DIMMs) | Up to 16 EDSFF E3.S NVMe |
| ProLiant DL380 Gen12 | HPE | Dual Intel Xeon 6 (up to 144 E-/86 P-cores) | Up to 8 TB DDR5 | Up to 36 EDSFF E3.S NVMe |
| ThinkSystem SR665 V3 | Lenovo | Dual AMD EPYC 9005 (up to 160c) | TruDDR5, PCIe 5.0 I/O | 2U, flexible drive options |
| PowerEdge R6525 | Dell EMC | Dual AMD EPYC 7003 (up to 64c) | Up to 4 TB DDR4 | Flexible NVMe/SAS options |
| ProLiant DL325 Gen12 | HPE | Single AMD EPYC (5th Gen) | High memory capacity | 1U, scalable storage |
| ThinkSystem SR630 V3 | Lenovo | Dual Intel Xeon Scalable (5th Gen) | DDR5 | 1U, high-density bays |
| PowerEdge R6515 | Dell EMC | Single AMD EPYC (dense node) | 16 DDR4 DIMM slots | NVMe/HDD hybrid options |
| ProLiant DL360 Gen12 | HPE | Dual Intel Xeon 6 (up to 144c) | Up to 8 TB DDR5 | Up to 20 EDSFF E3.S NVMe |
| ThinkSystem SR650 V3 | Lenovo | Dual Intel Xeon Scalable (4th/5th Gen) | DDR5 | 2U, flexible hot-swap storage |
| PowerEdge R750 | Dell EMC | Dual Intel Xeon Scalable Gen3 | Up to 8 TB DDR4 | SFF or LFF configurations |
| ProLiant DL145 Gen11 | HPE | Single AMD EPYC 8004 (up to 64c) | Up to 768 GB DDR5 (6 DIMMs) | 2 SFF or 6 EDSFF E3.S drives |
| ThinkSystem SR860 V3 | Lenovo | Quad-socket Intel Xeon Scalable (4th Gen) | DDR5-4800, PCIe 5.0 | 4U, supports up to 8 GPUs |
| PowerEdge C6525 | Dell EMC | Dual AMD EPYC (2nd/3rd Gen, 2U/4-node) | Up to 16 DIMMs per node | HPC-optimized dense nodes |
| ProLiant ML350 Gen12 | HPE | Dual Intel Xeon 6 P-series (up to 86c) | Up to 8 TB DDR5-6400 | Tower form, rack-convertible |
| PowerEdge R670 | Dell EMC | Dual Intel Xeon 6 (E-core) | Up to 8 TB DDR5-6400 (32 DIMMs) | 1U, up to 20 EDSFF E3.S drives |
| PowerEdge R760 | Dell EMC | Dual Intel Xeon Scalable (4th/5th Gen) | Up to 8 TB DDR5 (32 RDIMMs) | 2U, flexible NVMe/SAS/SATA options |
| ProLiant DL385 Gen11 | HPE | Dual AMD EPYC (4th/5th Gen, up to 160c) | High capacity DDR5, PCIe Gen5 | EDSFF storage options |
| ProLiant DL380a Gen12 | HPE | Dual Intel Xeon 6 | Up to 8 TB DDR5 | 4U, accelerator-optimized, up to 10 double-wide GPUs |
| ThinkSystem SR635 V3 | Lenovo | Single AMD EPYC 9005 (up to 160c) | PCIe Gen5 I/O | 1U form factor |
| ThinkSystem SR675 V3 | Lenovo | AMD EPYC 9004 (4th/5th Gen) | High capacity DDR5 | 3U, GPU-rich, up to 8 double-wide GPUs |

---

Generally, any server that meets the minimum hardware requirements should work with Pextra CloudEnvironment®. However, we recommend using enterprise-grade servers for production environments to ensure optimal performance and reliability.

## Notes

[^1]: Hardware-based RAID cards are **NOT** supported. Please see the [Unsupported Configurations](./unsupported-configurations.md) section for more information. On Cisco UCS servers, use HBA mode or create RAID0 (single-disk) arrays per disk.