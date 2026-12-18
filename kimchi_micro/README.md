# GroupGets kimχ micro — i.MX8M Mini SBC (8-Layer)

Original design by Kurt Kiefer ([@kekiefer](https://github.com/kekiefer)) & GroupGets ([groupgets/kimchi-micro](https://github.com/groupgets/kimchi-micro/tree/master/hardware_sbc), Copyright © 2020 GroupGets, LLC, [`LICENSE`](LICENSE)).

![kimchi micro 8-Layer Routing Timelapse](assets/kimchi_micro_timelapse.gif)

[Full 1080p MP4](assets/kimchi_micro_timelapse.mp4)

## Files

- **License:** [`LICENSE`](LICENSE)
- **CCHDL Source:** [hdl/](hdl/) ([`kimchi_micro.cchdl`](hdl/kimchi_micro.cchdl) · [`components/`](hdl/components/))
- **KiCad 10:** [kicad/](kicad/) ([`.kicad_pro`](kicad/kimchi_micro.kicad_pro) · [`.kicad_pcb`](kicad/kimchi_micro.kicad_pcb) · [`.kicad_dru`](kicad/kimchi_micro.kicad_dru) · [`.pretty/`](kicad/kimchi_micro.pretty/))
- **Altium Designer:** [altium/](altium/) ([`.PrjPcb`](altium/kimchi_micro.PrjPcb) · [`.PcbDoc`](altium/kimchi_micro.PcbDoc) · [`.PcbLib`](altium/kimchi_micro.PcbLib))
- **Fabrication:** [fab/](fab/) ([`gerbers/`](fab/gerbers/) · [`bom.csv`](fab/bom.csv) · [`bom_complete.csv`](fab/bom_complete.csv) · [`placements.csv`](fab/placements.csv) · [`manifest.json`](fab/manifest.json) · [`readback.json`](fab/readback.json))

## 3D Views

![3D Isometric](assets/kimchi_micro_3d_iso.png)

| Top | Bottom |
| :---: | :---: |
| ![Top](assets/kimchi_micro_3d_top.png) | ![Bottom](assets/kimchi_micro_3d_bottom.png) |

## Routing & Layers

![Full Routing](assets/kimchi_micro_traces.png)

| BD71847 6-Buck + USB-C Power Bay (`F.Cu`) | MP2636 Charger + Buck Caps + Battery Bay (`B.Cu`) |
| :---: | :---: |
| ![Power Bay F.Cu](assets/kimchi_micro_pmic_fcu.png) | ![Power Bay B.Cu](assets/kimchi_micro_pwr_bcu.png) |

![i.MX8M Mini + LPDDR4 + MIPI Bus](assets/kimchi_micro_soc_dram.png)

![8-Layer Stackup](assets/kimchi_micro_layers_8l.png)
