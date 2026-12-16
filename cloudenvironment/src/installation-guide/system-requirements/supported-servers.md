# Officially-Supported Servers
The following enterprise-grade servers are officially supported by Pextra CloudEnvironment®. These servers are recommended for production environments.

| Server Model | Manufacturer | CPU | Memory | Storage[^1] |
|---|---|---|---|---|
| UCS C220 M8 | Cisco | Dual Intel Xeon 6 | Up to 4 TB DDR5 | 1U, up to 10 SFF or 16 E3.S |
| UCS C225 M8 | Cisco | Single AMD EPYC 4th/5th Gen | Up to 3 TB DDR5 | 1U, up to 10 SFF |
| UCS C240 M8 | Cisco | Dual Intel Xeon 6 | DDR5, 32 DIMMs | 2U, up to 28 SFF or 36 E3.S |
| UCS C245 M8 | Cisco | Dual AMD EPYC 4th/5th Gen | Up to 24 DDR5 DIMMs | 2U, up to 28 SFF |
| UCS C220 M7 | Cisco | Dual Intel Xeon Scalable 4th/5th Gen | DDR5 | 1U, up to 10 SFF |
| UCS C240 M7 | Cisco | Dual Intel Xeon Scalable 4th/5th Gen | DDR5 | 2U, up to 28 SFF |
| PowerEdge R770 | Dell EMC | Dual Intel Xeon 6, up to 144c | Up to 8 TB DDR5, 32 DIMMs | 2U, up to 16 E3.S NVMe |
| ProLiant DL380 Gen12 | HPE | Dual Intel Xeon 6, up to 144 E-core or 86 P-core per CPU | Up to 8 TB DDR5 | 2U, SFF/LFF/E3.S |
| ThinkSystem SR665 V3 | Lenovo | Dual AMD EPYC 9004/9005, up to 160c per CPU | Up to 6 TB DDR5 | 2U, SAS/SATA/NVMe |
| PowerEdge R6525 | Dell EMC | Dual AMD EPYC 7002/7003, up to 64c per CPU | Up to 4 TB DDR4 | 2U, NVMe/SAS/SATA |
| ProLiant DL325 Gen12 | HPE | Single AMD EPYC 5th Gen, up to 192c | Up to 6 TB DDR5, 24 DIMMs | 1U, SFF/LFF/E3.S |
| ThinkSystem SR630 V3 | Lenovo | Dual Intel Xeon Scalable 4th/5th Gen | Up to 8 TB DDR5 | 1U, SFF/LFF/E1.S |
| PowerEdge R6515 | Dell EMC | Single AMD EPYC 7002/7003 | 16 DDR4 DIMMs | 1U, NVMe/SAS/SATA |
| ProLiant DL360 Gen12 | HPE | Dual Intel Xeon 6, up to 144 E-core or 86 P-core per CPU | Up to 8 TB DDR5 | 1U, up to 20 E3.S |
| ThinkSystem SR650 V3 | Lenovo | Dual Intel Xeon Scalable 4th/5th Gen | Up to 8 TB DDR5, 32 DIMMs | 2U, SFF/LFF/NVMe |
| PowerEdge R750 | Dell EMC | Dual Intel Xeon Scalable 3rd Gen | Up to 8 TB DDR4, 32 DIMMs | 2U, SFF/LFF, SAS/SATA/NVMe |
| ProLiant DL145 Gen11 | HPE | Single AMD EPYC 8004/8005, up to 84c | Up to 768 GB DDR5, 6 DIMMs | 2U, up to 2 SFF or 6 E3.S |
| ThinkSystem SR860 V3 | Lenovo | Quad Intel Xeon Scalable 4th Gen | DDR5, PCIe 5.0 | 4U, up to 8 GPUs |
| PowerEdge C6525 | Dell EMC | Dual AMD EPYC 7002/7003 per node | Up to 16 DIMMs per node | 2U, 4-node HPC |
| ProLiant ML350 Gen12 | HPE | Single/dual Intel Xeon 6500/6700 P-core | Up to 8 TB DDR5, 32 DIMMs | Tower/rack, up to 24 SFF or 12 LFF |
| PowerEdge R670 | Dell EMC | Dual Intel Xeon 6 | DDR5, 32 DIMMs | 1U, up to 8 E3.S NVMe |
| PowerEdge R760 | Dell EMC | Dual Intel Xeon Scalable 4th/5th Gen | Up to 8 TB DDR5, 32 DIMMs | 2U, NVMe/SAS/SATA |
| ProLiant DL385 Gen11 | HPE | Dual AMD EPYC 9004/9005, up to 160c per CPU | Up to 6 TB DDR5 | 2U, EDSFF/other storage |
| ProLiant DL380a Gen12 | HPE | Dual Intel Xeon 6 | Up to 8 TB DDR5 | 4U, up to 10 double-wide GPUs |
| ThinkSystem SR635 V3 | Lenovo | Single AMD EPYC 9005, up to 160c | DDR5, PCIe 5.0 | 1U, up to 12 NVMe |
| ThinkSystem SR675 V3 | Lenovo | Dual AMD EPYC 9004/9005 | Up to 6 TB DDR5 | 3U, up to 8 GPUs |
---

Generally, any server that meets the minimum hardware requirements should work with Pextra CloudEnvironment®. However, we recommend using enterprise-grade servers for production environments to ensure optimal performance and reliability.

## Notes

[^1]: Hardware-based RAID cards are **NOT** supported. Please see the [Unsupported Configurations](./unsupported-configurations.md) section for more information. On Cisco UCS servers, use HBA mode or create RAID0 (single-disk) arrays per disk.