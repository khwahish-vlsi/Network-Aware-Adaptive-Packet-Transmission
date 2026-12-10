 Network Aware Adaptive Packet Transmission for Switching Activity Reduction for Low Power VLSI

RTL-level low-power digital design project. Instead of relying solely on internal gate-level modifications such as clock gating or logic restructuring, the design reduces dynamic power by adapting 8-bit packet transmission to channel conditions represented via QoS metrics.

Overview
Dynamic power dissipation in CMOS digital circuits scales with switching activity. Conventional transmitters send packets continuously regardless of link quality, causing unnecessary data-path toggling when channel conditions degrade. This project classifies network quality (`GOOD`, `MODERATE`, `POOR`) using a QoS Analyzer and uses an Adaptive FSM Controller to gate transmission via `tx_enable`—maintaining full transmission when quality is good, throttling transmission when moderate, and holding output steady (`tx_enable = 0`) when poor. Dual toggle counters track bit-level transitions on both the adaptive and baseline transmitters to quantify switching activity reduction.

Architecture & Modules
QoS Analyzer (`qos_analyzer.v`):** Evaluates `packet_loss [7:0]` and outputs `network_state [1:0]` (`2'b00` = GOOD, `2'b01` = MODERATE, `2'b10` = POOR).
Adaptive FSM Controller (`fsm_controller.v`):** Generates `tx_enable` based on `network_state`—enabling normal transmission in GOOD, intermittent transmission in MODERATE, and suppressing transmission (`tx_enable = 0`) in POOR.
Adaptive Transmitter (`adaptive_tx.v`):** Registers `data_in [7:0]` onto `tx_out [7:0]` when `tx_enable` is asserted and holds the previous value otherwise to avoid redundant toggling.
Baseline Transmitter (`baseline_tx.v`):** Continuously registers `data_in [7:0]` on every active clock edge without network awareness as a comparison reference.
* **Toggle Counter (`toggle_counter.v`):** Tracks cumulative bit transitions between consecutive 8-bit samples using XOR comparisons and a 16-bit counter (`toggle_count [15:0]`).
Top Module (`top_module.v`):** Connects the QoS Analyzer, FSM Controller, adaptive and baseline transmitters, and both toggle counters (`toggle_adaptive` and `toggle_baseline`).
Testbench (`tb_top.v`):** Drives clock, reset, `packet_loss` test scenarios (GOOD, MODERATE, POOR), and randomized 8-bit packet data while logging toggle counts.

## Simulation Results

In a 630 ns RTL simulation (`tb_top.v`) across GOOD (`packet_loss = 2`), MODERATE (`packet_loss = 10`), and POOR (`packet_loss = 30`) scenarios:

| Network Condition | Adaptive Toggle Count | Baseline Toggle Count |
| :--- | :---: | :---: |
| Good | 1,860 | 1,860 |
| Moderate | 2,687 | 3,951 |
| Poor | 2,687 | 7,086 |

## Repository Structure

```text
network-aware-adaptive-tx/
├── README.md
├── .gitignore
├── src/
│   ├── qos_analyzer.v
│   ├── fsm_controller.v
│   ├── adaptive_tx.v
│   ├── baseline_tx.v
│   ├── toggle_counter.v
│   └── top_module.v
├── sim/
│   └── tb_top.v
├── docs/
│   └── Low_Power_VLSI_Design_Submission.pdf
└── results/
    └── waveforms/
