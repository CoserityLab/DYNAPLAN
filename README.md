# DYNAPLAN – Case-study vulnerability inventory

This repository contains the host–CVE mapping of the industrial control network used as case study in:

> S. Perone et al., *A Time-Varying Dynamic Bayesian Attack Graph-based System for Cyber Risk Mitigation Planning* (DYNAPLAN), submitted to the *International Journal of Critical Infrastructure Protection*.

## Contents

| File | Description |
|---|---|
| `data/network_vuln.json` | Vulnerability inventory given as input to DYNAPLAN: for each device, the list of CVEs that affect it. |
| `data/device_cve_pairs.csv` | The same mapping as a table, with one row per device–CVE pair. |
| `data/cve_list.csv` | The distinct CVEs, with the devices they are assigned to and a link to their NVD entry. |

Overall, the inventory contains **23 devices**, **111 distinct CVEs** and **125 device–CVE pairs**. Some CVEs are assigned to more than one device, e.g., when two devices run the same software.

## How the inventory was built

The case study is a reference architecture of an industrial control network, organized according to the Purdue model (Fig. 4 of the paper), rather than an operational network. In DYNAPLAN, the vulnerability inventory is normally produced by a vulnerability scanner (e.g., Nessus or OpenVAS). Since no real infrastructure was available to scan, the inventory was built manually: for each device, we selected real CVEs that affect products of vendors commonly deployed in its role (e.g., Advantech WebAccess for HMI-2, Mitsubishi MELSEC controllers for PLC-2).

The reachability graph was not measured but derived from the network topology: two hosts are connected when they belong to the same network zone, or when the firewall between their zones allows communication between them, according to the segmentation prescribed by the Purdue model.

The EPSS scores of the CVEs are those published daily by FIRST (https://www.first.org/epss/).

## Device names

Device names follow the identifiers used in the tables of the paper (e.g., `PC1`, `srv1`, `PLC-1`). `Application-Server` corresponds to `A-S` in the tables of attack paths.

| Device | Number of CVEs |
|---|---|
| PC1 | 9 |
| srv1 | 9 |
| PC2 | 44 |
| PC3 | 7 |
| srv2 | 6 |
| PC4 | 7 |
| PC5 | 1 |
| PC6 | 4 |
| PC7 | 5 |
| PC8 | 3 |
| Application-Server | 2 |
| Historian | 2 |
| Domain-Controller | 4 |
| HMI-1 | 4 |
| HMI-2 | 2 |
| HMI-3 | 2 |
| HMI-4 | 2 |
| PLC-1 | 2 |
| PLC-2 | 2 |
| PLC-3 | 2 |
| PLC-4 | 2 |
| PLC-5 | 2 |
| PLC-6 | 2 |

## License

The data are released under the [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) license. If you use them, please cite the paper above.
