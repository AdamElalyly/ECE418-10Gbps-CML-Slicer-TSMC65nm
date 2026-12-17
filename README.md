# 10-Gb/s CML Slicer — Cadence Virtuoso Library (TSMC 65 nm)

Contains the clean Cadence OA library `slicer_serial_links_project` (without lock files):
- `cmos_inv_1x` (schematic, symbol)
- `cmos_inv_3x` (schematic, symbol)
- `clk_buf` (schematic, symbol)
- `cml_latch` (schematic, symbol)
- `cml_slicer` (schematic, symbol)
- `tb_cml_slicer` (schematic)

## How to Use on Another VM
```bash
git clone https://github.com/AdamElalyly/ECE418-10Gbps-CML-Slicer-TSMC65nm.git
```
Then add to your `cds.lib`:
```
DEFINE slicer_serial_links_project /path/to/ECE418-10Gbps-CML-Slicer-TSMC65nm/slicer_serial_links_project
```
