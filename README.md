# ImmortalWrt - MT798x

```
This repository is worked on ImmortalWrt with MTK OpenWrt Feeds patches imported.
```

## Commit Cutoff Revisions

### ImmortalWrt: [761b7ff](https://github.com/immortalwrt/immortalwrt/commit/761b7ff22cbf7c13f28fc631bd70a84d295fd627)

```
Merge Official Source

Signed-off-by: Tianling Shen <cnsztl@immortalwrt.org>
```

> Kernel 6.12.118 and the matching patch refreshes are backported from
> ImmortalWrt [8d054d9](https://github.com/immortalwrt/immortalwrt/commit/8d054d984a54c9ff4a733b14cd7400742e844b46).

### MTK OpenWrt Feeds: [13164c7](https://github.com/mediatek/mtk-openwrt-feeds/commit/13164c723d9834ba57fdcca64dc17c2770116301)

```
[kernel-6.12][common][eth][Refactor FE miscellaneous interrupt handling to remove the FE_INT_FQ_EMPTY and avoid false triggering of NETSYS SER]

[Description]
Refactor FE miscellaneous interrupt handling to remove the
FE_INT_FQ_EMPTY and avoid false triggering of NETSYS SER.

[Root Cause]
We found that in an FC mismatch scenario, the number of free pages
can drop below the FE_DROP threshold, which falsely triggers the
FE_INT_FQ_EMPTY interrupt and results in the false triggering of
NETSYS SER.

[Solution]
Remove the FE_INT_FQ_EMPTY and avoid false triggering of NETSYS SER.

[How to Verify]
N/A

[Info to Customer]
N/A


Change-Id: I43cacefd7b4fa27263d0c1d058288e59b8f0a1d4
```

### l1parser: [081bb31](https://github.com/chasey-dev/l1parser/commit/081bb31211efc74594d25bfd1bb5811f3408a205)

```
feat(ucode): add get all device map support
```
## About External Devices HNAT
> [!WARNING]
> Current HNAT support for external devices is basic and lack of complete test for various types. Please use with caution.

> [!IMPORTANT]
> Please keep interface `rxppd` in your bridge device (e.g. `br-lan`) while using external device HNAT.

### Support Matrix:
|               |  Ext as WAN   | Ext as LAN                |
|   :----:      |   :----:      | :----:                    |
|  **Ethernet** |      ✔️       |   ❌                     |
| **AP/ApCli**  |      ✔️       |   ⚠️(**Untested**)       |

## Acknowledgements
HNAT support for external devices is adapted from [Padavanonly's repo](https://github.com/padavanonly/immortalwrt-mt798x-6.6). 