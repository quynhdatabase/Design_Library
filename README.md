# Design Library

Thư viện IP Verilog/SystemVerilog và mô hình kiểm thử cocotb, quản lý dưới dạng git submodule.

Thông tin chi tiết từng submodule (ngôn ngữ, số sao, fork, commit cuối, testbench và kiến trúc testbench): xem [SUBMODULES.md](SUBMODULES.md).

## Cài đặt

```powershell
git clone --recurse-submodules <url-repo>
# hoặc, nếu đã clone:
git submodule update --init --recursive
```

Mọi submodule trong `.gitmodules` đều được cấu hình:

- `ignore = all`: `git status` của repo chính bỏ qua mọi thay đổi bên trong submodule.
- `fetchRecurseSubmodules = false`: `git pull` / `git fetch` repo chính không kéo theo submodule.

Nội dung submodule chỉ được tải về khi chạy `git submodule update --init` (có thể chỉ định thư mục, ví dụ `git submodule update --init axi/verilog-axi`). Cập nhật submodule lên commit mới nhất: `git submodule update --remote <thư-mục>`.

> Lưu ý: với `ignore = all`, khi submodule đổi commit, `git status` / `git add -A` sẽ không hiện ra. Muốn ghi nhận commit mới của submodule thì `git add <thư-mục>` một cách tường minh.

## Nội dung

### IP Verilog (alexforencich, license MIT)

Mỗi repo `verilog-<tên>` nằm trong thư mục `<tên>/verilog-<tên>`.

| Thư mục | Repo | Mô tả |
|---|---|---|
| `axi` | [verilog-axi](https://github.com/alexforencich/verilog-axi) | AXI4 / AXI4-Lite: crossbar, interconnect, DMA, RAM, adapter |
| `axis` | [verilog-axis](https://github.com/alexforencich/verilog-axis) | AXI-Stream: FIFO, mux/demux, switch, adapter |
| `cam` | [verilog-cam](https://github.com/alexforencich/verilog-cam) | Content-addressable memory |
| `dsp` | [verilog-dsp](https://github.com/alexforencich/verilog-dsp) | Các khối DSP |
| `ethernet` | [verilog-ethernet](https://github.com/alexforencich/verilog-ethernet) | Ethernet MAC/PHY, UDP/IP stack |
| `flowgen` | [verilog-flowgen](https://github.com/alexforencich/verilog-flowgen) | Bộ sinh luồng dữ liệu |
| `ft245` | [verilog-ft245](https://github.com/alexforencich/verilog-ft245) | Giao tiếp FTDI FT245 |
| `i2c` | [verilog-i2c](https://github.com/alexforencich/verilog-i2c) | I2C master/slave |
| `lfsr` | [verilog-lfsr](https://github.com/alexforencich/verilog-lfsr) | LFSR, CRC, scrambler, PRBS |
| `mersenne` | [verilog-mersenne](https://github.com/alexforencich/verilog-mersenne) | Bộ sinh số ngẫu nhiên Mersenne Twister |
| `pcie` | [verilog-pcie](https://github.com/alexforencich/verilog-pcie) | PCI Express: DMA, AXI bridge |
| `uart` | [verilog-uart](https://github.com/alexforencich/verilog-uart) | UART với giao tiếp AXI-Stream |
| `wishbone` | [verilog-wishbone](https://github.com/alexforencich/verilog-wishbone) | Bus Wishbone |

> `verilog-hashtable` và `verilog-priorityqueue` không được thêm vì là repo rỗng.
> `verilog-axi` đã có thông báo ngừng phát triển; xem thư viện kế nhiệm [taxi](#cùng-tác-giả) bên dưới.

### Bridge AXI → APB / AHB và thư viện AXI của PULP

| Thư mục | Repo | License | Mô tả |
|---|---|---|---|
| `axi2apb/pulp-axi` | [pulp-platform/axi](https://github.com/pulp-platform/axi) | Solderpad 0.51 | Thư viện AXI4 SystemVerilog của ETH Zürich (crossbar, CDC, DMA, ...). **AXI→APB:** `src/axi_to_apb.sv`, `src/axi_lite_to_apb.sv` |
| `common/common_cells` | [pulp-platform/common_cells](https://github.com/pulp-platform/common_cells) | Solderpad 0.51 | FIFO, arbiter, CDC, ... **Bắt buộc** khi dùng `pulp-axi` |
| `axi2ahb/Cores-VeeR-EL2` | [chipsalliance/Cores-VeeR-EL2](https://github.com/chipsalliance/Cores-VeeR-EL2) | Apache-2.0 | Core RISC-V VeeR EL2 (CHIPS Alliance). **AXI→AHB-Lite:** `design/lib/axi4_to_ahb.sv` (và chiều ngược lại `ahb_to_axi4.sv`), có test cocotb trong `verification/block/lib_axi4_to_ahb` |

Ghi chú:
- `Cores-VeeR-EL2` được thêm dạng shallow (`--depth 1`, `shallow = true` trong `.gitmodules`) vì repo đầy đủ khoảng 196MB. Bridge này phụ thuộc `el2_pkg`, `el2_param` và các flop `rvdff*` trong `design/lib` của VeeR, nên cần kèm các file đó khi dùng riêng.
- Không có repo AXI→AHB độc lập nào đủ uy tín: [freecores/robust_axi2ahb](https://github.com/freecores/robust_axi2ahb) đã cũ, alpha và cần parser RobustVerilog. Các repo nhỏ khác trên GitHub chủ yếu là bài tập.
- Phương án AXI→APB khác: `rtl/axil2apb.v` trong [ZipCPU/wb2axip](https://github.com/ZipCPU/wb2axip) (có formal verification). Không dùng `pulp-platform/axi2apb` vì đã bị archive.

### DDR4

| Thư mục | Repo | License | Mô tả |
|---|---|---|---|
| `ddr4/litedram` | [enjoy-digital/litedram](https://github.com/enjoy-digital/litedram) | BSD-2-Clause | DRAM controller của LiteX (SDR → DDR4, LPDDR4/5). DDR4 trên Xilinx UltraScale/UltraScale+ qua PHY `litedram/phy/usddrphy.py`. Viết bằng Migen (Python): sinh Verilog bằng `litedram_gen` (xem `examples/`), cần Python + Migen/LiteX |

| `ddr4/UberDDR4` | [AngeloJacobo/UberDDR4](https://github.com/AngeloJacobo/UberDDR4) | **GPL-3.0** | **Verilog.** Controller + PHY DDR4 hoàn chỉnh, giao tiếp DFI 3.1 giữa controller và PHY, cổng Wishbone B4 pipelined (có wrapper AXI4). Tỉ lệ 1:4, chạy được DDR4-2400 trên Kintex UltraScale (PHY native BITSLICE), có BIST, đã chạy Linux trên board AXKU3. Có formal (SymbiYosys) và regression 26 cấu hình với mô hình DDR4 của Micron. Phát triển tiếp từ UberDDR3 |
| `ddr4/oprecomp-ddr4` | [oprecomp/DDR4_controller](https://github.com/oprecomp/DDR4_controller) | Apache-2.0 | **SystemVerilog.** Controller DDR4 của TU Kaiserslautern (dự án EU OPRECOMP), chuyển từ controller DDR3 vốn thiết kế cho ASIC. Có bank FSM, rank FSM, cmd mux, giao tiếp AXI. PHY dùng MIG "PHY only" của Xilinx (sinh bằng Vivado 2019.1). Đã test trên board HTG-VKUS-V095 với DIMM DDR4. Ngừng cập nhật từ 2021 |
| `ddr4/OpenDRAM` | [FanosResearch/OpenDRAM](https://github.com/FanosResearch/OpenDRAM) | Solderpad 0.51 | **SystemVerilog.** Soft memory controller DDR4 hiệu năng cao (bài báo FPT 2025), có 5 phiên bản command scheduler để so sánh. Thay controller trong MIG của AMD bằng cách patch file MIG (Vivado 2022.1), giữ lại PHY của MIG. Có mô phỏng chạy theo memory trace |

> Chọn theo nhu cầu:
>
> - Muốn RTL mở hoàn toàn, kể cả PHY: **UberDDR4**, nhưng license là GPL-3.
> - Cần license thoáng: **oprecomp-ddr4** hoặc **OpenDRAM**. Cả hai đều phụ thuộc PHY của MIG Xilinx/AMD.
> - Dùng được cả ngoài Xilinx: **litedram**, nhưng viết bằng Migen.
>
> Phương án khác (chỉ DDR3): [ultraembedded/core_ddr3_controller](https://github.com/ultraembedded/core_ddr3_controller), [AngeloJacobo/UberDDR3](https://github.com/AngeloJacobo/UberDDR3) (GPL-3.0). [ananthbhat94/DDR4MemoryController](https://github.com/ananthbhat94/DDR4MemoryController) (SV) chỉ là đồ án môn học: không có PHY, testbench rất sơ sài.

### ARM core

| Thư mục | Repo | License | Mô tả |
|---|---|---|---|
| `arm/amber` | [freecores/amber](https://github.com/freecores/amber) (mirror của [OpenCores Amber](https://opencores.org/project/amber)) | LGPL | Core 32-bit tương thích ARMv2a, giao tiếp Wishbone, đã chạy trên FPGA. `hw/vlog/amber23` (pipeline 3 tầng, ~0.75 DMIPS/MHz) và `amber25` (5 tầng, nhanh hơn 30–40%). Không có MMU |

Ghi chú:
- Core ARM chính hãng (Cortex-M0/M3 qua chương trình Arm DesignStart) không phải mã nguồn mở và không được phân phối lại qua git.
- Amber dùng ISA ARMv2a vì ISA này không còn bị patent ràng buộc và vẫn được GNU toolchain hỗ trợ. Mã nguồn đã cũ (2014) nhưng ổn định.
- Phương án khác: [risclite/ARM9-compatible-soft-CPU-core](https://github.com/risclite/ARM9-compatible-soft-CPU-core) (ARMv4, Apache-2.0, chạy được Linux trong mô phỏng). Cần lưu ý rủi ro pháp lý khi dùng ISA ARM mới hơn mà không có license của Arm.

### RISC-V core (thư mục `riscv/`)

| Thư mục | Repo | License | Mô tả |
|---|---|---|---|
| `riscv/serv` | [olofk/serv](https://github.com/olofk/serv) | ISC | Core RISC-V bit-serial nhỏ nhất thế giới (RV32I), cho thiết kế cần diện tích tối thiểu |
| `riscv/ibex` | [lowRISC/ibex](https://github.com/lowRISC/ibex) | Apache-2.0 | RV32IMC(B) 2–3 tầng, dùng trong OpenTitan. Verify rất kỹ (UVM, formal). Lựa chọn mặc định cho MCU nhỏ |
| `riscv/cv32e40p` | [openhwfoundation/cv32e40p](https://github.com/openhwfoundation/cv32e40p) | Solderpad 0.51 | RV32IMFC 4 tầng (gốc RI5CY của PULP), có mở rộng DSP/SIMD, FPU tuỳ chọn. Verify công nghiệp bởi OpenHW |
| `riscv/cva6` | [openhwfoundation/cva6](https://github.com/openhwfoundation/cva6) | Solderpad 0.51 | RV64GC/RV32 6 tầng, có MMU, **chạy được Linux** (gốc Ariane). Có SoC mẫu `corev_apu` cho FPGA |
| `axi2ahb/Cores-VeeR-EL2` | [chipsalliance/Cores-VeeR-EL2](https://github.com/chipsalliance/Cores-VeeR-EL2) | Apache-2.0 | (đã thêm từ trước) RV32IMC 4 tầng của CHIPS Alliance / Western Digital |

Ghi chú:
- `ibex` và `cva6` được thêm dạng shallow (repo đầy đủ lần lượt ~74MB và ~170MB).
- `cva6` có submodule lồng nhau (ví dụ `core/cvfpu`, `core/cache_subsystem/hpdcache` là bắt buộc để build core). Chạy lệnh sau trước khi dùng:
  `git -C riscv/cva6 submodule update --init --recursive`
- Không chọn: [YosysHQ/picorv32](https://github.com/YosysHQ/picorv32) (rất phổ biến nhưng đã archive), [SpinalHDL/VexRiscv](https://github.com/SpinalHDL/VexRiscv) (viết bằng SpinalHDL/Scala), [chipsalliance/rocket-chip](https://github.com/chipsalliance/rocket-chip) (viết bằng Chisel), [ultraembedded/biriscv](https://github.com/ultraembedded/biriscv) (superscalar, ngừng cập nhật từ 2021).

### PCIe

| Thư mục | Repo | License | Mô tả |
|---|---|---|---|
| `pcie/verilog-pcie` | [alexforencich/verilog-pcie](https://github.com/alexforencich/verilog-pcie) | MIT | (đã có) Verilog thuần: DMA, AXI bridge trên hard IP PCIe Xilinx/Intel |
| `pcie/litepcie` | [enjoy-digital/litepcie](https://github.com/enjoy-digital/litepcie) | BSD-2-Clause | Core PCIe của LiteX, có DMA scatter-gather, MSI/MSI-X, driver Linux sẵn. Hỗ trợ Xilinx 7-series/UltraScale(+), Lattice ECP5, Gowin. Viết bằng Migen (Python), sinh Verilog bằng `litepcie_gen` |

> PCIe trên FPGA luôn dựa vào hard IP (PHY + Data Link) của hãng. Các core trên là lớp Transaction/DMA phía trên.

### DMA (AXI / AXI-Stream)

| Thư mục | Repo | License | Mô tả |
|---|---|---|---|
| `dma/iDMA` | [pulp-platform/iDMA](https://github.com/pulp-platform/iDMA) | Solderpad 0.51 | DMA engine mô-đun của ETH Zürich, backend AXI4, AXI-Lite, **AXI-Stream**, OBI, TileLink... Có frontend 1D/ND, descriptor. Dùng trong nhiều SoC PULP đã tape-out. Phụ thuộc `pulp-axi` và `common_cells` (đã có); RTL một số biến thể được sinh qua `make` (Python + Bender) |

> DMA có sẵn trong repo: `axi/verilog-axi` (`axi_dma`, `axi_cdma`: AXI ↔ AXI-Stream), `pcie/verilog-pcie` (DMA PCIe), `pcie/litepcie`.

### H.264

| Thư mục | Repo | License | Mô tả |
|---|---|---|---|
| `h264/nova` | [freecores/nova](https://github.com/freecores/nova) (mirror [OpenCores nova](https://opencores.org/projects/nova)) | Xem OpenCores (LGPL) | Bộ **giải mã** H.264 Baseline bằng Verilog. Tài liệu trong `doc/nova_spec.doc` |

> Không có core H.264 mã nguồn mở nào ở mức sản phẩm. `nova` đã cũ (2014), cần tự verify kỹ. Không có encoder Verilog đáng tin: [OpenCores oc-h264-encoder](https://opencores.org/projects/oc-h264-encoder) dang dở, [hardh264](https://github.com/bcattle/hardh264/) viết bằng VHDL. [openasic-org/xk264](https://github.com/openasic-org/xk264) là encoder H.264 viết bằng Verilog, khá đầy đủ, nhưng repo không có license, nên mặc định không được phép dùng lại nếu chưa xin tác giả. Với sản phẩm thật nên dùng hard codec (VCU trên Zynq UltraScale+ EV) hoặc IP thương mại.

### SHA-256

| Thư mục | Repo | License | Mô tả |
|---|---|---|---|
| `sha256/sha256` | [secworks/sha256](https://github.com/secworks/sha256) | BSD-2-Clause | Core SHA-256/SHA-224 của Secworks (Joachim Strömbergson), giao tiếp register 32-bit đơn giản, có testbench và model Python. Được dùng rộng rãi, vẫn bảo trì |

### JPEG

| Thư mục | Repo | License | Mô tả |
|---|---|---|---|
| `jpeg/core_jpeg` | [ultraembedded/core_jpeg](https://github.com/ultraembedded/core_jpeg) | Apache-2.0 | **Giải mã** JPEG baseline, đầu vào AXI-Stream, hỗ trợ bảng Huffman/DQT động, Verilog 2001, dùng tốt với Verilator |
| `jpeg/jpegencode` | [freecores/jpegencode](https://github.com/freecores/jpegencode) (mirror [OpenCores jpegencode](https://opencores.org/projects/jpegencode)) | Xem OpenCores | **Mã hoá** JPEG từ RGB, Verilog thuần, chỉ hỗ trợ 4:4:4. Trạng thái alpha |

> Bản kèm thanh ghi + DMA cho decoder: [ultraembedded/core_jpeg_decoder](https://github.com/ultraembedded/core_jpeg_decoder).

### EEPROM controller

| Thư mục | Repo | License | Mô tả |
|---|---|---|---|
| `eeprom/i2c-eeprom` | [mcgodfrey/i2c-eeprom](https://github.com/mcgodfrey/i2c-eeprom) | MIT | Controller đọc EEPROM I2C (dòng 24LCxx) cho board Mojo, gồm `i2c_master.v`, `read_eeprom.v`. Nhỏ, cũ (2016), mức tham khảo |

> Không có EEPROM controller mã nguồn mở nào thật sự uy tín. Cách chắc chắn hơn: dùng `i2c/verilog-i2c` (`i2c_master`) cho EEPROM I2C 24xx, hoặc `spi/spi-master` cho EEPROM SPI 25xx, rồi viết FSM lệnh EEPROM phía trên.

### VGA / Display

| Thư mục | Repo | License | Mô tả |
|---|---|---|---|
| `vga/display_controller` | [projf/display_controller](https://github.com/projf/display_controller) | MIT | Display controller của Project F: VGA, DVI, HDMI. Có sẵn 640x480, 800x600, 1280x720, 1920x1080 và độ phân giải tuỳ chỉnh. Tài liệu tốt. Phần DVI/HDMI dùng SerDes của Xilinx 7-series (xem `doc/porting.md` khi port) |

> Phương án khác: [ZipCPU/vgasim](https://github.com/ZipCPU/vgasim) (có mô phỏng VGA/HDMI bằng Verilator), [cliffordwolf/SimpleVOut](https://github.com/cliffordwolf/SimpleVOut).

### Timer / PWM (thư mục `timer/`)

| Thư mục | Repo | License | Mô tả |
|---|---|---|---|
| `timer/apb_adv_timer` | [pulp-platform/apb_adv_timer](https://github.com/pulp-platform/apb_adv_timer) | Solderpad 0.51 | Advanced timer qua APB: 4 timer, mỗi timer 4 kênh PWM (`pwm_o`), có input capture (`signal_i`), dùng được để đo PWM/PPM từ bộ thu RC |
| `timer/apb_timer` | [pulp-platform/apb_timer](https://github.com/pulp-platform/apb_timer) | Solderpad 0.51 | Timer đơn giản qua APB (compare, ngắt) |

> **DShot** (giao thức ESC số): chưa có IP Verilog đáng tin. [uastw-embsys/dshot-fpga-ip-core](https://github.com/uastw-embsys/dshot-fpga-ip-core) viết bằng VHDL, license CERN-OHL-S, gần như không ai dùng. Nên tự viết một khối nhỏ tạo frame DShot dựa trên timer, vì giao thức chỉ là độ rộng xung cố định cho bit 0/1.

### GPIO

| Thư mục | Repo | License | Mô tả |
|---|---|---|---|
| `gpio/apb_gpio` | [pulp-platform/apb_gpio](https://github.com/pulp-platform/apb_gpio) | Solderpad 0.51 | GPIO 32 bit qua APB, có ngắt theo cạnh/mức |

### Debug / Interrupt controller (RISC-V)

| Thư mục | Repo | License | Mô tả |
|---|---|---|---|
| `debug/riscv-dbg` | [pulp-platform/riscv-dbg](https://github.com/pulp-platform/riscv-dbg) | Solderpad 0.51 | Debug module theo RISC-V Debug Spec 0.13 kèm JTAG DTM, dùng với OpenOCD. Được dùng trong CVA6, Ibex, CV32E40P. Cần `common/common_cells` |
| `irq/rv_plic` | [pulp-platform/rv_plic](https://github.com/pulp-platform/rv_plic) | Apache-2.0 | Platform-Level Interrupt Controller (PLIC), tách từ OpenTitan |

### SD card

| Thư mục | Repo | License | Mô tả |
|---|---|---|---|
| `sdcard/sdspi` | [ZipCPU/sdspi](https://github.com/ZipCPU/sdspi) | **GPL-3.0** | Controller SD card chế độ SPI và SDIO/eMMC (bus 1/4/8 bit, có DMA), giao tiếp Wishbone, có formal verification và mô hình mô phỏng. Phù hợp làm logger lưu dữ liệu bay |

> GPL-3: nếu tích hợp vào thiết kế đóng thì cần xem lại license.

### CAN

| Thư mục | Repo | License | Mô tả |
|---|---|---|---|
| `can/can` | [freecores/can](https://github.com/freecores/can) | LGPL-2.1 | CAN controller của OpenCores, tương thích SJA1000, giao tiếp Wishbone hoặc 8051. Đã được dùng thực tế nhiều năm. Chỉ CAN 2.0, không có CAN-FD |

> Phương án khác: [CTU-CAN-FD](https://gitlab.fel.cvut.cz/canbus/ctucanfd_ip_core) (VHDL, có CAN-FD, chất lượng cao, có driver Linux mainline, nhưng dùng thương mại cần mua license), [WangXuan95/FPGA-CAN](https://github.com/WangXuan95/FPGA-CAN) (Verilog, GPL-3).

### MIPI CSI-2 (camera)

| Thư mục | Repo | License | Mô tả |
|---|---|---|---|
| `mipi/mipi-csi-2` | [hdl-util/mipi-csi-2](https://github.com/hdl-util/mipi-csi-2) | MIT / Apache-2.0 | Bộ thu MIPI CSI-2 (SystemVerilog): xử lý packet, header ECC, RAW8/RAW10 sang pixel. Phần D-PHY dùng LVDS/IO của FPGA, cần ghép phù hợp với board |

> Phương án khác: [aquaxis/aq_mipi_csi2rx_ultrascaleplus](https://github.com/aquaxis/aq_mipi_csi2rx_ultrascaleplus) (MIT, cho UltraScale+), [hellgate202/csi2_rx](https://github.com/hellgate202/csi2_rx) (GPL-3).
>
### ISP (Image Signal Processor)

| Thư mục | Repo | License | Mô tả |
|---|---|---|---|
| `isp/mini-isp` | [amd/mini-isp](https://github.com/amd/mini-isp) | MIT | **SystemVerilog.** ISP tối giản của AMD cho FPGA, giao tiếp AXI-Stream video + AXI-Lite. Pipeline gồm: decompanding, black level, demosaic (debayer), color gain/AWB, CCM, gamma, histogram stretch/tone mapping. Có model Python, script tune camera, thiết kế Vivado và driver cho board AMD. Đang phát triển tích cực |

> Ghép với `mipi/mipi-csi-2`: CSI-2 RX → RAW → `mini-isp` → RGB. Phương án khác: [openasic-org/xkISP](https://github.com/openasic-org/xkISP) (đầy đủ hơn nhưng viết bằng HLS, license không rõ), [bxinquan/nios2_cam_isp_demo](https://github.com/bxinquan/nios2_cam_isp_demo) (Verilog, MIT, demo cũ).

### Mã hoá / bảo mật (secworks, BSD-2)

| Thư mục | Repo | License | Mô tả |
|---|---|---|---|
| `aes/aes` | [secworks/aes](https://github.com/secworks/aes) | BSD-2-Clause | AES-128/256 mã hoá và giải mã, cùng tác giả với `sha256/sha256`, có testbench, đã được kiểm tra trên ASIC/FPGA. Dùng để mã hoá datalink |
| `trng/trng` | [secworks/trng](https://github.com/secworks/trng) | BSD-2-Clause | True random number generator (nguồn entropy từ ring oscillator và avalanche noise, có ChaCha CSPRNG). Dùng để sinh khoá |

### CORDIC

| Thư mục | Repo | License | Mô tả |
|---|---|---|---|
| `cordic/cordic` | [ZipCPU/cordic](https://github.com/ZipCPU/cordic) | GPL-3 (generator) / LGPL-3 (RTL sinh ra) | Bộ sinh CORDIC tham số hoá: sin/cos, xoay vector, chuyển rect→polar, có ước lượng sai số. Dùng cho tính toán góc/hướng trong điều khiển bay hoặc NCO |

### RSA (RSA-1024 / RSA-2048)

| Thư mục | Repo | License | Mô tả |
|---|---|---|---|
| `rsa/modexpng` | [Cryptech modexpng](https://git.cryptech.is/core/math/modexpng.git) | BSD-3-Clause | Lõi lũy thừa modulo (phép toán chính của RSA), dùng Montgomery, hỗ trợ CRT (Garner) và blinding chống side-channel. Key tối đa 4096 bit, nên dùng được cho cả RSA-1024 và RSA-2048. Đã chạy thật trong HSM CrypTech Alpha (Artix-7) |

> modexpng tối ưu cho DSP48E1/BRAM của Xilinx 7-series, nhưng có sẵn wrapper `*_generic.v` cho FPGA hoặc ASIC khác. Lõi chỉ làm phép `M^e mod N`; việc padding (PKCS#1 / OAEP / PSS), băm và sinh khoá phải làm ở phần mềm. Submodule này lấy từ `git.cryptech.is`, không phải GitHub.
>
> Đã cân nhắc nhưng không chọn [secworks/modexp](https://github.com/secworks/modexp), vì README của chính repo ghi là "Really broken. Does NOT work".

### GPU

| Thư mục | Repo | License | Mô tả |
|---|---|---|---|
| `gpu/vortex` | [vortexgpgpu/vortex](https://github.com/vortexgpgpu/vortex) | Apache-2.0 | GPGPU mã nguồn mở dựa trên RISC-V (Georgia Tech), hỗ trợ OpenCL, có driver và simulator (simx). Chạy trên FPGA Xilinx/Altera, phát triển rất tích cực. Shallow clone (~270 MB) |

> Vortex có các submodule lồng nhau (`third_party/cvfpu`, `hardfloat`, `softfloat`, `ramulator`...) chưa được tải. Khi cần: `git -C gpu/vortex submodule update --init --recursive`.
>
> Phương án khác: [jbush001/NyuziProcessor](https://github.com/jbush001/NyuziProcessor) (GPGPU, Apache-2.0), [VerticalResearchGroup/miaow](https://github.com/VerticalResearchGroup/miaow) (GPU tương thích AMD Southern Islands, BSD-3, cũ), [hughperkins/VeriGPU](https://github.com/hughperkins/VeriGPU) (MIT, đang ở giai đoạn đầu).

### DPU (Deep-learning Processing Unit)

| Thư mục | Repo | License | Mô tả |
|---|---|---|---|
| `dpu/nvdla-hw` | [nvdla/hw](https://github.com/nvdla/hw) | NVIDIA Open NVDLA License | Bộ tăng tốc deep learning của NVIDIA: convolution, activation, pooling, normalization. Có cấu hình nv_full, nv_large, nv_small, kèm cmodel, testbench và hướng dẫn tích hợp. Shallow clone |
| `dpu/sauria` | [bsc-loca/sauria](https://github.com/bsc-loca/sauria) | Solderpad 2.1 (Apache-2.0) | **SystemVerilog.** Bộ tăng tốc CNN của Barcelona Supercomputing Center, lõi là systolic array GEMM (mặc định 8×16 = 128 PE, FP16), tính convolution và GEMM với kích thước bất kỳ. Tham số hoá được kích thước mảng, bộ nhớ local và định dạng số. Có DMA, giao tiếp AXI. Nhẹ hơn NVDLA nhiều, hợp với FPGA |

> NVDLA: RTL ở `vmod/` cần sinh bằng tool `tmake` trước khi dùng. Nhánh `nv_small` nhỏ gọn hơn, phù hợp FPGA. Repo đã ngừng phát triển từ 2022 nhưng vẫn là DLA mở hoàn chỉnh nhất.
>
> SAURIA có submodule lồng (`pulp_platform/axi`, `common_cells`, `fpnew`, `redma`, `tools/verilator`) chưa được tải. Khi cần: `git -C dpu/sauria submodule update --init --recursive`.
>
> Phương án khác: [ucb-bar/gemmini](https://github.com/ucb-bar/gemmini) (systolic array, Chisel), [apache/tvm-vta](https://github.com/apache/tvm-vta) (HLS/Chisel), [jofrfu/tinyTPU](https://github.com/jofrfu/tinyTPU) (VHDL), [thousrm/universal_NPU-CNN_accelerator](https://github.com/thousrm/universal_NPU-CNN_accelerator) (Verilog, MIT, đồ án nhỏ). DPU của Xilinx (Vitis AI) là IP đóng, chỉ phân phối dạng netlist mã hoá.

### Số học: multiplier / divider / FPU (thư mục `arith/`)

| Thư mục | Repo | License | Mô tả |
|---|---|---|---|
| `arith/cvfpu` | [openhwgroup/cvfpu](https://github.com/openhwgroup/cvfpu) (FPnew) | Apache-2.0 / Solderpad | FPU tham số hoá (FP64/32/16/8, bfloat16): FMA, chia, căn bậc hai, so sánh, chuyển đổi. Có SIMD, pipeline cấu hình được. Dùng trong CVA6, Snitch, Vortex. Cần `common/common_cells` |
| `arith/fpu` | [dawsonjon/fpu](https://github.com/dawsonjon/fpu) | MIT | Các khối IEEE-754 đơn giản và tách rời: adder, multiplier, divider (single và double), chuyển đổi int↔float. Dễ đọc, dễ tích hợp, có testbench so với kết quả phần mềm |
| `arith/verilog_fixed_point_math_library` | [freecores/verilog_fixed_point_math_library](https://github.com/freecores/verilog_fixed_point_math_library) | LGPL-2.1 | Nhân và chia số fixed-point (định dạng Q tham số hoá): `qmult`, `qmults` (nhân tuần tự), `qdiv`, `qadd` |

> Nhân/chia số nguyên: các core RISC-V trong thư viện đều có sẵn khối M-extension có thể tách ra dùng, ví dụ `riscv/ibex/rtl/ibex_multdiv_fast.sv` và `ibex_multdiv_slow.sv`, hoặc `riscv/cv32e40p/rtl/cv32e40p_mult.sv` và `cv32e40p_alu_div.sv`. Với FPGA, nhân số nguyên nên để tool suy ra DSP slice từ toán tử `*`.

### SPI / QSPI

| Thư mục | Repo | License | Mô tả |
|---|---|---|---|
| `spi/spi-master` | [nandland/spi-master](https://github.com/nandland/spi-master) | MIT | SPI master (có biến thể kèm chip-select) và SPI slave, Verilog + VHDL, hỗ trợ cả 4 SPI mode |
| `qspi/qspiflash` | [ZipCPU/qspiflash](https://github.com/ZipCPU/qspiflash) | **LGPL-3.0** | Controller SPI/Dual/Quad SPI flash qua Wishbone (`spixpress`, `dualflexpress`, `qflexpress`), có formal verification, mô hình flash C++ cho Verilator và driver phần mềm |

> Đã cân nhắc nhưng không chọn `pulp-platform/axi_spi_master` (có QSPI, giao tiếp AXI) vì repo đã bị archive.

### Mô hình kiểm thử cocotb (thư mục `cocotb/`)

| Thư mục | Mô tả |
|---|---|
| [`cocotb/cocotbext-axi`](https://github.com/alexforencich/cocotbext-axi) | Mô hình AXI, AXI-Lite, AXI-Stream |
| [`cocotb/cocotbext-eth`](https://github.com/alexforencich/cocotbext-eth) | Mô hình Ethernet (GMII, RGMII, XGMII, PTP) |
| [`cocotb/cocotbext-i2c`](https://github.com/alexforencich/cocotbext-i2c) | Mô hình I2C |
| [`cocotb/cocotbext-pcie`](https://github.com/alexforencich/cocotbext-pcie) | Mô hình PCI Express |
| [`cocotb/cocotbext-uart`](https://github.com/alexforencich/cocotbext-uart) | Mô hình UART |

## Các thư viện tham khảo

Các nguồn IP mã nguồn mở uy tín, chưa thêm vào repo.

### Cùng tác giả

- [fpganinja/taxi](https://github.com/fpganinja/taxi): thư viện SystemVerilog mới của Alex Forencich (AXI, AXI-Stream, Ethernet, PCIe, LFSR, Corundum thế hệ mới). Có nhiều module trùng với `verilog-axi`/`verilog-ethernet`. **License CERN-OHL-S 2.0** (strongly reciprocal) hoặc license thương mại, khác với MIT của các repo `verilog-*`.
- [corundum/corundum](https://github.com/corundum/corundum): NIC FPGA mã nguồn mở, dùng các core Ethernet/PCIe ở trên.

### Hệ sinh thái RISC-V / SoC (chất lượng sản phẩm, verification bài bản)

- [pulp-platform](https://github.com/pulp-platform) (ETH Zürich): `axi` (crossbar, CDC, DMA), `common_cells` (FIFO, arbiter, CDC), `register_interface`, các core CV32E40P, Ariane.
- [lowRISC/opentitan](https://github.com/lowRISC/opentitan): root of trust silicon. Thư viện `prim` cùng UART, SPI, I2C, AES, HMAC được verify bằng UVM theo chuẩn công nghiệp.
- [openhwgroup](https://github.com/openhwgroup): CORE-V cores (cv32e40p, cva6), `core-v-verif`.
- [chipsalliance](https://github.com/chipsalliance): Caliptra, VeeR (SweRV), công cụ Verible, UHDM.

### Thư viện primitive / tổng hợp

- [bespoke-silicon-group/basejump_stl](https://github.com/bespoke-silicon-group/basejump_stl): "STL cho phần cứng" (FIFO, NoC, cache), đã tape-out nhiều lần.
- [aolofsson/oh](https://github.com/aolofsson/oh): các thành phần Verilog cơ bản.
- [pConst/basic_verilog](https://github.com/pConst/basic_verilog): module tiện ích thực dụng.
- [ZipCPU/wb2axip](https://github.com/ZipCPU/wb2axip): bridge AXI/Wishbone, AXI DMA; các core được formally verified.

### Kho IP lâu đời

- [OpenCores](https://opencores.org) / [freecores](https://github.com/freecores): rất nhiều IP nhưng chất lượng không đồng đều, nhiều core đã cũ. Cần kiểm tra kỹ trước khi dùng.

### IP của hãng

- [Digilent/vivado-library](https://github.com/digilent/vivado-library): IP cho board Digilent trên Vivado.
- AMD/Xilinx, Intel/Altera, Lattice: IP catalog đi kèm tool, khoá theo hãng.

### Danh sách tổng hợp

- [awesome-opensource-hardware](https://github.com/wxbbuaa2011/awesome-opensource-hardware)
- [GitHub topic: fpga-library](https://github.com/topics/fpga-library)

### Gợi ý bổ sung

Nên thêm trước: `pulp-platform/axi`, `pulp-platform/common_cells`, `ZipCPU/wb2axip` để bổ sung cho bộ AXI hiện có.
