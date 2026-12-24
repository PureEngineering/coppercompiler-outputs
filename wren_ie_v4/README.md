# CERN WREN-Ie V4 — White Rabbit PCIe Event Node (10-Layer)

Original design by CERN ([EDMS EDA-04968-V4-0](https://edms.cern.ch/document/2939264), [LICENSE](LICENSE), CERN-OHL-W-2.0+).

![WREN-Ie V4 10-Layer Routing Timelapse](assets/wren_ie_v4_timelapse.gif)

[Full 1080p MP4](assets/wren_ie_v4_timelapse.mp4)

## Files

- **License:** [`LICENSE`](LICENSE)
- **KiCad 10:** [kicad/](kicad/) ([`.kicad_pro`](kicad/wren_ie_v4.kicad_pro) · [`.kicad_pcb`](kicad/wren_ie_v4.kicad_pcb) · [`.kicad_dru`](kicad/wren_ie_v4.kicad_dru) · [`.pretty/`](kicad/wren_ie_v4.pretty/))
- **Altium Designer:** [altium/](altium/) ([`.PrjPcb`](altium/wren_ie_v4.PrjPcb) · [`.PcbDoc`](altium/wren_ie_v4.PcbDoc) · [`.PcbLib`](altium/wren_ie_v4.PcbLib))
- **Fabrication:** [fab/](fab/) ([`gerbers/`](fab/gerbers/) · [`bom.csv`](fab/bom.csv) · [`bom_complete.csv`](fab/bom_complete.csv) · [`placements.csv`](fab/placements.csv) · [`fabrication.json`](fab/fabrication.json) · [`manifest.json`](fab/manifest.json) · [`readback.json`](fab/readback.json))

## 3D Views

![3D Isometric](assets/wren_ie_v4_3d_iso.png)

| Top | Bottom |
| :---: | :---: |
| ![Top](assets/wren_ie_v4_3d_top.png) | ![Bottom](assets/wren_ie_v4_3d_bottom.png) |

## Routing & Layers

![Full Routing](assets/wren_ie_v4_traces.png)

| Zynq UltraScale+ & Dual DDR4 | Dual VRM Power Bay |
| :---: | :---: |
| ![Zynq UltraScale+ & Dual DDR4](assets/wren_ie_v4_soc_ddr4.png) | ![Dual VRM Power Bay](assets/wren_ie_v4_power_vrm.png) |

| Front-Panel 50 Ω CPWG RF & Coax | PCIe Gen2 & High-Speed Tuning |
| :---: | :---: |
| ![Front-Panel 50 Ohm CPWG RF & Coax](assets/wren_ie_v4_rf_cpwg.png) | ![PCIe Gen2 & High-Speed Tuning](assets/wren_ie_v4_pcie_meanders.png) |

![10-Layer Stackup](assets/wren_ie_v4_layers_10l.png)
