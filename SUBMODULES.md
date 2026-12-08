# Tổng hợp thông tin submodule

Dữ liệu lấy ngày 2026-12-09 từ GitHub API (ngôn ngữ, sao, fork, commit cuối trên nhánh mặc định) và từ việc quét mã nguồn từng submodule (testbench).

- **Ngôn ngữ**: 3 ngôn ngữ chiếm nhiều nhất theo GitHub Linguist. Các file `.do` (script ModelSim) bị GitHub nhận nhầm là "Stata" nên đã bỏ khỏi bảng.
- **Commit cuối**: commit mới nhất trên nhánh mặc định upstream.
- **Simulator**: các simulator được nhắc đến trong Makefile/script của repo.

Chú thích mức độ kiểm thử:

- 🟢 Kiểm thử bài bản: tự kiểm tra kết quả (self-checking), có CI, có random/formal hoặc UVM.
- 🟡 Có testbench tự kiểm tra nhưng đơn giản hoặc không có CI.
- 🟠 Chỉ có testbench directed đơn giản, phải xem waveform hoặc so tay.
- 🔴 Không có testbench.

## Tổng quan

| Submodule | Ngôn ngữ | ⭐ | Fork | Commit cuối | Testbench |
|---|---|---:|---:|---|---|
| `axi/verilog-axi` | Verilog 55%, Python 41% | 2190 | 550 | 2025-02-27 | 🟢 cocotb + MyHDL |
| `axis/verilog-axis` | Python 60%, Verilog 35% | 933 | 280 | 2025-02-27 | 🟢 cocotb + MyHDL |
| `cam/verilog-cam` | Verilog 60%, Python 40% | 118 | 51 | 2019-07-24 | 🟡 MyHDL |
| `dsp/verilog-dsp` | Python 64%, Verilog 36% | 198 | 42 | 2018-06-20 | 🟡 MyHDL |
| `ethernet/verilog-ethernet` | Verilog 46%, Python 33%, Tcl 14% | 3186 | 868 | 2025-02-27 | 🟢 cocotb + MyHDL |
| `flowgen/verilog-flowgen` | Python 63%, Verilog 37% | 11 | 7 | 2015-02-25 | 🟡 MyHDL |
| `ft245/verilog-ft245` | Python 69%, Verilog 31% | 29 | 15 | 2018-06-20 | 🟡 MyHDL |
| `i2c/verilog-i2c` | Verilog 59%, Python 41% | 732 | 196 | 2025-02-27 | 🟡 MyHDL |
| `lfsr/verilog-lfsr` | Python 49%, Verilog 44% | 166 | 63 | 2025-02-27 | 🟢 cocotb + MyHDL |
| `mersenne/verilog-mersenne` | Python 52%, Verilog 29%, C 18% | 32 | 12 | 2018-06-20 | 🟡 MyHDL |
| `pcie/verilog-pcie` | Verilog 46%, Python 33%, Tcl 14% | 1693 | 433 | 2024-04-26 | 🟢 cocotb + MyHDL |
| `uart/verilog-uart` | Verilog 51%, Python 23%, Makefile 20% | 596 | 159 | 2025-02-27 | 🟢 cocotb + MyHDL |
| `wishbone/verilog-wishbone` | Python 59%, Verilog 41% | 136 | 38 | 2021-06-03 | 🟡 MyHDL |
| `cocotb/cocotbext-axi` | Python 93% | 370 | 125 | 2026-08-24 | 🟢 cocotb self-test |
| `cocotb/cocotbext-eth` | Python 83% | 84 | 36 | 2026-08-28 | 🟢 cocotb self-test |
| `cocotb/cocotbext-i2c` | Python 85% | 50 | 20 | 2026-08-24 | 🟢 cocotb self-test |
| `cocotb/cocotbext-pcie` | Python 95% | 221 | 73 | 2026-08-24 | 🟢 cocotb self-test |
| `cocotb/cocotbext-uart` | Python 81% | 40 | 26 | 2026-08-24 | 🟢 cocotb self-test |
| `spi/spi-master` | VHDL 52%, Verilog 34%, SV 14% | 351 | 102 | 2022-01-31 | 🟠 SV/VHDL directed |
| `qspi/qspiflash` | Verilog 62%, C++ 31% | 106 | 26 | 2021-01-25 | 🟢 Verilator C++ + formal |
| `axi2apb/pulp-axi` | SystemVerilog 92% | 1781 | 385 | 2026-12-04 | 🟢 SV random + CI |
| `common/common_cells` | SystemVerilog 94% | 822 | 212 | 2026-09-18 | 🟢 SV + formal + CI |
| `axi2ahb/Cores-VeeR-EL2` | SystemVerilog 55%, Python 18%, C 14% | 358 | 122 | 2026-12-08 | 🟢 cocotb/pyuvm + CI |
| `ddr4/litedram` | Python 98% | 599 | 171 | 2026-11-24 | 🟢 Migen unittest + CI |
| `ddr4/UberDDR4` | Verilog 68%, SystemVerilog 13%, Python 10% | 24 | 3 | 2026-12-02 | 🟢 formal + regression với mô hình Micron |
| `ddr4/oprecomp-ddr4` | SystemVerilog 79%, Tcl 7% | 87 | 14 | 2021-02-04 | 🟡 SV tb + MIG PHY + mô hình DRAM |
| `ddr4/OpenDRAM` | SystemVerilog 97% | 26 | 3 | 2026-10-14 | 🟡 SV tb chạy memory trace + AXI VIP |
| `arm/amber` | Verilog 66%, Assembly 18%, C 13% | 19 | 8 | 2013-05-20 | 🟡 Verilog + chương trình test |
| `riscv/serv` | Verilog 79%, Tcl 5% | 1938 | 274 | 2026-08-25 | 🟢 Verilator + RISCOF + CI |
| `riscv/ibex` | SystemVerilog 73%, Python 11%, C++ 7% | 2214 | 854 | 2026-12-02 | 🟢 UVM + riscv-dv + cosim |
| `riscv/cv32e40p` | SystemVerilog 84%, C 4% | 1336 | 563 | 2026-10-13 | 🟢 example_tb + formal (UVM nằm ở core-v-verif) |
| `riscv/cva6` | Assembly 55%, SystemVerilog 22%, Python 9% | 3242 | 1079 | 2026-12-07 | 🟢 UVM (core-v-verif) + riscv-dv + cosim |
| `pcie/litepcie` | Python 94%, C 6% | 764 | 186 | 2026-11-24 | 🟢 Migen unittest + CI |
| `dma/iDMA` | SystemVerilog 67%, Python 9% | 263 | 65 | 2026-10-06 | 🟢 SV + golden model + CI |
| `h264/nova` | Verilog 100% | 16 | 9 | 2009-02-10 | 🟠 Verilog đọc bitstream |
| `sha256/sha256` | Verilog 87%, Python 10% | 399 | 111 | 2026-12-01 | 🟢 Verilog self-checking + CI |
| `jpeg/core_jpeg` | Verilog 86%, C++ 14% | 285 | 53 | 2020-10-26 | 🔴 chỉ có C model |
| `jpeg/jpegencode` | Verilog 100% | 86 | 35 | 2022-10-31 | 🟠 Verilog + ModelSim |
| `eeprom/i2c-eeprom` | Verilog 100% | 28 | 5 | 2016-03-09 | 🟠 Verilog directed |
| `vga/display_controller` | Verilog 83%, Tcl 10%, Python 7% | 272 | 34 | 2026-01-28 | 🟡 Verilog unit tb |
| `timer/apb_adv_timer` | SystemVerilog 100% | 2 | 9 | 2021-02-03 | 🔴 không có |
| `timer/apb_timer` | SystemVerilog 100% | 14 | 25 | 2025-10-30 | 🔴 không có |
| `gpio/apb_gpio` | SystemVerilog 100% | 7 | 20 | 2021-05-10 | 🔴 không có |
| `debug/riscv-dbg` | SystemVerilog 67%, C 17% | 331 | 106 | 2026-09-15 | 🟢 SV + JTAG/OpenOCD + CI |
| `irq/rv_plic` | SystemVerilog 95%, Python 5% | 10 | 18 | 2022-02-09 | 🔴 không có |
| `sdcard/sdspi` | Verilog 85%, C 9%, C++ 3% | 429 | 73 | 2026-11-13 | 🟢 Verilator C++ + formal |
| `can/can` | Verilog 96% | 43 | 18 | 2006-04-25 | 🟠 Verilog directed |
| `mipi/mipi-csi-2` | SystemVerilog 95%, Python 4% | 80 | 20 | 2020-06-22 | 🟠 SV + ModelSim |
| `isp/mini-isp` | SystemVerilog 39%, Python 32%, Tcl 23% | 158 | 32 | 2026-11-30 | 🟢 cocotb/pytest từng khối + CI |
| `aes/aes` | Verilog 66%, Python 32% | 476 | 155 | 2026-12-01 | 🟢 Verilog self-checking + CI |
| `trng/trng` | Verilog 82%, Python 17% | 86 | 21 | 2020-10-08 | 🟡 Verilog self-checking |
| `cordic/cordic` | C++ 60%, Verilog 21%, C 12% | 130 | 27 | 2024-11-12 | 🟡 Verilator C++ |
| `gpu/vortex` | C++ 29%, Verilog 27%, SV 15% | 2473 | 608 | 2026-12-08 | 🟢 Verilator + simx + regression + CI |
| `dpu/nvdla-hw` | Verilog 90%, C++ 6%, C 4% | 2224 | 662 | 2018-04-19 | 🟢 trace-based + cmodel |
| `dpu/sauria` | SystemVerilog 70%, Python 23% | 127 | 27 | 2026-11-25 | 🟢 Verilator/VCS + stimuli Python + CI |
| `arith/cvfpu` | SystemVerilog 90%, Python 10% | 661 | 188 | 2026-12-08 | 🔴 không có trong repo |
| `arith/fpu` | Verilog 76%, Python 23% | 769 | 157 | 2021-12-04 | 🟡 Verilog + vector ngẫu nhiên so với C |
| `arith/verilog_fixed_point_math_library` | Verilog 100% | 149 | 44 | 2014-05-26 | 🟠 Verilog directed |
| `rsa/modexpng` | Verilog (không có trên GitHub) | – | – | 2020-03-25 | 🟡 Verilog với vector cố định |

> `rsa/modexpng` lấy từ `git.cryptech.is`, nên không có số sao và fork. Ngày commit lấy từ git log.
>
> `dpu/nvdla-hw`: nhánh mặc định trên GitHub là `nvdlav1` (commit cuối 2018). Nhánh `master` (nv_full v2) và `nv_small` có commit muộn hơn nhưng cũng đã ngừng phát triển.
>
> `riscv/cva6`: Assembly chiếm 55% là do bộ test ISA, không phải phần RTL.

## Kiến trúc testbench chi tiết

### alexforencich `verilog-*`

Có hai thế hệ testbench song song:

1. **MyHDL (cũ)**, nằm ở `tb/test_*.py` kèm `tb/test_*.v`. Python MyHDL chạy co-simulation với Icarus Verilog qua VPI (`myhdl.vpi`). Wrapper Verilog nối DUT với MyHDL. Các mô hình bus (axi.py, axis.py, eth_ep.py, i2c.py...) nằm ngay trong `tb/`. Có tự kiểm tra bằng `assert`.
2. **cocotb (mới)**, nằm ở `tb/<module>/test_<module>.py` kèm `Makefile`. Dùng các mô hình bus trong `cocotbext-*` (AxiMaster, AxiStreamSource/Sink, EthMac...). Test được tham số hoá bằng `pytest` (`cocotb-test`), quét nhiều tham số RTL như độ rộng bus và độ sâu FIFO. Chạy trên Icarus hoặc Verilator, có CI GitHub Actions.

Phân loại theo thế hệ:

- **Cả hai thế hệ:** `axi`, `axis`, `ethernet`, `pcie`, `lfsr`, `uart`. Riêng `verilog-pcie` có cocotb kèm mô hình PCIe root complex (`cocotbext-pcie`) và testbench cho từng example design.
- **Chỉ có MyHDL:** `cam`, `dsp`, `flowgen`, `ft245`, `i2c`, `mersenne`, `wishbone`. MyHDL hiện ít được bảo trì, nên cần một môi trường Python cũ hơn mới chạy được.

### `cocotbext-*`

- Đây là thư viện mô hình kiểm thử, không phải RTL.
- Thư mục `tests/` chứa các test cocotb chạy với một DUT Verilog nhỏ (ví dụ AXI RAM giả lập), dùng pytest + cocotb-test để kiểm tra chính các mô hình.
- Chạy trên Icarus hoặc Verilator, có CI.

### Bus và interconnect

- **`axi2apb/pulp-axi`**:
  - Mỗi module có một testbench SystemVerilog riêng (`test/tb_axi_*.sv`).
  - Package `axi_test` cung cấp driver và master/slave **ngẫu nhiên có ràng buộc** (`axi_rand_master`, `axi_rand_slave`), kèm monitor và scoreboard so sánh với mô hình tham chiếu.
  - Chạy chủ yếu trên Questa (`vsim`), một số trên Verilator, có CI GitHub và GitLab.
  - Quản lý file bằng Bender.
- **`common/common_cells`**:
  - Testbench SystemVerilog cho từng cell (FIFO, arbiter, CDC, LFSR...) trong `test/`.
  - Có thêm 8 kịch bản formal SymbiYosys (`formal/`).
  - Chạy trên Questa hoặc VCS, có CI.
- **`dma/iDMA`**:
  - Testbench SystemVerilog `test/idma_test.sv` dùng driver AXI và AXI-Stream từ `pulp-axi`.
  - Có **golden model** viết bằng C qua DPI (`idma_*_dpi.c`) để so dữ liệu được truyền.
  - Có job file sinh tự động để tạo nhiều mẫu truyền.
  - Chạy trên Verilator và Questa, CI rất dày (15 workflow).
- **`axi2ahb/Cores-VeeR-EL2`**:
  - `verification/` chứa test **cocotb + pyuvm** (UVM viết bằng Python) cho từng khối, gồm cả bridge AXI↔AHB, PIC, DMA và debug.
  - `testbench/` là testbench SystemVerilog chạy chương trình RISC-V (assembly/C), dùng riscv-dv và RISCOF.
  - Chạy chủ yếu trên Verilator (có VCS/Xcelium), có 25 workflow CI kèm dashboard coverage.

### Bộ nhớ, PCIe (LiteX)

- **`ddr4/litedram`** và **`pcie/litepcie`**:
  - `test/` là các test `unittest` Python chạy mô phỏng mức Migen (`run_simulation`). Ở đây không có RTL Verilog tĩnh; mô hình DRAM (`litedram.phy.model`) và PCIe được viết bằng Python.
  - `bench/` là thiết kế mẫu chạy trên LiteX sim (Verilator) hoặc board thật.
  - Có CI.

### DDR4 (Verilog/SV)

- **`ddr4/UberDDR4`**:
  - `testbench/ddr4_sim_top.sv` nối controller + PHY với **mô hình DDR4 của Micron**. Mô hình này không đi kèm repo: phải tải bằng `setup_micron_model.sh` và tuân theo license của Micron.
  - Chạy trên Vivado xsim. `regression_test.sh` gồm ma trận 26 cấu hình (độ trễ fly-by, cách ánh xạ địa chỉ, PHY native/component) để kiểm tra FSM calibration.
  - `formal/` dùng SymbiYosys (`ddr4_singleconfig.sby`, `ddr4_multiconfig.sby`) kèm property Wishbone slave để kiểm tra timing lệnh của controller.
  - Có BIST trên phần cứng.
- **`ddr4/oprecomp-ddr4`**:
  - `validation/tb_ddr4_mem_ch_top` là testbench toàn kênh: traffic generator → AXI → controller → Xilinx PHY → mô hình DRAM.
  - `validation/tb_ddr4_ch_ctrl` là testbench tổng hợp được, chạy trên FPGA.
  - Cần Vivado và ModelSim 2019.1 để sinh IP PHY và thư viện mô phỏng.
- **`ddr4/OpenDRAM`**:
  - Môi trường mô phỏng trong Vivado dùng **AMD AXI VIP** phát lại memory trace (`benchmarks/`) vào controller + MIG PHY.
  - Log kết quả lưu ở `results/` để so hiệu năng giữa các phiên bản scheduler.

### CPU core

- **`riscv/ibex`**:
  - `dv/uvm/core_ibex` là môi trường **UVM** đầy đủ: lệnh ngẫu nhiên từ **riscv-dv**, chạy so sánh từng lệnh (**co-simulation**) với mô hình Spike, kèm coverage và functional coverage.
  - Có thêm testbench UVM riêng cho ICache và CS registers.
  - `dv/formal` dùng formal để kiểm tra theo đặc tả ISA.
  - `examples/simple_system` là hệ thống chạy được trên Verilator.
  - Chạy được trên VCS, Xcelium và Questa.
- **`riscv/cva6`**:
  - `verif/` dùng hạ tầng **core-v-verif** của OpenHW: UVM kèm riscv-dv, co-simulation với Spike, regression ISA và compliance, kèm verification plan.
  - `corev_apu/tb` là testbench SoC (SystemVerilog) chạy phần mềm.
  - Chạy trên Verilator, VCS và Questa.
  - Lưu ý: `verif/core-v-verif` là submodule lồng, chưa được tải.
- **`riscv/cv32e40p`**:
  - Môi trường UVM chính nằm ở repo riêng **openhwgroup/core-v-verif**, không có trong repo này.
  - Repo có `example_tb/core`: testbench SystemVerilog chạy chương trình C/assembly và kiểm tra qua bộ nhớ hoặc stdout.
  - Có SVA (`sva/`), formal (`scripts/formal`, `riscv_isa_formal`) và kiểm tra tương đương (SLEC).
- **`riscv/serv`**:
  - `bench/servant_tb.v` kèm `servant_tb.cpp` chạy SoC mẫu trên Verilator (có bản Icarus).
  - `verif/` chạy **RISCOF** compliance so với mô hình Sail.
  - Quản lý bằng FuseSoC, có CI.
- **`arm/amber`**:
  - `hw/vlog/tb/tb.v` là testbench hệ thống chạy các chương trình test assembly/C (`hw/tests`) qua bộ nhớ giả lập.
  - Báo pass/fail qua thanh ghi test.
  - Dùng ModelSim hoặc Icarus, không có CI.
- **`debug/riscv-dbg`**:
  - `tb/` là testbench SystemVerilog có core RISC-V (RI5CY, tiền thân của CV32E40P) và debug module.
  - JTAG nối qua **DPI remote_bitbang**, nên OpenOCD và GDB thật có thể kết nối vào mô phỏng.
  - Chạy trên Verilator và Questa, có CI.

### Lưu trữ, giao tiếp

- **`qspi/qspiflash`** và **`sdcard/sdspi`** (ZipCPU) dùng cùng phong cách:
  - `bench/cpp` là testbench **Verilator C++** với mô hình thiết bị bằng C++: flash QSPI cho `qspiflash`, thẻ SD/eMMC cho `sdspi`.
  - `bench/formal` dùng **SymbiYosys**, gồm property cho Wishbone và cho giao thức.
  - `sdspi` có thêm `bench/testscript`, chạy test bằng phần mềm trên CPU mô phỏng.
- **`spi/spi-master`**: testbench directed `Verilog/sim/*_TB.sv` và `VHDL/sim/*_TB.vhd`, gửi vài byte rồi xem waveform. Không tự kiểm tra, không có CI.
- **`can/can`**: `bench/verilog/can_testbench.v` mô phỏng hai node CAN trên cùng bus, chạy chuỗi task directed (gửi/nhận frame, lỗi, arbitration). Phải kiểm tra qua log.
- **`eeprom/i2c-eeprom`**: `testbench.v` directed đơn giản.
- **`isp/mini-isp`**:
  - Mỗi khối RTL có một test **cocotb** riêng (`python/tb/test_*.py`: demosaic, ccm, gamma, linebuffer, skidbuffer...), cộng `test_isp.py` chạy toàn pipeline. Dùng `cocotbext-axi` cho AXI-Stream/AXI-Lite.
  - Kết quả RTL được so với model Python (`python/isp.py`), chạy qua pytest.
  - `python/test/` test riêng phần model Python. Có CI (`cicd.yml`) chạy trong Docker.
- **`mipi/mipi-csi-2`**: `test/camera_tb.sv` và `d_phy_receiver_tb.sv` phát packet CSI-2 giả lập vào bộ thu. Chạy bằng ModelSim, không có CI.

### Video, codec

- **`vga/display_controller`**: testbench Verilog từng khối trong `rtl/test/` (timing, TMDS encoder, async reset). Có file kết quả TMDS từ mô hình Python (`model/`) để so.
- **`jpeg/core_jpeg`**: **không có testbench RTL** trong repo. Chỉ có C model (`c_model/`) làm tham chiếu.
- **`jpeg/jpegencode`**: `jpeg_top_TB.v` đưa ảnh vào encoder, kèm script ModelSim `.do`. CI chỉ lint bằng Verilator.
- **`h264/nova`**: `src/nova_tb.v` đọc bitstream H.264 (`test/`, chuyển đổi bằng `bin2hex.pl`) rồi ghi khung ảnh ra file để so với decoder tham chiếu. Không tự động.

### Mã hoá

- **`sha256/sha256`**, **`aes/aes`**, **`trng/trng`** (secworks):
  - Mỗi module có một testbench Verilog **self-checking** riêng (`src/tb/tb_*.v`): chạy vector chuẩn NIST, đếm lỗi và in kết quả.
  - `src/model/` chứa mô hình Python tham chiếu.
  - `toolruns/Makefile` dùng Icarus, có lint Verilator.
  - `sha256` và `aes` có CI (9 workflow), `trng` không có.
- **`rsa/modexpng`**: `bench/tb_core_full_512.v` và `tb_core_full_1024.v` chạy phép lũy thừa modulo (có CRT) với vector test cố định nhúng sẵn trong testbench, rồi so kết quả. `tb_mmm_dual_x8.v` test riêng khối nhân Montgomery. Không có CI.

### GPU, DPU

- **`gpu/vortex`**:
  - `sim/simx` là simulator C++ chính xác theo chu kỳ.
  - `sim/rtlsim` chạy RTL trên **Verilator**. Có thêm `xrtsim` và `opaesim` để mô phỏng nền FPGA Xilinx/Intel.
  - `tests/` chứa regression bằng chương trình thật (kernel, OpenCL, unittest, riscv-isa), so với output mong đợi trên các driver khác nhau.
  - Có 6 workflow CI.
- **`dpu/nvdla-hw`**:
  - Verification **dựa trên trace**: `verif/traces` chứa chuỗi truy cập thanh ghi và bộ nhớ cho từng layer.
  - Testbench (`verif/sim`, VCS hoặc Verilator) phát lại trace rồi so kết quả bộ nhớ với golden output từ **cmodel** C++ (`cmod/`).
  - `verif/synth_tb` là testbench tổng hợp được để chạy trên FPGA.
  - Phải build qua `tools/bin/tmake` trước.

- **`dpu/sauria`**:
  - Script Python (`test/stimuli`) sinh stimuli và golden output cho các phép convolution/GEMM.
  - `test/tb/tb_sauria_subsystem.sv` nạp stimuli, chạy accelerator rồi so kết quả. Chạy được trên **Verilator 4.224** (`test/verilator`, khuyên dùng đúng bản này) hoặc VCS/Questa (`test/vcs`).
  - Có CI GitLab (`.gitlab-ci.yml`, `test/ci`). Cần tải submodule lồng trước khi chạy.

### Số học

- **`arith/cvfpu`**: **không có testbench trong repo**. `tb/flexfloat` là submodule lồng chứa mô hình tham chiếu và chưa được tải. FPU được kiểm thử gián tiếp qua các core dùng nó (CVA6, Snitch).
- **`arith/fpu`**: mỗi khối (adder, multiplier, divider...) có testbench Verilog kèm `run_test.py`. Script sinh vector ngẫu nhiên, chạy Icarus, rồi so với kết quả C (`c_test/`) tính bằng FPU của máy. Không có CI.
- **`arith/verilog_fixed_point_math_library`**: các file `Test*.v` directed, tự xem kết quả. Có file Excel đối chiếu.
- **`cordic/cordic`**: `bench/cpp/cordic_tb.cpp` là testbench Verilator C++, so với `sin`/`cos` double rồi thống kê sai số (trung bình, cực đại) để đối chiếu với ước lượng của bộ sinh.

### Không có testbench

`timer/apb_adv_timer`, `timer/apb_timer`, `gpio/apb_gpio`, `irq/rv_plic`, `jpeg/core_jpeg`, `arith/cvfpu`.

Các IP PULP được kiểm thử ở mức SoC (PULPissimo) chứ không có testbench riêng. Nên tự viết testbench cocotb trước khi dùng.
