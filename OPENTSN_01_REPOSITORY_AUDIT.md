# OpenTSN repository audit — contents and file-by-file explanation

**Audited:** 16 December 2026  
**Repository:** `ankiiiii1/openTSN`  
**Source revision:** `54524b224093008ca91e9476d12467e48ab18e5e`  
**Purpose:** assess the supplied implementation as a starting point for a modular, reusable Verilog TSN IP core.

## Reading guide

1. **This file:** repository contents, every Verilog file, software/platform dependencies, and a complete tracked-file inventory.
2. [Architecture and flowcharts](OPENTSN_02_ARCHITECTURE.md): actual instantiated hierarchies, packet/descriptor/control paths, and system boundaries.
3. [Reuse, modifications, and gaps](OPENTSN_03_REUSE_AND_GAPS.md): project suitability, standards mapping, defects, integration plan, and validation requirements.

The central finding is that this is a **FAST/OpenBox-S4 experimental network environment**, not a packaged, MAC-independent TSN IP. Its strongest assets are understandable cyclic scheduling, packet/descriptor separation, an eight-stream traffic generator, and telemetry examples. Those assets need substantial engineering and rights clarification before product reuse.

## 1. Scope, evidence, and limitations

### 1.1 Verified inventory

Counts below refer to the original tracked tree at the revision above, excluding these three new reports. A source line is counted with Python `bytes.splitlines()`; comments and blank lines are included.

| Material | Physical files | Source lines / interpretation |
|---|---:|---|
| Ring switch loose Verilog | 30 | 6,838 lines |
| Star/non-ring switch loose Verilog | 29 | 8,169 lines |
| NIC/tester loose Verilog | 15 | 3,782 lines |
| **All loose Verilog** | **74** | **18,789 lines** |
| Additional Verilog inside ZIPs | 15 | 5,902 lines: five interface stubs, two board tops, eight generic FAST modules |
| **Verilog files including ZIP entries** | **89** | **24,691 lines; not 89 distinct module names** |
| Original tracked files, all types | 461 | Every tracked path appears in §9 |
| Loose C / C++ / headers | 44 / 9 / 64 | Includes third-party libraries and generated Qt sources |
| Loose PDF / ZIP / RAR files | 10 / 7 / 1 | Two further PDFs and one nested ZIP are inside the MAC-platform ZIP |

`环形` means **ring**; `星形` means **star**. The latter implementation is intended for acyclic non-ring topologies, not just a geometrical star. It is not a loop-preventing general Ethernet bridge: the switch design manual, p.4, explicitly warns against loops in the non-ring arrangement.

### 1.2 How conclusions were obtained

- Enumerated tracked files and archive members, read all 74 loose and 15 archived Verilog files, and traced actual named-port instances rather than inferring architecture from filenames.
- Compared ring/star code with comment-aware text normalization. Identical names do **not** imply interchangeable interfaces. Even `addr_mgmt`, `pke`, `pfw`, `ibm`, and `data_cache` differ between variants.
- Extracted text from the ten loose PDFs and two archived PDFs with `pypdf`; checked design descriptions against RTL. PDF illustrations/screenshots are not independent performance evidence.
- Reviewed the custom controller/scheduler/configuration/telemetry sources and build recipes; classified bundled FAST, JSON, plotting, generated, binary, and platform files separately.
- Ran source-only Slang elaboration checks and Yosys Verilog frontend/hierarchy checks separately for ring, star, and NIC. Ran one small sequential SAT trace on `qs`; performed C syntax-only checks. Results and reproducible commands are in report 3, §4.

**Limits:** no Vivado implementation, place-and-route, FPGA execution, full-network simulation, conformance test suite, or independent measurement was performed. Vendor `.edf` files are opaque Xilinx-format data beginning `XlxV18EB`, not readable EDIF source; their internal logic and cell contents were not established. The TF-card RAR was inventoried, not unpacked and audited as an operating-system distribution. Binaries were identified by file signatures/ELF headers, not executed or reverse-engineered. Large third-party/generated files are explained by role, not represented as newly security-certified code.

The pre-existing `RTL_ARCHITECTURE_GUIDE.md` and `FLOW_BLOCK_DIAGRAMS.md` remain useful orientation material, but their counts and some standards/architecture labels are not primary evidence. In particular, this tree has **30 ring files and 15 NIC files**, not 31 and 16.

### 1.3 Source-reference notation

Line references always refer to the **original file**, not a comment-stripped copy. Prefixes used in this report and the other two reports:

| Prefix | Repository path |
|---|---|
| `R/` | `src/硬件代码/tsn_switch/um_code/环形/` |
| `S/` | `src/硬件代码/tsn_switch/um_code/星形/` |
| `N/` | `src/硬件代码/tsn_nic/um_code/` |
| `T/` | `src/软件代码/TSNLight/` |
| `G/` | `src/软件代码/tsn_insight/tsn_kd/` |
| `U/` | member `um_2.0/` inside `sys/fast/fast_um/um_2.0.zip` |
| `OS/<variant>/` | members of `sys/fast/fast_os/FPGA_OS_<variant>.zip` |

For example, `R/qs.v:73–95` is an exact source location under the ring directory. All loose RTL entries below also link to their full repository path.

## 2. What the system actually implements

### 2.1 Major components

| Component | Implemented purpose | Important boundary |
|---|---|---|
| Ring switch | Aggregate ingress; custom PTP-like synchronization; management beacons; PCP classification; ring forwarding; one buffered/scheduled path serving ports 0/1; direct local delivery to port 2; early mirror to port 3 | Only the 0/1 path goes through EOS. Port-2 delivery and port-3 mirroring bypass that scheduling path |
| Star switch | Aggregate ingress; same synchronization family; 12-entry configured destination-MAC lookup; broadcast/multicast replication; **four independent** buffer/scheduler paths; optional tap use of port 3 | Not a shared single scheduler for all four ports; not a dynamically learning bridge |
| NIC/tester | Control on port 0, eight template-generated streams on port 1, receive statistics on port 2, sampled encapsulated receive traffic on port 3 | It does not accept arbitrary application payloads into eight real transmit queues; its local timestamp is not the switch PTP clock |
| FPGA OS | Board I/O, MAC-facing handling, metadata insertion/removal, output buffering, management/CPU support depending on variant, timestamp handling described in manuals | Supplied as an interface stub plus opaque implementation netlist, not portable MAC RTL |
| TSNLight / CNC / NA | Static configuration, resource bookkeeping, report collection, JSON/TCP telemetry | Automatic TS-flow programming is incomplete; `config_tsn_uni_flow()` is a stub |
| Insight | Qt display of topology, timing reports, queue/counter/resource/flow data | Displayed synchronization differences are not independently calibrated absolute clock-accuracy measurements |
| Generic FAST UM | Parser/key/match/action/output pipeline supplied separately in a ZIP | A different reference design, **not** an extra stage of the TSN switch |

### 2.2 Packet interface: the key to understanding the RTL

The UM processes a proprietary **134-bit FAST beat**, not a bare GMII or AXI-Stream Ethernet frame. The platform manual `FPGA_OS_1in_4out使用文档.pdf`, pp.5–9, and `N/PHE.v:219–244` establish:

```text
[133:132]  beat marker: 01 first, 11 middle, 10 final
[131:128]  number of invalid low-order bytes on final beat, 0 means all 16 valid
[127:0]    16 data bytes

beat 0: Metadata0 (16 bytes)
beat 1: Metadata1 (16 bytes)
beat 2 onward: Ethernet frame, starting at destination MAC
```

`*_data_wr` qualifies a beat. `*_valid` and `*_valid_wr` carry **packet-completion validity**, normally at the final beat; they are not conventional per-beat `tvalid`. A `ready`/almost-full check generally admits a whole packet, after which many FSMs assume contiguous beats and have no per-beat downstream backpressure. This difference must survive any adapter design.

Metadata0 includes input port `[125:120]`, output field `[117:112]`, priority `[111:109]`, discard `[108]`, total FAST length `[107:96]`, source/destination module IDs `[95:88]`/`[87:80]`, and a 48-bit timestamp `[47:0]`. **Output semantics differ:** the ring switch rewrites a numeric output 0/1/2; the star switch uses a bitmap action for replication. Do not apply the generic-platform bitmap description blindly to the ring UM.

The switch's separate 24-bit TS descriptor is built in `pac` and completed in `ibm`:

```text
[23:21] class: 3 = TS; 2 = PTP/control; 1 = reserved-rate; 0 = best effort
[20:9]  original FAST length (12 bits, including the 32-byte FAST header)
[8]     ring output selector; retained but unnecessary in each star egress path
[7:0]   packet-buffer ID, inserted by IBM
```

`qs` reduces this to 9-bit descriptors for Q0/Q1/Q3 and 20-bit descriptors for Q2. Q2 stores an 11-bit chargeable length: zero for PTP/control or FAST length minus 32 for reserved-rate traffic. The retained buffer ID is not a wire-level TSN stream identifier.

### 2.3 Scheduling and synchronization in plain terms

- VLAN PCP 6/7 maps to class 3; 3/4/5 to class 1; 0/1/2 and ordinary untagged traffic to class 0. **Untagged** EtherType `0x88F7` maps to class 2. This is a fixed classifier, not arbitrary per-stream admission (`R/pke.v:112–145`). A VLAN-tagged PTP frame is not equivalently recognized by this parser.
- TS descriptors arriving while slot flag is 0 enter Q0; while it is 1 they enter Q1. Eligibility is the opposite: drain Q1 during flag 0 and Q0 during flag 1. Thus packets normally wait for the next slot. Q2 then Q3 have lower strict priority (`R/qs.v:73–95`, `R/gc.v:146–171`, `R/ts.v:65–75`). This is a **simplified CQF mechanism**, not an eight-gate switch TAS.
- The switch token bucket consumes bytes from Q2; insufficient tokens cause a later packet discard, not retention until enough tokens arrive. It is aggregate reserved-class policing, not demonstrated IEEE credit-based shaping or per-stream PSFP (`R/gc.v:70–113`, `R/ebm.v:81–122`).
- The switch timebase is `{milliseconds[30:0], ticks[16:0]}`, with 125,000 eight-nanosecond ticks per millisecond. The exchange is a fixed-role, custom four-timestamp design using `0x88F7` and message patterns `0x0101`, `0x0301`, `0x0401`; no full 802.1AS state-machine/profile implementation was established (`R/CYC_SYNC.v`, `R/TX_PROC.v:239–315`).
- The NIC has a **different** timebase: a local 48-bit tick counter. Its RAM holds 32 × 128 bits = **512 slots × 8 gate bits**, with an equal configurable duration per slot. It gates traffic-generation requests, not stored user packets (`N/LCM.v:170–245`, `N/GCM.v:130–160`). The NIC operation manual p.8 says a 32-slot GUI cycle, whereas the RTL storage/sequencer is 512 slots; the binary-only GUI's exact programming behavior was not established.

## 3. Loose switch Verilog — every physical file

Each ring entry explains its implemented function, how it fits, and limits that matter for reuse. The star subsection then accounts for **every star file** and its actual differences. Common blocks are not counted twice as distinct inventions. All modules use the top-level clock and active-low reset unless noted; the token arithmetic also uses the falling clock edge.

### 3.1 Ring switch: 30 files

<a id="r-um"></a>

#### `R/um.v` — 368 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/um.v) · Key lines: **125–364**.

- **Implementation:** Instantiates PTP, LCM, ring-only ping instrumentation, ESW, IBM, packet cache, EOS, EBM, and the intended GOE. Carries one aggregate ingress and four outputs; only outputs 0/1 have occupancy inputs. Connects 24-bit descriptors and buffer IDs separately from packet data.
- **System connection:** This is the ring user-module integration boundary. ESW drives ports 2/3 directly; buffered packets return through EBM to GOE for ports 0/1.
- **Important limits / audit observations:** The GOE instance at line 342 is written `goe (` without an instance name: Yosys rejects it and Slang flags it at elaboration. `local_mac_addr` is declared and connected to PFW but never driven (and PFW does not use it). Four LCM GOE-counter inputs are explicitly left open at lines 194–197; those report fields are not real connected counters.

<a id="r-ptp"></a>

#### `R/PTP.v` — 174 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/PTP.v) · Key lines: **91–171**.

- **Implementation:** DMUX diverts or duplicates selected synchronization packets; PTP_1588 consumes them and generates response/sync packets; MUX merges generated packets with bypass traffic. Exports precision_time, device_id, and the external timestamp-counter correction interface.
- **System connection:** An ingress-side synchronization wrapper, preceding LCM. Non-synchronization traffic still traverses its bypass buffering/merge path.
- **Important limits / audit observations:** Do not confuse its name with proof of IEEE 1588 or 802.1AS interoperability. Backpressure is packet-oriented and depends on data/valid FIFOs. The connection `.outtx_ready(~outtx_ready)` intentionally converts an almost-full signal to ready; it is not a combinational self-loop.

<a id="r-dmux"></a>

#### `R/DMUX.v` — 274 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/DMUX.v) · Key lines: **27–34; 90–157; 174–252**.

- **Implementation:** Holds the first two FAST metadata beats, inspects EtherType and destination MAC on the Ethernet beat, then selects RX-only, bypass-only, both, or discard. Role bits control local participation and broadcast handling; a local ping_count provides debug counting.
- **System connection:** Separates synchronization reception from ordinary switching while allowing appropriate broadcast synchronization to propagate.
- **Important limits / audit observations:** Recognition is fixed to particular untagged packet layouts, local MAC, all-ones broadcast, and message patterns. Many transfer states assume continuous input once admitted; final validity is synthesized from the end marker rather than robustly preserving every input error condition.

<a id="r-mux"></a>

#### `R/MUX.v` — 254 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/MUX.v) · Key lines: **70–89; 96–203; 206–252**.

- **Implementation:** Uses separate 134-bit data FIFOs and one-bit completion FIFOs for locally generated TX and bypass packets. Waits for a completed packet and downstream admission, then drains it atomically. Gives TX traffic priority when both packet-valid FIFOs are nonempty.
- **System connection:** Recombines PTP-generated packets and bypass traffic into the single LCM input.
- **Important limits / audit observations:** Requires mux_fifo_w134_d256 and mux_fifo_w1_d64. FIFO read mode/latency is part of correctness. Occupancy bit 8 is used as an almost-full proxy; there is no arbitrary per-beat stall in a packet.

<a id="r-ptp_1588"></a>

#### `R/PTP_1588.v` — 205 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/PTP_1588.v) · Key lines: **66–203**.

- **Implementation:** Wires Manage_CTRL, PTP_CTRL, CYC_SYNC, RX_PROC, and TX_PROC. Routes received message types, keys, four timestamps, timer correction, configuration, and outgoing synchronization requests.
- **System connection:** The internal synchronization subsystem. Assigns precision_time directly from the timer, and device_id from management registers.
- **Important limits / audit observations:** A composition module, not an independent standardized PTP stack. It depends on matching FAST/platform timestamp conventions and the fixed parser/formatter below it.

<a id="r-manage_ctrl"></a>

#### `R/Manage_CTRL.v` — 134 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/Manage_CTRL.v) · Key lines: **35–51; 59–124**.

- **Implementation:** Synchronizes the active-low configuration chip-select, latches the local-bus address, performs write/read operations, and completes an active-low acknowledgement handshake. A write to word 0 sets the low byte of device MAC/ID and starts synchronization: ID 0 selects master, nonzero selects slave. Reads expose role, MAC, offset, correction time, RTT, and sync_cnt.
- **System connection:** Software deviceID initialization and register readback for the PTP subsystem; uses sync_sig.
- **Important limits / audit observations:** The other 40 MAC bits are fixed on reset to the prefix 00:06:06:00:00. sync_cnt resets to 12,500 but is not used by the actual cycle-generation logic. Synchronizing CS alone assumes address/data remain stable through the handshake; this is not a complete asynchronous bus bridge.

<a id="r-ptp_ctrl"></a>

#### `R/PTP_CTRL.v` — 205 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/PTP_CTRL.v) · Key lines: **77–112; 115–200**.

- **Implementation:** A fixed-role protocol FSM. Master mode responds to receive type 3; slave mode waits for type 1, requests type 3 transmission, then waits for type 4 before pulsing status_ok. Unexpected types can close the exchange and set error. Debug registers count request/response triggers.
- **System connection:** Controls when RX/TX events form a complete four-timestamp exchange for CYC_SYNC.
- **Important limits / audit observations:** No Announce, best-master selection, peer-delay service, general timeout/retry machinery, or gPTP port-role state machines were established. Legacy port declarations follow procedural use, which Slang rejects under its default ordering rules.

<a id="r-cyc_sync"></a>

#### `R/CYC_SYNC.v` — 302 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/CYC_SYNC.v) · Key lines: **93–112; 123–180; 203–297**.

- **Implementation:** Maintains millisecond/tick counters and a registered 48-bit timer. Sends master synchronization at counter value 512; a separate counter rolls at 124,999. Captures t1–t4; calculates the sign and half of (t2+t3−t1−t4), then steps the clock via temp_cnt. cyc_init is stretched to update platform counters.
- **System connection:** Provides the switch shared timescale used by LCM slot selection, beacon timestamps, and the platform correction interface.
- **Important limits / audit observations:** This is clock stepping, not a demonstrated syntonizing servo. sync_cnt is an unused input. send_test_pkt is always zero. send_sync_cnt is assigned by two always blocks (including a reset in the second): clean up multiple ownership. Mixed-radix borrow/carry, clock steps at slot boundaries, overflow, and hard-coded correction constants need tests.

<a id="r-rx_proc"></a>

#### `R/RX_PROC.v` — 313 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/RX_PROC.v) · Key lines: **127–143; 177–269; 288–311**.

- **Implementation:** Buffers PTP-path data and packet-valid flags. Reads two metadata beats and the fixed Ethernet/PTP positions; extracts source MAC/input-port key, message type, received timestamps, and correction/residence terms. Produces t1, t4, t2-record events, and a t4 response payload using the local mixed-radix timer.
- **System connection:** Converts the custom packet format into events consumed by PTP_CTRL, CYC_SYNC, and TX_PROC.
- **Important limits / audit observations:** Requires the two mux FIFOs and their exact latency. The output ptp_recv_type is declared 5 bits here but wired as 4 bits in PTP_1588 (a verified width mismatch). This parser is not a variable-length, VLAN-aware, standard-profile PTP implementation.

<a id="r-tx_proc"></a>

#### `R/TX_PROC.v` — 426 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/TX_PROC.v) · Key lines: **109–203; 213–315; 325–425**.

- **Implementation:** Queues sync/request/response/test events, keys, and received t4 values. Emits two FAST metadata beats and a fixed 60-byte custom synchronization frame with EtherType 0x88F7. Records t3 for delay-request transmission; calculates a debug RTT with a hard-coded compensation term.
- **System connection:** Injects locally generated synchronization traffic back through MUX. Uses fifo_w48_d64, fifo_w54_d64, and mux_fifo_w1_d64.
- **Important limits / audit observations:** Samples ready before packet generation rather than stalling each beat. Uses all-ones sync destination and patterns 0x0101/0x0301/0x0401. Timestamp placement and compensation are platform-specific, not replaceable by a simple rename to gPTP.

<a id="r-sync_sig"></a>

#### `R/sync_sig.v` — 64 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/sync_sig.v) · Key lines: **33–61**.

- **Implementation:** Shifts a single input through SHIFT_WIDTH samples. Updates out_sig only when all sampled bits are zero or all are one, otherwise holding the previous value; reset clears both stages.
- **System connection:** Used to qualify configuration chip-selects. It is a stable-level filter/synchronizer helper, also present in the generic FAST reference.
- **Important limits / audit observations:** Not a bus synchronizer, asynchronous FIFO, timestamp CDC solution, or guaranteed short-pulse transfer. Default SHIFT_WIDTH is 2; widths below 2 need special handling because of the part-select expression.

<a id="r-lcm"></a>

#### `R/lcm.v` — 324 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/lcm.v) · Key lines: **104–225; 250–321**.

- **Implementation:** Composes lreport then lupdate, exposing direction, directly attached MAC, token rate/depth, counters, and slot parity. Converts mixed-radix precision_time to a 32-bit linear tick count. A case on exponent 7…16 toggles parity at power-of-two tick boundaries.
- **System connection:** Ingress management plus the common slot signal for EOS. It can pause upstream between packets to insert a report.
- **Important limits / audit observations:** No general GCL lives here. Toggling only on exact time residues is sensitive to clock adjustments and skipped/repeated counts; star implements a different fallback. Ring lupdate exports a 16-bit time_slot_period into a 32-bit wire. No default case validates unsupported exponents.

<a id="r-lreport"></a>

#### `R/lreport.v` — 408 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/lreport.v) · Key lines: **147–178; 183–259; 262–399**.

- **Implementation:** Normally forwards input and marks the first FAST beat dmid=1. When a report-toggle is pending and ingress is idle, deasserts ready, handles a potential in-flight beat, and emits a beacon with local MAC, timestamp, sequence, configuration, queue occupancies, and counters. Report trigger is precision_time[21:0]==0xFF.
- **System connection:** Produces in-band management telemetry addressed to a fixed CNC MAC, 01:02:03:04:05:06, with EtherType 0x88F7 and message nibble E/F.
- **Important limits / audit observations:** The bit condition corresponds nominally to a 32-ms cadence under this mixed-radix timer; clock steps alter the cadence. GOE counter inputs are open in ring um. Reports serialize live values, not an explicitly atomic snapshot of all counters.

<a id="r-lupdate"></a>

#### `R/lupdate.v` — 235 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/lupdate.v) · Key lines: **76–87; 123–162; 185–207**.

- **Implementation:** Two delayed beats permit matching the Ethernet header while forwarding the original FAST start. Locally addressed message-F frames are consumed, then fields update direct MAC, direction, token depth/rate, and slot exponent; a completion toggle acknowledges the update through later reports. Also drops locally sourced frames returning around the ring.
- **System connection:** Remote controller configuration receiver feeding the rest of the switch through LCM.
- **Important limits / audit observations:** Update recognition checks local DMAC and the message nibble, not EtherType; there is no authentication or robust frame-length/EOP/beat-valid checking during the fixed update sequence. Default token rate/depth are 10/2048; slot exponent defaults to 7. time_slot_period is only 16 bits despite 32-bit assignments. out_local_mac_id is a declared, undriven one-bit output and is not connected by lcm.

<a id="r-ping_cnt"></a>

#### `R/ping_cnt.v` — 150 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/ping_cnt.v) · Key lines: **59–74; 95–140**.

- **Implementation:** Delays the FAST stream by three samples. Detects the fixed-offset IPv4/ICMP pattern, increments a 16-bit debug counter, and changes metadata byte [79:72] to 0xFF for marked packets; forwards the rest.
- **System connection:** Ring-only diagnostic instrumentation between LCM and ESW. GOE/PAC also inspect this marker for debug counts.
- **Important limits / audit observations:** Not a TSN protocol block, stream identifier, policing function, or full ICMP implementation. Fixed offsets and continuous-beat assumptions make it unsuitable for general parsing; remove it from a clean IP datapath.

<a id="r-esw"></a>

#### `R/esw.v` — 164 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/esw.v) · Key lines: **66–162**.

- **Implementation:** Connects pke → pfw → pac, carrying packet data with class/key then action information. Exposes buffer-ID availability to PAC and exports scheduled-path TS descriptors plus direct port-2 and tap-port-3 streams.
- **System connection:** The ring classification/forwarding/action stage before buffering.
- **Important limits / audit observations:** Its port-2 and port-3 connections bypass IBM/EOS/EBM/GOE. Do not reproduce the design-manual conceptual GOE diagram as though those bypass wires actually enter ring goe.v.

<a id="r-pke"></a>

#### `R/pke.v` — 237 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/pke.v) · Key lines: **73–145; 158–181; 199–211**.

- **Implementation:** Delays two metadata beats, extracts {destination MAC, source MAC, input port} into a 102-bit key, and derives the fixed class mapping from untagged EtherType or a single VLAN PCP tag. Counts input packet-completion strobes.
- **System connection:** Classifier/key extractor feeding PFW. It keeps FAST metadata attached to the packet.
- **Important limits / audit observations:** Not a stream-table lookup. Does not implement stacked VLANs, arbitrary encapsulations, tagged-PTP detection, or policing. Transfer-state output writes continue every clock until the tail, so packet-internal bubbles are not generally supported.

<a id="r-pfw"></a>

#### `R/pfw.v` — 278 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/pfw.v) · Key lines: **110–184; 193–234**.

- **Implementation:** Compares source MAC/input port with the configured directly attached MAC to suppress inappropriate ring recirculation. Destination matching selects local port 2, all-ones broadcast replication, or the configured/opposite ring direction. Produces an 11-bit {replication kind, class, output} action.
- **System connection:** Ring-specific forwarding policy, not a general bridge forwarding database. PFW delays packet beats to align its action with PAC.
- **Important limits / audit observations:** local_mac_addr is a declared but unused input. No learning table or arbitrary unicast routes. The source-of-generated-traffic flag uses FAST source-module IDs 4/128, coupling policy to PTP and beacon producers.

<a id="r-pac"></a>

#### `R/pac.v` — 373 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/pac.v) · Key lines: **83–95; 117–153; 159–280; 285–334**.

- **Implementation:** Latches the action, rewrites Metadata0 output bits, and creates the 24-bit TS descriptor. Admits buffered-path traffic by free IDs: above 3 admit all; at 3 reject BE; at 1/2 reject BE and reserved-rate; at 0 reject all. Replicates broadcasts to local delivery; local-output action 2 goes directly to port 2. Mirrors forwarded/bypass packets early to port 3 and counts mirror completion events.
- **System connection:** Splits ring forwarding into a scheduled ring path and unscheduled device/tap outputs.
- **Important limits / audit observations:** The tap observes an ESW-side copy, not a final MAC departure or necessarily a successfully scheduled packet. Port-2/3 output occupancy is not checked. This admission policy is class-based congestion protection, not per-stream PSFP or a bandwidth guarantee.

<a id="r-ibm"></a>

#### `R/ibm.v` — 205 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/ibm.v) · Key lines: **65–130; 137–175**.

- **Implementation:** Passes packets whose destination module ID is 1 or greater than 4 to the packet cache and drops others. Latches TS metadata; inserts the allocated buffer ID and delays the packet-valid event to produce a single descriptor enqueue.
- **System connection:** Connects packet storage and independently scheduled descriptors. Reports free-ID count directly back to ESW.
- **Important limits / audit observations:** Not an Ethernet MAC or a memory allocator by itself. Packet transfer assumes contiguous beats. Descriptor enqueue depends on the valid signal rather than a general ready/valid transaction; preserve the latency relationship with addr_mgmt.

<a id="r-data_cache"></a>

#### `R/data_cache.v` — 110 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/data_cache.v) · Key lines: **51–89**.

- **Implementation:** Composes addr_mgmt and data_ctrl. Sends accepted packet data to RAM; supplies allocated packet IDs/free count to IBM; converts EBM-selected IDs into packet-read transactions.
- **System connection:** Payload store corresponding to the descriptors in EOS. No traffic-class decisions are made here.
- **Important limits / audit observations:** Uses fixed 11-bit addresses; this is a 16-slot, fixed-block store rather than a dynamically sized shared-memory packet buffer.

<a id="r-addr_mgmt"></a>

#### `R/addr_mgmt.v` — 246 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/addr_mgmt.v) · Key lines: **64–65; 80–109; 142–198; 211–222**.

- **Implementation:** Initializes a FIFO with IDs 0…15. The current free ID determines a write base {ID[3:0],7'b0}; a valid completed input pops that ID and publishes it to IBM. A selected egress ID starts reading its 128-word block; the ID is returned to the free FIFO when RAM output reaches completion.
- **System connection:** Controls ownership of 16 packet slots in data_cache; needs fifo_8_16.
- **Important limits / audit observations:** Only the low four ID bits address storage. Some state/output registers lack explicit reset assignments. Correctness depends on FIFO show-ahead behavior and the data_ctrl handshake. Invalid/oversize input and concurrent allocation/free require targeted verification.

<a id="r-data_ctrl"></a>

#### `R/data_ctrl.v` — 265 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/data_ctrl.v) · Key lines: **61–137; 144–230; 231–245**.

- **Implementation:** Writes each packet sequentially from the allocated block base into ram_134_2048. On an EBM-selected read base, issues RAM reads through two wait states, streams returned beats, and synthesizes packet-valid at the stored tail marker.
- **System connection:** Actual payload RAM access behind addr_mgmt. A 2,048 × 134-bit RAM yields 16 blocks × 128 beats, each carrying up to 2,048 bytes including FAST metadata (2,016 Ethernet bytes).
- **Important limits / audit observations:** Requires a matching dual-port RAM read latency; a naive inferred-RAM swap can change behavior. No explicit block-boundary/maximum-length enforcement; missing tails can overrun the block. Most write-state cycles ignore data_wr after initial admission.

<a id="r-eos"></a>

#### `R/eos.v` — 220 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/eos.v) · Key lines: **97–117; 122–215**.

- **Implementation:** Composes QS, MB, GC, TS. Counts descriptor input/output; accepts slot parity, token parameters, and two output occupancies; emits the next selected buffer ID and a discard indication for EBM.
- **System connection:** Descriptor-only output scheduler. Packet bytes remain in data_cache until selection.
- **Important limits / audit observations:** Not eight per-PCP egress FIFOs and not a switch GCL engine. There is one such EOS in the ring, shared by the two ring destinations, so one congested head can affect other traffic in that shared path.

<a id="r-qs"></a>

#### `R/qs.v` — 125 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/qs.v) · Key lines: **58–124**.

- **Implementation:** Demultiplexes TS descriptors to Q0/Q1 according to arrival-slot flag. PTP/control enters Q2 with zero token charge; reserved-rate enters Q2 with Ethernet length (FAST length minus 32); BE enters Q3. Preserves ID/output bits in each queued descriptor.
- **System connection:** Assigns EOS input descriptors to the ping-pong TS pair or lower-priority classes.
- **Important limits / audit observations:** Nonselected write strobes are not cleared in each recognized-class branch. A bounded exact-source trace reproduced two strobes simultaneously under consecutive different-class input descriptors; the normal sparse packet-descriptor stream may mask this assumption. No validation of length <32 or Q2 length truncation.

<a id="r-mb"></a>

#### `R/mb.v` — 162 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/mb.v) · Key lines: **67–83; 85–110; 114–160**.

- **Implementation:** Instantiates four depth-16 metadata FIFO names: Q0/Q1/Q3 are 9 bits; Q2 is 20 bits. Exposes empty flags, occupancy, ring destination bits, and the Q2 head length; a one-hot dequeue selects the eight-bit buffer ID.
- **System connection:** EOS descriptor storage, not four full-packet RAMs. These four FIFOs reference the common payload slots.
- **Important limits / audit observations:** Full outputs are ignored and no enqueue rejection/reclamation path is implemented here. Matching depth to class admission and payload capacity needs proof. FIFO show-ahead/latency is not specified in an included IP configuration.

<a id="r-gc"></a>

#### `R/gc.v` — 179 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/gc.v) · Key lines: **70–113; 122–177**.

- **Implementation:** Generates queue eligibility from slot flag, nonempty state, and destination occupancy <=20. Starts a new scheduling round after initialization or packet completion. Every 1,000 falling edges adds the configured token rate up to TB_size; a Q2 dequeue either charges its head length or raises bandwidth_discard.
- **System connection:** EOS eligibility/token mechanism feeding TS and EBM. PTP consumes zero tokens because QS stored length zero.
- **Important limits / audit observations:** Rate is one bucket for the reserved class, not a per-flow reservation. Deficient packets are selected then discarded, not shaped by waiting. Arithmetic wraps at fixed widths, token state uses the falling edge, and selection has no remaining-slot/frame-serialization guard.

<a id="r-ts"></a>

#### `R/ts.v` — 99 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/ts.v) · Key lines: **57–98**.

- **Implementation:** Selects one eligible queue with priority Q0/Q1 above Q2 above Q3 and registers its read-enable. Delays the MB buffer ID/write signal to EBM.
- **System connection:** Small arbitration and descriptor-output stage inside EOS; contains no time counter.
- **Important limits / audit observations:** Uses casex and only assigns the selected read-enable inside matched branches; a default/idle round normally clears all. Rewrite with explicit all-zero defaults and one-hot assertions before using it behind a different eligibility protocol.

<a id="r-ebm"></a>

#### `R/ebm.v` — 170 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/ebm.v) · Key lines: **75–129**.

- **Implementation:** Latches the scheduler discard indication, requests the selected buffer ID from data_cache, waits for returned data, and forwards or suppresses the packet. Holds the ID request through transfer and completes at the tail.
- **System connection:** Turns descriptor scheduling back into packet data for GOE. Even discarded packets are read so their buffer can be reclaimed.
- **Important limits / audit observations:** No arbitrary downstream beat backpressure. out_ebm_valid is set on tail even for a bandwidth discard, while valid_wr/data_wr are suppressed; the internal completion feedback therefore still occurs. Do not incorrectly diagnose every policed drop as a scheduler deadlock.

<a id="r-goe"></a>

#### `R/goe.v` — 169 lines

[Source](src/硬件代码/tsn_switch/um_code/环形/goe.v) · Key lines: **54–66; 90–164**.

- **Implementation:** Inspects numeric Metadata0 output 0 or 1 at packet start, latches that route for the packet, and registers the selected stream to the corresponding output. Counts marked ping packets for debug.
- **System connection:** Final ring output demultiplexer after EBM. It never receives the ESW port-2/3 bypass streams in this source.
- **Important limits / audit observations:** No output-queue storage, MAC framing, guard band, shaping, or connected aggregate GOE counter interface. Requires a packet-admission contract with upstream GC and the external output FIFO.

### 3.2 Star/non-ring switch: all 29 files and variant differences

Each entry below inherits the functional explanation in the corresponding ring entry **only where stated**. The filename is a separate physical source file. Large variants such as PFW, PAC, LCM, allocator and top level are not interchangeable with ring versions. There is no star `ping_cnt.v`.

<a id="s-cyc_sync"></a>

#### `S/CYC_SYNC.v` — 302 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/CYC_SYNC.v) · [Related ring function](#r-cyc_sync)

Same executable logic as ring CYC_SYNC; debug attributes are attached to different signals. This is not a second timing algorithm.

<a id="s-dmux"></a>

#### `S/DMUX.v` — 271 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/DMUX.v) · [Related ring function](#r-dmux)

Same packet-routing logic as ring DMUX, except the internal debug ping_count is removed. Relevant routing is S/DMUX.v:103–155; continuous-beat/profile limitations remain.

<a id="s-mux"></a>

#### `S/MUX.v` — 254 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/MUX.v) · [Related ring function](#r-mux)

Same implementation as ring MUX, including strict local-TX preference, two data/valid FIFO pairs, and the packet-oriented admission assumption.

<a id="s-manage_ctrl"></a>

#### `S/Manage_CTRL.v` — 134 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/Manage_CTRL.v) · [Related ring function](#r-manage_ctrl)

Same register/control logic as ring Manage_CTRL, including fixed role selection from the low ID byte and unused-by-timer sync_cnt.

<a id="s-ptp"></a>

#### `S/PTP.v` — 174 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/PTP.v) · [Related ring function](#r-ptp)

Same module logic and interface as the ring file; still instantiates the local DMUX, PTP_1588, and MUX definitions, which resolve within the star source set.

<a id="s-ptp_1588"></a>

#### `S/PTP_1588.v` — 205 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/PTP_1588.v) · [Related ring function](#r-ptp_1588)

Same wrapper logic as ring PTP_1588; its TX_PROC and CYC_SYNC child names resolve to star-local files.

<a id="s-ptp_ctrl"></a>

#### `S/PTP_CTRL.v` — 205 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/PTP_CTRL.v) · [Related ring function](#r-ptp_ctrl)

Same fixed-role message-event FSM as ring PTP_CTRL; no new topology discovery or standards protocol was added.

<a id="s-rx_proc"></a>

#### `S/RX_PROC.v` — 313 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/RX_PROC.v) · [Related ring function](#r-rx_proc)

Same implementation as ring RX_PROC, including fixed header offsets, mixed-radix timestamp arithmetic, FIFO dependencies, and the 5-bit/4-bit receive-type mismatch.

<a id="s-tx_proc"></a>

#### `S/TX_PROC.v` — 426 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/TX_PROC.v) · [Related ring function](#r-tx_proc)

Changes generated sync Metadata0 input-port field [125:120] from 0 to all ones (S/TX_PROC.v:118), allowing the star forwarding logic to recognize generated/broadcast behavior. The remaining formatter, event FIFOs, and timing logic match the ring implementation.

<a id="s-addr_mgmt"></a>

#### `S/addr_mgmt.v` — 260 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/addr_mgmt.v) · [Related ring function](#r-addr_mgmt)

Unlike ring, pops/publishes an ID at start of packet using WBEGIN_S, not only after valid tail. Returns an egress ID to the free FIFO when its read request starts, before read completion (S/addr_mgmt.v:94–124,184–201). These are material ownership differences: test read/write overlap, malformed/invalid-frame reclamation, and exhaustion; do not assume ring proofs apply.

<a id="s-data_cache"></a>

#### `S/data_cache.v` — 112 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/data_cache.v) · [Related ring function](#r-data_cache)

Still composes addr_mgmt and data_ctrl, but additionally passes incoming packet/data_wr to star addr_mgmt so it can allocate at start of packet (S/data_cache.v:60–63).

<a id="s-data_ctrl"></a>

#### `S/data_ctrl.v` — 265 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/data_ctrl.v) · [Related ring function](#r-data_ctrl)

Same payload-write/read FSM and ram_134_2048 interface as ring data_ctrl. Four instances in star each need their own storage; identical code does not mean a single shared RAM.

<a id="s-ebm"></a>

#### `S/ebm.v` — 170 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/ebm.v) · [Related ring function](#r-ebm)

Same packet read/discard/forward FSM as ring EBM, replicated once per output. Each instance returns its own completion to its EOS.

<a id="s-eos"></a>

#### `S/eos.v` — 216 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/eos.v) · [Related ring function](#r-eos)

One independent instance per egress. Replaces the pair of destination occupancies with a single local occupancy; otherwise composes QS/MB/GC/TS identically (S/eos.v:121–211). All four instances share configured rate/depth values but have separate token state.

<a id="s-esw"></a>

#### `S/esw.v` — 254 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/esw.v) · [Related ring function](#r-esw)

Connects the star-local PKE/PFW/PAC. PKE key is only 54 bits: input port and destination MAC. PAC produces four packet/descriptor streams and receives four free-ID counts. Evidence: S/esw.v:110–253. There is no ring direct-local bypass here.

<a id="s-gc"></a>

#### `S/gc.v` — 177 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/gc.v) · [Related ring function](#r-gc)

Same token/discard logic and ping-pong eligibility policy, but checks one local pktout_usedw <=20, with no per-descriptor output selection. Its pkt_len temporary is 12 rather than 16 bits, sufficient for the incoming 11-bit stored charge. Four instances give independent buckets configured with the same parameters (S/gc.v:34–56,144–170).

<a id="s-goe"></a>

#### `S/goe.v` — 97 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/goe.v) · [Related ring function](#r-goe)

Fundamentally different from ring GOE: just four sets of continuous assignments forwarding each EBM channel to its physical output (S/goe.v:77–95). No routing decision, additional scheduler, arbiter, or counter exists here.

<a id="s-ibm"></a>

#### `S/ibm.v` — 216 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/ibm.v) · [Related ring function](#r-ibm)

Same packet filtering and descriptor-ID association function, but registers free-ID count through two named delay registers and the output register (S/ibm.v:177–188) instead of combinationally reporting it. That delay participates in PAC admission timing and cannot simply be removed without checking in-flight reservations.

<a id="s-lcm"></a>

#### `S/lcm.v` — 538 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/lcm.v) · [Related ring function](#r-lcm)

Expands control/status to four egress paths, 12 MAC/bitmap entries, and tap control. Slot selection (S/lcm.v:152–366) derives parity from a time bit and also uses test_cnt as a fallback after roughly 2^n clocks, rather than simply toggling on exact residues. Still not a configurable gate list; unsupported exponents and clock steps need handling.

<a id="s-lreport"></a>

#### `S/lreport.v` — 517 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/lreport.v) · [Related ring function](#r-lreport)

Reports all four buffer/scheduler sets and 12 MAC/port entries; metadata advertises length 336 (S/lreport.v:325–465). Adds an extra settling state before report insertion. Uses the same timestamp condition for nominal 32-ms reports. Its header/serialized count must be reconciled: 21 emitted beats including two metadata beats imply 336 total FAST bytes, while an embedded length field is 272.

<a id="s-lupdate"></a>

#### `S/lupdate.v` — 326 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/lupdate.v) · [Related ring function](#r-lupdate)

Adds register fields for tap mode and 12 destination MAC/port pairs, read over six extra beats. time_slot_period is widened to 32 bits, default exponent is 10, default token rate is 100, depth is 2048. Evidence: S/lupdate.v:50–82, 131–177, 248–300. Still applies live fixed-offset updates without atomic shadow/commit or authentication.

<a id="s-mb"></a>

#### `S/mb.v` — 160 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/mb.v) · [Related ring function](#r-mb)

Same four metadata FIFO shapes and selected buffer-ID output; drops the ring head-destination export because this instance belongs to one egress. FIFO-full outputs remain unused (S/mb.v:112–158).

<a id="s-pac"></a>

#### `S/pac.v` — 824 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/pac.v) · [Related ring function](#r-pac)

Four-way replicated action engine. Per output it applies the free-ID thresholds, forms TS metadata, and forwards bitmap-selected copies; tap mode adds a copy into path 3. Evidence: S/pac.v:167–193,194–588,595–708. The tap copy traverses its own buffering/scheduling, unlike the ring early direct tap. Verified counter typo at S/pac.v:752: the port-2 no-increment branch assigns port-1 counter from port-2 counter. Tap admission and copy consistency under exhaustion need tests.

<a id="s-pfw"></a>

#### `S/pfw.v` — 334 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/pfw.v) · [Related ring function](#r-pfw)

Replaces ring-direction comparisons with a configured 12-entry destination-MAC compare chain. Unicast/table-matched IPv4 multicast uses port bitmaps; all-ones broadcast excludes ingress, except generated PTP source-module handling floods all ports. Destination prefix 01:00:5E is marked multicast; this is not a complete multicast control protocol. Drops ingress-port-3 traffic in tap mode and unmatched destination MACs. Evidence: S/pfw.v:100–295.

<a id="s-pke"></a>

#### `S/pke.v` — 237 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/pke.v) · [Related ring function](#r-pke)

Same fixed traffic-class policy as ring, but extracts {inport[5:0], DMAC[47:0]}, not source MAC, into a 54-bit key (S/pke.v:92,112). Several debug attributes differ. A 48-bit zero assignment to the 54-bit key is zero-extended.

<a id="s-qs"></a>

#### `S/qs.v` — 125 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/qs.v) · [Related ring function](#r-qs)

Same descriptor-class and ping-pong enqueue logic as ring QS, including the consecutive-input stale-write-strobe issue. Four instances do not remove that assumption.

<a id="s-sync_sig"></a>

#### `S/sync_sig.v` — 64 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/sync_sig.v) · [Related ring function](#r-sync_sig)

Same stable-level qualifier/synchronizer helper as ring sync_sig, with the same CDC limitations.

<a id="s-ts"></a>

#### `S/ts.v` — 99 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/ts.v) · [Related ring function](#r-ts)

Same strict-priority descriptor arbitration as ring TS, including casex and the expectation of an idle round to clear read strobes.

<a id="s-um"></a>

#### `S/um.v` — 894 lines

[Source](src/硬件代码/tsn_switch/um_code/星形/um.v) · [Related ring function](#r-um)

Replaces the ring ping stage and shared buffered path with four IBM, four data_cache, four EOS, and four EBM instances, then one four-channel GOE. Exposes all four occupancies, 12 MAC/port entries and tap control. Evidence: S/um.v:246–893. Do not compile together with ring um: both define `um`.

## 4. NIC/tester Verilog — all 15 files

Names are case-sensitive: `N/UM.v` and `N/LCM.v` are not the switch `um` and `lcm`. All interfaces still carry FAST metadata; this design is intended for a different FPGA-OS interface variant.

<a id="n-um"></a>

### `N/UM.v` — 543 lines

[Source](src/硬件代码/tsn_nic/um_code/UM.v) · Key lines: **97–110; 207–373; 375–538**.

- **Implementation:** The NIC integration top: CPU packets loop back unchanged; port-0 input feeds LCM and port-0 output carries reports; PGM emits on port 1; eight fsm instances and one ssm observe port-2 input; port-3 output carries sampled reports. Instantiates GCL RAM 128×32 and template RAM 128×64.
- **System connection:** This is an eight-template traffic generator/receiver, not a complete application-facing NIC with DMA transmit descriptors. Port-2 output is tied off; port-1/3 inputs are unused; the four network-ingress ready outputs are tied high, while CPU ready is looped through.
- **Important limits / audit observations:** Has no PTP subsystem, no shared precision_time input, and no exported cyc_init/temp_cnt. The timestamp-aware FPGA-OS stub therefore needs a deliberate board-top tie-off/connection policy. Only PGM checks an output occupancy; report/sample outputs lack equivalent protection.

<a id="n-lcm"></a>

### `N/LCM.v` — 408 lines

[Source](src/硬件代码/tsn_nic/um_code/LCM.v) · Key lines: **142–151; 170–247; 249–405**.

- **Implementation:** Composes PHU, LAU, and ARM. Starts testing only after list and template update completion; derives slot transitions, 4-bit position within a GCL word, and a wrapping 9-bit slot ID. Generates an early GCL prefetch request and local 48-bit timestamps, and resets statistics after the stop/report interval.
- **System connection:** Management, local timing, and test lifecycle for the NIC. It coordinates RAM writers with PGM and reports all statistics.
- **Important limits / audit observations:** Not the lowercase switch lcm. Its time is a local tick count, not the switch millisecond/tick format or gPTP. No range checks ensure slot duration is compatible with prefetch (duration−4), clock frequency, or wire serialization.

<a id="n-lau"></a>

### `N/LAU.v` — 442 lines

[Source](src/硬件代码/tsn_nic/um_code/LAU.v) · Key lines: **116–176; 189–241; 244–357; 361–437**.

- **Implementation:** Recognizes custom EtherType 0xFF01 subtype 2; writes 32 GCL words and reads a fixed command array. Configures stop, 20-bit slot duration, eight 16-bit token rates/depths, eight frame lengths, eight masked 104-bit five-tuple rules, and sample frequency. Frame lengths are clamped to 60…1514 bytes.
- **System connection:** Control decoder for GCL_RAM and all PGM/receive-statistics parameters; part of LCM.
- **Important limits / audit observations:** GCL is overwritten in place, not maintained as standard admin/oper banks with scheduled activation. Fixed-length transfer states generally do not validate every data_wr/EOP. out_lau_gcl_time_slot_cycle has no explicit reset assignment; malformed/truncated updates can leave mixed state.

<a id="n-phu"></a>

### `N/PHU.v` — 133 lines

[Source](src/硬件代码/tsn_nic/um_code/PHU.v) · Key lines: **64–99; 111–128**.

- **Implementation:** Recognizes custom 0xFF01 subtype 1, writes packet-header words into the inactive half of template RAM, and toggles out_phu_addr_shift at the packet tail. Reports the sequence number and update-complete status.
- **System connection:** Two banks × eight templates × four 128-bit words, permitting template updates during a test.
- **Important limits / audit observations:** Not an Ethernet header parser for application traffic. No bound check enforces exactly 32 payload words, and switching banks is not explicitly coordinated with an in-progress DRM read. Test truncated/oversize update frames and a bank switch while a template is being fetched.

<a id="n-arm"></a>

### `N/ARM.v` — 415 lines

[Source](src/硬件代码/tsn_nic/um_code/ARM.v) · Key lines: **172–224; 233–362; 371–412**.

- **Implementation:** Serializes configuration arrays, template/list sequence numbers, transmit/receive counters and sample counts into a custom 0xFF01 subtype-3 report. Metadata total length is 592 bytes. Triggers near each 125-million-clock interval and once after stopping.
- **System connection:** Array Report Module inside LCM; ARM is a module name, not a processor core. Its output goes to NIC port 0.
- **Important limits / audit observations:** Assumes 125 MHz for nominal one-second reports. No downstream ready/occupancy input and no atomic snapshot of all live counters. Source MAC is a constant zero in the generated Ethernet header.

<a id="n-pgm"></a>

### `N/PGM.v` — 305 lines

[Source](src/硬件代码/tsn_nic/um_code/PGM.v) · Key lines: **127–300**.

- **Implementation:** Instantiates eight TGR token-bucket request generators, one GCM, one TSM, one DRM, and one PHE. GCM gates eligible requests; TSM selects a template; DRM fetches it; PHE turns it into a complete generated frame.
- **System connection:** Packet Generation Module driving port 1, with length/rate/gate configuration and counters connected to LCM.
- **Important limits / audit observations:** There are eight request sources, not eight independent packet-payload queues. Its apparent TSN shaping behavior applies to synthetic template-generated traffic. One selected packet is generated at a time.

<a id="n-tgr"></a>

### `N/TGR.v` — 142 lines

[Source](src/硬件代码/tsn_nic/um_code/TGR.v) · Key lines: **48–66; 77–138**.

- **Implementation:** Tracks 16-bit remaining tokens. Initializes credit from rate after LAU completion; replenishes on each slot-shift transition up to bucket size, subtracts frame length+4 on selection, and requests generation when enough tokens remain.
- **System connection:** Per-template byte-rate regulator; eight instances feed GCM.
- **Important limits / audit observations:** A token bucket, not IEEE 802.1Qav credit-based shaping. Uses positive-edge debit and negative-edge balance updates. Length addition is 12-bit; rate/credit arithmetic can wrap. It does not budget preamble or interpacket gap and does not guarantee a minimum service share.

<a id="n-gcm"></a>

### `N/GCM.v` — 161 lines

[Source](src/硬件代码/tsn_nic/um_code/GCM.v) · Key lines: **69–124; 130–160**.

- **Implementation:** Reads successive 128-bit GCL words after list completion and on prefetch requests. A 4-bit slot index selects one eight-bit mask from the current word, which is ANDed with the eight TGR requests when testing is enabled. The five-bit word address wraps.
- **System connection:** The actual time-gate idea available for reuse: 32 words ×16 slot masks =512 slots, eight gate bits per slot.
- **Important limits / audit observations:** Equal-duration slot bitmap, not full standard GCL operation/interval objects, baseTime, configChange, admin/oper activation, or max-SDU/remaining-window checks. It gates new requests; a selected frame can extend past gate closure.

<a id="n-tsm"></a>

### `N/TSM.v` — 105 lines

[Source](src/硬件代码/tsn_nic/um_code/TSM.v) · Key lines: **56–103**.

- **Implementation:** Waits for initialization or end of prior generated packet, requires output FIFO occupancy <=5, then selects the lowest-numbered asserted request bit (template 1 highest priority) for a pulse.
- **System connection:** One-at-a-time transmit selection. Sends the selected bit to TGR for charging, DRM for address selection, and PHE for length/counter selection.
- **Important limits / audit observations:** in_tsm_test_start is declared but not used; disabling requests in GCM supplies practical start gating. No fairness or lower-priority minimum-rate guarantee. FIFO threshold is hard-coded, and “outport free” means end of PHE generation, not final MAC transmission.

<a id="n-drm"></a>

### `N/DRM.v` — 133 lines

[Source](src/硬件代码/tsn_nic/um_code/DRM.v) · Key lines: **59–133**.

- **Implementation:** Maps one-hot selection to four-word template bases 0,4,…28 plus the selected bank bit. Issues RAM reads with fixed two-state latency and streams four 128-bit header words to PHE.
- **System connection:** Template reader between PKT_HDR_RAM and packet generator.
- **Important limits / audit observations:** Fixed eight-stream/four-word organization and fixed RAM latency. No request acceptance/response-ready interface or protection against a PHU bank transition mid-read.

<a id="n-phe"></a>

### `N/PHE.v` — 323 lines

[Source](src/硬件代码/tsn_nic/um_code/PHE.v) · Key lines: **83–98; 105–190; 204–321**.

- **Implementation:** Latches selected length and per-template sequence/count, adds two FAST metadata beats, emits four template words, overwrites low 48 bits of the fourth data word with timestamp, appends sequence/slot annotations where length permits, and fills remaining bytes with zeros. Encodes the final invalid-byte count and completion flags.
- **System connection:** Frame builder after DRM. Maintains eight transmit counters; emits complete synthetic frames for the platform MAC/output path.
- **Important limits / audit observations:** Does not generate FCS, preamble, IFG, or dynamically repair IP/UDP/TCP checksums after payload/length changes. Minimum 60-byte generated frames contain the timestamp bytes that fit, not necessarily an entire 64-byte template/sequence area. Timestamp accuracy depends on platform departure correction.

<a id="n-fsm"></a>

### `N/fsm.v` — 158 lines

[Source](src/硬件代码/tsn_nic/um_code/fsm.v) · Key lines: **69–150**.

- **Implementation:** Parses fixed-offset IPv4 TCP/UDP five-tuples with or without one VLAN tag, applies XOR-and-mask matching, and increments 32-bit packet and 40-bit byte counters (subtracting 32 FAST-header bytes). A mask bit 1 means “compare”; zero is a wildcard.
- **System connection:** Flow Statistic Module, not a generic abbreviation for every FSM. Eight parallel instances count matches on port 2; one frame can match several rules.
- **Important limits / audit observations:** Only packet counters are wired up in UM. Does not police or drop traffic. No general IPv4-IHL/options/fragment/IPv6 parser or bad-frame qualification. Several states advance without checking data_wr.

<a id="n-ssm"></a>

### `N/ssm.v` — 71 lines

[Source](src/硬件代码/tsn_nic/um_code/ssm.v) · Key lines: **35–69**.

- **Implementation:** Connects ssm_encap to ssm_sample, routing input packet data, sample frequency, local time, statistics reset and the resulting sampled packet stream.
- **System connection:** Receive-side Statistic and Sample Module on port-2 input, with port-3 output.
- **Important limits / audit observations:** This is telemetry encapsulation/sampling, not TSN scheduling, redundancy elimination, or a receive application API.

<a id="n-ssm_encap"></a>

### `N/ssm_encap.v` — 303 lines

[Source](src/硬件代码/tsn_nic/um_code/ssm_encap.v) · Key lines: **68–147; 150–236; 239–298**.

- **Implementation:** Adds an outer FAST header and Ethernet header with EtherType 0xFF03, carries original metadata, extracts a fixed IPv4 TCP/UDP five-tuple into metadata, delays original packet words, and truncates large encapsulations to the supported sample size.
- **System connection:** Turns received traffic into self-describing records for a software analyzer.
- **Important limits / audit observations:** Hard-coded length thresholds 1498/1456 and output FAST length 1546 need off-by-one/maximum-frame testing. No output backpressure, VLAN-stack/options support, or preservation of input final-valid/error status. Sampling path must not be treated as a lossless measurement feed.

<a id="n-ssm_sample"></a>

### `N/ssm_sample.v` — 140 lines

[Source](src/硬件代码/tsn_nic/um_code/ssm_sample.v) · Key lines: **46–139**.

- **Implementation:** Keeps a 16-bit packet-sampling counter; forwards one packet every sample_freq arrivals, increments total receive packet count for selected and unselected starts, and inserts current local time into the encapsulated metadata before forwarding to tail.
- **System connection:** Final receive sampler and timestamp annotator, after ssm_encap.
- **Important limits / audit observations:** Frequency 1 selects all; frequency 0 underflows the comparison to 65535 and effectively gives a 65,536-packet interval, not a validated “disabled” state. No ready input; packet transfer assumes contiguous beats. It counts observed packet starts, not independent MAC-validated loss events.

## 5. Verilog inside archives — 15 additional physical files

Archive-member line numbers are counted from the extracted original member. ZIP files are not imported automatically by HDL tools. **Do not compile all archives and loose RTL together:** there are several unrelated definitions named `um`, `goe`, `data_cache`, `sync_sig`, and `FPGA_OS_wrapper`.

### 5.1 Generic FAST reference UM: eight files in `sys/fast/fast_um/um_2.0.zip`

This is a separate match/action reference pipeline. It is useful for understanding the FAST ecosystem, not evidence that the TSN switch contains a programmable OpenFlow pipeline.

| Archive member | What it implements | Connection and limits |
|---|---|---|
| `um_2.0/um.v` (696 lines) | Top-level generic FAST UM. Demultiplexes local-bus accesses using address bits `[15:13]`: GPP, cache, GKE, GME, GAC, GOE. Instantiates all six plus a configuration synchronizer (`:198–424`, `:430–692`) | Packet data takes GPP → data_cache → GAC → GOE; metadata/PHV takes GPP → GKE → GME → GAC; GME exports a key to an **external matcher** and receives its index. The external matcher is not implemented in this ZIP. No TSN EOS/PTP module is instantiated |
| `um_2.0/gpp.v` (577 lines) | Generic packet parser. Separates 256-bit FAST metadata and a 1,024-bit packet-header vector (PHV, first 128 Ethernet bytes), carries remaining data along the payload path, and marks protocol/parser status (`:117–355`) | Exports MD/PHV to GKE and packet data to cache; recognizes common IPv4/ARP/IPv6 TCP/UDP patterns. Has register/status readback and control-stream pass-through. Fixed parsing assumptions remain; this is not a verified general programmable parser |
| `um_2.0/data_cache.v` (347 lines) | FIFO packet store-and-forward stage with separate packet-valid FIFO. Sends completed good packets only when downstream is not almost full; drains and drops completed invalid packets (`:75–199`) | Uses `fifo_134_1024` and `fifo_1_256`, unlike the switch's fixed-slot RAM/ID allocator. Has counters/local-bus status. No TSN classes or scheduling |
| `um_2.0/gke.v` (634 lines) | Generic key extractor from PHV, up to 512 bits. Packs destination/source MAC, TCI, EtherType, IP protocol/TOS/TTL/input port/fragment data, IPv4 or IPv6 addresses, TCP/UDP ports, and selected flags (`:119–419`) | Relays MD and PHV to GME. Extraction varies by recognized protocol flags. Includes status registers and control pass-through, not a flow table or forwarding policy |
| `um_2.0/gme.v` (713 lines) | Match-engine **interface/association** stage. Exports eligible 512-bit keys, queues returned 16-bit indexes, buffers 256-bit MD and 1,024-bit PHV, and associates the index with the corresponding packet (`:130–258`). Also handles a control stream and statistics RAM | Requires the external key/index matcher and several vendor RAM/FIFOs. Do not describe this member as a complete TCAM or rule-comparison implementation; its key goes out through UM ports |
| `um_2.0/gac.v` (667 lines) | Action engine with a configurable 256 × 32-bit action RAM indexed from metadata. Buffers payload/MD/PHV, updates destination/module/output fields, handles action opcodes, packet discard and CPU-output selection (`:125–140`, `:297–472`) | Joins payload from data_cache with MD/PHV from GME, then sends to GOE. Its configuration CS/ACK is active-high internally, inverted by UM relative to the other active-low blocks. No TSN gate control or time-aware admission |
| `um_2.0/goe.v` (573 lines) | Generic output engine. Removes packets with metadata discard bit set, FIFO-buffers accepted packets, and maintains per-flow 128-bit counters (packet and byte totals) in `ram_128_256` (`:114–268`) | Reads flow ID/index bits `[57:50]`, maps zero to index `0x7F`, exposes counters via local bus, and outputs a single FAST packet stream when external ready is high. It is neither the ring two-output demux nor star four-channel wire-through |
| `um_2.0/sync_sig.v` (64 lines) | Stable-level shift-register qualifier, same role as switch `sync_sig` (`:33–61`) | Only a single-bit helper. Does not supply the missing RAMs, external matcher, or clock-domain-crossing datapaths |

### 5.2 FPGA-OS stubs and board tops: seven files across five ZIPs

All five `FPGA_OS_wrapper.v` members explicitly declare a synthesis black box. They expose the board's DDR/processing-system/GMII/MDIO interfaces and the UM-facing ports; they do **not** contain a synthesizable implementation of MAC, DMA, output queues or timestamp insertion. The similarly named `.edf` is the matching vendor payload. An interface declaration is inspectable; the netlist internals are not established by this audit.

| Archive / exact member | Implemented role and integration |
|---|---|
| `FPGA_OS_1in_1out.zip` → `FPGA_OS_1in_1out/FPGA_OS_wrapper.v` (148 lines) | Black-box single aggregate UM packet input and single packet output, configuration/local-bus interface, physical board ports (`:12–148`). Intended companion of the generic FAST UM |
| Same ZIP → `FPGA_OS_1in_1out/OPENBOX_V2.v` (403 lines) | Real board-top wiring: instantiates `FPGA_OS_wrapper` and `um`; connects the stream, ready/completion signals, configuration bus and external matching key/index path (`:229–403`). The matcher connects to the opaque FPGA-OS interface, not inspectable matcher RTL. There is a concrete version mismatch with this ZIP’s generic UM: board top connects `.ctrl_valid()` at line 392, but `U/um.v` has no such port; the board lookup index is six bits versus UM’s 16. Reconcile versions before compiling |
| `FPGA_OS_1in_4out.zip` → `FPGA_OS_1in_4out/FPGA_OS_wrapper.v` (154 lines) | Black-box aggregate ingress, four output streams, output occupancy for the two ring ports, local bus, and `cyc_init`/48-bit `temp_cnt`. Boundary used by the ring integration example |
| Same ZIP → `FPGA_OS_1in_4out/OPEN_TSN.v` (396 lines) | Board top instantiates FPGA OS and ring-style `um`, connects user clock/reset, ingress, four egress channels, two occupancies, local bus and timestamp-counter correction (`:350–392`). It is a wiring example, not a Vivado project, FIFO generator script, or standards proof |
| `FPGA_OS_5in_5out.zip` → `FPGA_OS_5in_5out/FPGA_OS_wrapper.v` (176 lines) | Black-box four separate physical-port streams plus CPU stream in each direction, with individual ready/completion and four occupancy signals; synchronization-counter correction ports remain. Distinct from the aggregate-input star UM interface |
| `FPGA_OS_5in_5out_mac.zip` → `FPGA_OS_5in_5out_mac/hw/FPGA_OS_wrapper.v` (177 lines) | Same broad five-channel interface, adds output `mac_addr[47:0]` (the `mac_addr` port declaration). The MAC-address register is documented; this file is **not** source for an Ethernet MAC. Associated software update adds platform MAC-address management |
| `FPGA_OS_5in_5out_tsnnic.zip` → `FPGA_OS_5in_5out_tsnnic/FPGA_OS_wrapper.v` (177 lines) | NIC-specific five-channel black box with device-MAC output and correction interface. Companion manual p.4 describes timestamp insertion into generated port-1 traffic. The supplied `N/UM.v` uses compatible packet channel concepts but has no `mac_addr`, `cyc_init`, or `temp_cnt` ports; a complete board-top adapter is not supplied |

A combined ingress plus four independent outputs also appears in the loose **star** UM; a “5in_5out” platform cannot be connected by filename matching alone. Design the missing aggregator/adapter or obtain the exact matching platform/top from the owner. No loose or archived `.xpr`, `.xci`, `.dcp`, HDL testbench, or FIFO/RAM generation Tcl was found in the supplied manifests.

## 6. Non-RTL code and system material

### 6.1 TSNLight: control/telemetry software, not a finished TSN compiler

The main application is `T/src/main.c`. The manual-build choices are `TOPOLOGY_TYPE=0/1` and `APP_TYPE=CNC/NA`; these select topology-dependent packet structures and application modes. The source includes separate NA-on-OpenBox and CNC-on-PC southbound transports. Keep the configuration ABI paired with the corresponding RTL and binary.

| Source group | Implemented responsibility and relationship to hardware |
|---|---|
| `lib/libtopology/{topology_mgr.c,topology.h,topology_mgr.h}` | Parses topology file sections, stores node IDs, roles, switch/host MAC addresses and star port-MAC routes; supplies lookups. Static configured topology, not LLDP or a discovery protocol |
| `lib/libreserve/{reserve_mgr.c,flow_feature.h,reserve_mgr.h}` | Reads TS/RC/BE flow descriptions into lists/sets. Requested latency/bandwidth fields are data, not proof that hardware has reserved them |
| `lib/libresource/{resource_mgr.c,resource.h,resource_mgr.h}` | Initializes and updates per-node queue/bandwidth bookkeeping from `resource_info`, exposes resource queries and JSON reports. Constants and model must be reconciled with real buffers, ports, wire overhead and slot duration |
| `lib/libsched/path_compute.c` | Computes a clockwise ring path from source/destination switch indices; does not solve arbitrary star/mesh route constraints |
| `lib/libsched/flow_reorder.c` | Sorts/reorders requested flows before scheduling; a planning heuristic, not hardware arbitration |
| `lib/libsched/flow_sched.c` | Rejects TS flows if `(path_len+1) × DEFAULT_SLOT_SIZE` exceeds requested latency; checks packet-count resources at slot index 0. Checks aggregate bandwidth for RC paths. Does not prove arrival-window or wire-time constraints (`:28–112`) |
| `lib/libsched/flow_config.c` | **`config_tsn_uni_flow()` immediately returns success without programming anything** (`:28–31`). RC routine attempts token-rate updates. Uses a 32-bit byte-order conversion for a 16-bit field and passes the base MAC array rather than the indexed MAC in one lookup; audit those interfaces before enabling it (`:34–54`) |
| `lib/libsched/global_sched.c`, associated headers | Coordinates path/reordering/admission/configuration/resource updates and emits schedule-result JSON. The NA main path has its scheduling call commented out; manual reporting/configuration is more complete than automatic provisioning |
| `lib/libsouthio/south_io.c` | OpenBox/FAST user-agent packet I/O, report callbacks, fixed-offset report decoding, local configuration and timing/statistics logging. Depends on the FAST kernel/SDK ABI |
| `lib/libsouthio/south_io_cnc.c` | PC-side configuration frame construction/transmission using libnet; accepts manual configuration/all-node commands. Sends proprietary EtherType-0x88F7 management messages, not a standard management plane |
| `lib/libsouthio/south_prtcl.h` | Packed configuration/status and PTP-like wire structures, including topology-conditional star tables and counters. Compiler bitfield layout and byte order matter; do not reuse as a portable network ABI without explicit packing tests |
| `lib/libstate/{state_mgr.c,state_table.h,state_mgr.h}` | Aggregates reports by sequence/device, derives relative timing/counter/state JSON, detects missing reports. The reference master's time is subtracted for display; observed report differences include timestamp/reference-path assumptions |
| `lib/libnorthio/{north_io.c,north_prtcl.h,north_io.h}` | TCP northbound connection and custom framed messages/JSON for Insight, including timing, topology, resources, counters and flow results; no authentication/TLS/protocol-hardening evidence |
| `lib/libtool/{tsn_tool.c,tsn_tool.h}` | Utility string/MAC parsing, conversions and debug support used across the controller |
| `lib/libjson/{cJSON.c,cJSON.h}` | Bundled C JSON parser/serializer. Third-party library, not a TSN mechanism |
| `include/tsn_public.h`, `include/ant_driver.h`, `lib/libresource/resource.h` | Shared types/constants, tester-driver and resource-model definitions. Defaults across these headers include 8 nodes, 16 queue entries, one modeled slot and a 250-µs scheduling slot; these are not interchangeable with the switch's power-of-two tick configuration |
| `lib/*/main_*.c` | Small module-specific manual harnesses, not an automated end-to-end verification suite. `main_southio.c`, hardware-rule and libnet tests can touch live hardware/network state if run |

**Build caveats:** the manual `T/src/makefile` names `south_io_CNC.c`, while the actual tracked file is lowercase `south_io_cnc.c`; this is a Linux case-sensitive path failure. `T/src/Makefile.am` links only reserve/tool/pthread despite the much broader main application; it is not equivalent to the manual recipe. Autotools files reflect an older Anjuta/gettext/libtool environment. Prebuilt `.a` archives and executables are not proof that the currently tracked sources link reproducibly. The audit's native GCC syntax pass covered 30 custom/main/JSON translation-unit/configuration combinations, **not** linkage or execution; 28 passed, two CNC source cases stopped at missing external `libnet.h`.

### 6.2 FAST SDK and its duplicate copies

`T/fast-0.4.4/` supplies a C SDK and demonstrations for the FAST/OpenBox environment. `T/include/` and `T/lib/libfast/` contain overlapping public/platform headers and precompiled `libreg.a`, `librule.a`, `libua.a`. `sys/fast/fast_lib/fast_lib.zip` is another library-source snapshot: **18 of its 21 file members are byte-identical** to the corresponding `T/fast-0.4.4/` paths; `ofp_v4.h`, `main_librule.c`, and `main_libua.c` differ. Treat them as versions, not as a single guaranteed matching SDK.

- **libreg:** memory-maps `/dev/mem`, exposes FAST register read/write, board-specific 32/64-bit ordering and optional PCI base discovery. Requires privileged device access; it is not a portable Linux network driver.
- **librule:** keeps software rules/masks/actions, converts byte orders, implements software lookup and writes FAST hardware rule/action registers. It targets the generic match/action platform, not the star switch's 12-entry table or EOS configuration automatically.
- **libua:** registers a module ID through a custom Netlink protocol, exchanges FAST packets through Netlink or `/proc/openbox/ua_<mid>`, and dispatches callback threads. Control transactions embed a session pointer in the ABI. It requires the matching OpenBox kernel module and should not be exposed as an untrusted general-purpose network service.
- **libams:** loads timed packets/test intervals into measurement hardware and computes timestamp differences; hard-coded clock assumptions differ between AMS and UM.
- **libofp:** OpenFlow controller connection/message handling, flow/rule mapping, packet-in/out, packet capture and port statistics; uses libpcap/libnet. `ofp_v4.h` is OpenFlow wire definitions and `md5.*` supports digest operations. None supplies gPTP, CBS, TAS, PSFP or a CNC standards implementation by itself.
- **Applications:** `l2switch` bridges using FAST rule/UA facilities; `l3route` is explicitly a skeletal route example; `openflow` starts the OpenFlow agent; `ams` runs the measurement example; SDK `src/main.c` is a launcher/configuration shell for the SDK.
- **Tools:** register/memory/control/rule read-write, port counts/status, version query, debug and UA forwarding. These can alter board state. They were read/classified but not run.

### 6.3 Insight GUI

`G/main.cpp` starts a socket-receive pthread and a Qt application. `G/Qt_recv.cpp` parses the custom header/JSON types into shared topology, flow, resource, counter and synchronization structures. `G/mainwindow.cpp` refreshes labels/tables/plots every second; `G/mainwindow.ui` describes the fixed demo UI; `G/qt_info_io.h` and `G/Qt_recv.h` declare its protocol/data model. `G/test.h` only declares the experiment variable `extern int c` (defined in `main.cpp`); `test.cpp` is just a three-line experiment containing `c=1;`, is not a valid standalone implementation, and is not in the qmake source list.

`qcustomplot.{cpp,h}` is a large third-party plotting library, version 2.0.1; `cJSON.{cpp,h}` is the bundled JSON library. `tsn_kd.pro` is the qmake build input. `resources.qrc` is an empty `<RCC/>` manifest; `mainwindow.cpp:30` loads `TuoPu.jpg` from the filesystem, not an embedded Qt resource. `.pro.user*` are Qt Creator user/machine settings, not dependencies.

The sibling `build-tsn_kd-Desktop_Qt_5_8_0_GCC_64bit-Debug/` consists of **generated** Qt MOC/resource/UI code, object files, an executable and local build settings. Rebuild from source rather than maintaining generated files as a second application. The socket parser has assumptions about TCP message framing, buffer lengths, JSON types and shared-thread state; it is a demonstration UI, not a verified management/security boundary.

### 6.4 Documents, firmware, configuration and tools

- The four `doc/` manuals describe the switch, tester and six-switch demonstration; they are stronger architectural context than the README but not proof of IEEE compliance. The operation manual p.22 explicitly says the flow-feature file is currently for display, **not configuration**. It describes slot exponents as nanoseconds, while RTL actually counts **8-ns ticks**; use source arithmetic, not that description, for calculations.
- Six loose PDFs under `sys/fast/fast_os/` describe platform interfaces and manual Vivado project creation. `OpenTSN硬件开发手册.pdf`, pp.4–9, expects Vivado 2018.3 and tells the developer to add needed FIFO/RAM IP. No matching scripted IP project is included. Its licensing-bypass advice is unsafe/outdated and was not followed; use legitimately licensed tools.
- Every `BOOT.bin`/`.bit` is an **opaque board image**; `.ltx` files are implementation/debug-probe metadata, not RTL or timing closure reports. The ring, star, NIC, ANT and analyzer boot images have distinct SHA-256 hashes. Their correspondence to the tracked sources was not reproducibly established.
- `deviceID` plus `deviceID_config.sh` initialize the local PTP role/MAC ID by a FAST register write; `S99hnxs.sh` starts the board networking/driver/config sequence. Read before use; do not execute them on a development workstation.
- `topology_info`, `resource_info`, `flow_info`, `controller_info` are version-specific static configuration files, repeated in several locations. `gcl.txt` is the tester's all-open/default gate-mask input, **not** the switch GCL (the switch has no comparable GCL RAM).
- `tool/ANT测试仪/` and `tool/流量分析器/` contain separate executable/boot bundles. Most of their matching application sources are not supplied. The upload script embeds login credentials and fixed destinations; do not copy those secrets, run the script as-is, or retain that deployment practice. Use a newly configured key-based transfer flow.
- The MAC-platform ZIP includes two upgrade PDFs and a nested update archive. The release note explicitly says the example update is not guaranteed stable. The nested archive contains board OS/boot images and Linux/Windows update scripts, not HDL. No update was performed.
- `sys/TF卡/TF.rar` contains a historical board boot/runtime filesystem snapshot: kernel/initramfs/device-tree/BOOT images, kernel module, FAST tools/headers/documentation, controller executable/configs and incidental Windows volume-index files. No Verilog path was present. Internal rootfs contents and executable behavior are outside this static source audit.

## 7. Missing implementation dependencies

The loose switch files instantiate **10 unresolved memory/FIFO type names at 18 source locations** in each variant. Repetition inside top-level instances increases the runtime instance count, especially in star.

| Type name | Observed intended dimensions | Used by |
|---|---|---|
| `mux_fifo_w134_d256` | 134 bits ×256 beats | MUX, RX_PROC |
| `mux_fifo_w1_d64` | 1 bit ×64 completion/events | MUX, RX_PROC, TX_PROC |
| `fifo_w48_d64` | 48 bits ×64 | TX_PROC timestamp response queue |
| `fifo_w54_d64` | 54 bits ×64 | TX_PROC key queue |
| `fifo_8_16` | 8 bits ×16 | addr_mgmt free packet IDs |
| `ram_134_2048` | 134 bits ×2,048 | data_ctrl packet storage |
| `q0fifo_9_16`, `q1fifo_9_16`, `q3fifo_9_16` | Three separate 9-bit ×16 FIFOs | MB TS-even, TS-odd, BE descriptors |
| `q2fifo_20_16` | 20 bits ×16 | MB reserved-rate/control descriptors |
| NIC `ram_128_32` | 128 bits ×32 | GCL storage |
| NIC `ram_128_64` | 128 bits ×64 | Two banks of eight four-word templates |

Dimensions are inferred from ports, addressing and instance names, and checked against the design documents where available. They are **not recovered XCI settings**. Reset behavior, read latency, first-word fall-through/show-ahead mode, full-depth count encoding and read-during-write behavior must be specified explicitly. Dummy black boxes may let a hierarchy pass, but cannot validate packet correctness.

The generic archived UM has **additional** dependencies (`fifo_134_1024`, `fifo_1_256`, `ram_32_256`, `fifo_134_128`, `fifo_16_1024`, `fifo_256_256`, `fifo_1024_256`, `ram_128_256`, `fifo_134_256`, `fifo_1_128`) and its external matcher. These are not interchangeable with the similarly named TSN-switch storage modules.

## 8. Rights, provenance and safe handling

`Readme.md:3–4` explicitly states that no repository license is specified and, without author permission, the code is for learning only. RTL headers reserve rights. Therefore **do not treat public availability as permission to ship a derived Verilog IP or redistribute vendor netlists**.

Some controller/FAST files carry GPL-2.0-or-later headers, while their `COPYING` files contain GPLv3 text. cJSON has a permissive MIT-style grant; QCustomPlot declares GPL-3.0-or-later/commercial terms. Review rights **per component and version**, including board netlists, firmware and third-party code. This report is an engineering provenance warning, not a legal opinion.

All bundled executables/deployment scripts were left unexecuted. Secrets in historical scripts/manuals are not reproduced here. For practical reuse, request explicit owner permissions, a matching source/build manifest, IP-generation settings, board constraints, kernel/driver sources and a defensible compliance test baseline.

## 9. Complete tracked-file ledger (461 original files)

Every path below is relative to the repository root. **RTL** refers to the detailed source explanation above; **generated** means build/IDE/debug output, not an additional hand-written implementation; **opaque** means no source-level behavioral claim is made. Empty `.keep`/readme files are explicitly identified. Repeated configuration/header files retain their own row because copies can drift.

### 9.1 Repository overview — 4 files

| # | Tracked path | Classification and exact role |
|---:|---|---|
| 1 | `FLOW_BLOCK_DIAGRAMS.md` | **existing report:** Pre-existing diagrams; not authoritative for topology-specific instantiated wiring or compliance |
| 2 | `README-Chinese.md` | **overview:** Original Chinese goals, directory explanation and demo-network description; goals are not conformance proof |
| 3 | `RTL_ARCHITECTURE_GUIDE.md` | **existing report:** Pre-existing architecture narrative; inaccurate file counts/unverified labels, superseded for verified findings by this audit |
| 4 | `Readme.md` | **overview/rights:** English translated overview; explicit learning-only/no-general-license warning at lines 3–4 |

### 9.2 Deployable demonstration bundles — 14 files

| # | Tracked path | Classification and exact role |
|---:|---|---|
| 5 | `bin/TSNNic/.keep` | **empty:** Directory placeholder |
| 6 | `bin/TSNNic/硬件/.keep` | **empty:** Directory placeholder |
| 7 | `bin/TSNNic/硬件/BOOT.bin` | **opaque firmware:** OpenBox/Zynq boot image for NIC/tester; not portable RTL and not independently rebuilt |
| 8 | `bin/TSNNic/软件/gcl.txt` | **configuration:** NIC/tester GUI gate-mask text (default open); not a switch TAS schedule |
| 9 | `bin/TSNNic/软件/tester_ui` | **opaque executable:** x86-64 prebuilt Qt UI application; source/binary build correspondence unverified; not executed |
| 10 | `bin/tsn_CNC/topology_info` | **configuration:** Static switch/host MAC, ID/role and topology/forwarding-route example for this deployment copy; not dynamic discovery |
| 11 | `bin/tsn_CNC/tsn_cnc` | **opaque executable:** x86-64 prebuilt controller/SDK application; source/binary build correspondence unverified; not executed |
| 12 | `bin/tsn_insight/TuoPu.jpg` | **image:** Topology/background diagram used by Insight UI; presentation asset, not connectivity inferred from RTL |
| 13 | `bin/tsn_insight/insight.jpg` | **image:** OpenTSN/TSNInsight title/logo banner; presentation asset, not architectural source |
| 14 | `bin/tsn_insight/tsn_insight` | **opaque executable:** x86-64 prebuilt Qt UI application; source/binary build correspondence unverified; not executed |
| 15 | `bin/tsn_switch/BOOT.bin` | **opaque firmware:** OpenBox/Zynq boot image for ring-switch bundle; not portable RTL and not independently rebuilt |
| 16 | `bin/tsn_switch/S99hnxs.sh` | **board startup script:** Configures board networking/loads driver and invokes board-ID setup in the switch bundle; inspect paths/permissions before use |
| 17 | `bin/tsn_switch/deviceID` | **configuration:** Local switch numeric ID used by startup register write; zero selects PTP master in RTL |
| 18 | `bin/tsn_switch/deviceID_config.sh` | **board setup script:** Reads deviceID and writes FAST configuration register using reg_rw; establishes local switch ID/PTP role |

### 9.3 Design and operation manuals — 4 files

| # | Tracked path | Classification and exact role |
|---:|---|---|
| 19 | `doc/操作手册/OpenTSN组网操作手册.pdf` | **operation manual:** Six-switch OpenBox demonstration wiring, boot/configuration/controller/UI use; includes unsafe legacy deployment practices |
| 20 | `doc/操作手册/TSNNic操作手册.pdf` | **operation manual:** Tester physical-port roles, GUI/configuration/GCL, generated headers and measurement displays |
| 21 | `doc/设计文档/TSNNic硬件设计文档.pdf` | **design manual:** NIC/tester LCM/PGM/statistics/sampling and RAM organization; checked against RTL |
| 22 | `doc/设计文档/TSNSwitch硬件设计文档.pdf` | **design manual:** Switch requirements, ring/non-ring architectures, PTP/ESW/EOS/GOE and custom management format; checked against RTL |

### 9.4 Hardware source and implementation outputs — 83 files

| # | Tracked path | Classification and exact role |
|---:|---|---|
| 23 | `src/硬件代码/bit流/OpenTSN.bit` | **opaque FPGA image:** Xilinx implementation bitstream; board/netlist-dependent, no reproducible source build established |
| 24 | `src/硬件代码/bit流/OpenTSN.ltx` | **generated debug data:** Vivado logic-analyzer/debug-probe mapping for the companion implementation; not functional source/timing evidence |
| 25 | `src/硬件代码/bit流/readme.txt` | **empty:** Empty file; no implementation or instructions |
| 26 | `src/硬件代码/tsn_nic/.keep` | **empty:** Directory placeholder |
| 27 | `src/硬件代码/tsn_nic/um_code/.keep` | **empty:** Directory placeholder |
| 28 | `src/硬件代码/tsn_nic/um_code/ARM.v` | **RTL:** Hand-written module `ARM`; detailed behavior, connections and limits in [§3/§4](#n-arm) |
| 29 | `src/硬件代码/tsn_nic/um_code/DRM.v` | **RTL:** Hand-written module `DRM`; detailed behavior, connections and limits in [§3/§4](#n-drm) |
| 30 | `src/硬件代码/tsn_nic/um_code/GCM.v` | **RTL:** Hand-written module `GCM`; detailed behavior, connections and limits in [§3/§4](#n-gcm) |
| 31 | `src/硬件代码/tsn_nic/um_code/LAU.v` | **RTL:** Hand-written module `LAU`; detailed behavior, connections and limits in [§3/§4](#n-lau) |
| 32 | `src/硬件代码/tsn_nic/um_code/LCM.v` | **RTL:** Hand-written module `LCM`; detailed behavior, connections and limits in [§3/§4](#n-lcm) |
| 33 | `src/硬件代码/tsn_nic/um_code/PGM.v` | **RTL:** Hand-written module `PGM`; detailed behavior, connections and limits in [§3/§4](#n-pgm) |
| 34 | `src/硬件代码/tsn_nic/um_code/PHE.v` | **RTL:** Hand-written module `PHE`; detailed behavior, connections and limits in [§3/§4](#n-phe) |
| 35 | `src/硬件代码/tsn_nic/um_code/PHU.v` | **RTL:** Hand-written module `PHU`; detailed behavior, connections and limits in [§3/§4](#n-phu) |
| 36 | `src/硬件代码/tsn_nic/um_code/TGR.v` | **RTL:** Hand-written module `TGR`; detailed behavior, connections and limits in [§3/§4](#n-tgr) |
| 37 | `src/硬件代码/tsn_nic/um_code/TSM.v` | **RTL:** Hand-written module `TSM`; detailed behavior, connections and limits in [§3/§4](#n-tsm) |
| 38 | `src/硬件代码/tsn_nic/um_code/UM.v` | **RTL:** Hand-written module `UM`; detailed behavior, connections and limits in [§3/§4](#n-um) |
| 39 | `src/硬件代码/tsn_nic/um_code/fsm.v` | **RTL:** Hand-written module `fsm`; detailed behavior, connections and limits in [§3/§4](#n-fsm) |
| 40 | `src/硬件代码/tsn_nic/um_code/ssm.v` | **RTL:** Hand-written module `ssm`; detailed behavior, connections and limits in [§3/§4](#n-ssm) |
| 41 | `src/硬件代码/tsn_nic/um_code/ssm_encap.v` | **RTL:** Hand-written module `ssm_encap`; detailed behavior, connections and limits in [§3/§4](#n-ssm_encap) |
| 42 | `src/硬件代码/tsn_nic/um_code/ssm_sample.v` | **RTL:** Hand-written module `ssm_sample`; detailed behavior, connections and limits in [§3/§4](#n-ssm_sample) |
| 43 | `src/硬件代码/tsn_switch/readme.txt` | **empty:** Empty file; no implementation or instructions |
| 44 | `src/硬件代码/tsn_switch/um_code/星形/BOOT.bin` | **opaque firmware:** OpenBox/Zynq boot image for star switch; not portable RTL and not independently rebuilt |
| 45 | `src/硬件代码/tsn_switch/um_code/星形/CYC_SYNC.v` | **RTL:** Hand-written module `CYC_SYNC`; detailed behavior, connections and limits in [§3/§4](#s-cyc_sync) |
| 46 | `src/硬件代码/tsn_switch/um_code/星形/DMUX.v` | **RTL:** Hand-written module `DMUX`; detailed behavior, connections and limits in [§3/§4](#s-dmux) |
| 47 | `src/硬件代码/tsn_switch/um_code/星形/MUX.v` | **RTL:** Hand-written module `MUX`; detailed behavior, connections and limits in [§3/§4](#s-mux) |
| 48 | `src/硬件代码/tsn_switch/um_code/星形/Manage_CTRL.v` | **RTL:** Hand-written module `Manage_CTRL`; detailed behavior, connections and limits in [§3/§4](#s-manage_ctrl) |
| 49 | `src/硬件代码/tsn_switch/um_code/星形/PTP.v` | **RTL:** Hand-written module `PTP`; detailed behavior, connections and limits in [§3/§4](#s-ptp) |
| 50 | `src/硬件代码/tsn_switch/um_code/星形/PTP_1588.v` | **RTL:** Hand-written module `PTP_1588`; detailed behavior, connections and limits in [§3/§4](#s-ptp_1588) |
| 51 | `src/硬件代码/tsn_switch/um_code/星形/PTP_CTRL.v` | **RTL:** Hand-written module `PTP_CTRL`; detailed behavior, connections and limits in [§3/§4](#s-ptp_ctrl) |
| 52 | `src/硬件代码/tsn_switch/um_code/星形/RX_PROC.v` | **RTL:** Hand-written module `RX_PROC`; detailed behavior, connections and limits in [§3/§4](#s-rx_proc) |
| 53 | `src/硬件代码/tsn_switch/um_code/星形/TX_PROC.v` | **RTL:** Hand-written module `TX_PROC`; detailed behavior, connections and limits in [§3/§4](#s-tx_proc) |
| 54 | `src/硬件代码/tsn_switch/um_code/星形/addr_mgmt.v` | **RTL:** Hand-written module `addr_mgmt`; detailed behavior, connections and limits in [§3/§4](#s-addr_mgmt) |
| 55 | `src/硬件代码/tsn_switch/um_code/星形/data_cache.v` | **RTL:** Hand-written module `data_cache`; detailed behavior, connections and limits in [§3/§4](#s-data_cache) |
| 56 | `src/硬件代码/tsn_switch/um_code/星形/data_ctrl.v` | **RTL:** Hand-written module `data_ctrl`; detailed behavior, connections and limits in [§3/§4](#s-data_ctrl) |
| 57 | `src/硬件代码/tsn_switch/um_code/星形/ebm.v` | **RTL:** Hand-written module `ebm`; detailed behavior, connections and limits in [§3/§4](#s-ebm) |
| 58 | `src/硬件代码/tsn_switch/um_code/星形/eos.v` | **RTL:** Hand-written module `eos`; detailed behavior, connections and limits in [§3/§4](#s-eos) |
| 59 | `src/硬件代码/tsn_switch/um_code/星形/esw.v` | **RTL:** Hand-written module `esw`; detailed behavior, connections and limits in [§3/§4](#s-esw) |
| 60 | `src/硬件代码/tsn_switch/um_code/星形/gc.v` | **RTL:** Hand-written module `gc`; detailed behavior, connections and limits in [§3/§4](#s-gc) |
| 61 | `src/硬件代码/tsn_switch/um_code/星形/goe.v` | **RTL:** Hand-written module `goe`; detailed behavior, connections and limits in [§3/§4](#s-goe) |
| 62 | `src/硬件代码/tsn_switch/um_code/星形/ibm.v` | **RTL:** Hand-written module `ibm`; detailed behavior, connections and limits in [§3/§4](#s-ibm) |
| 63 | `src/硬件代码/tsn_switch/um_code/星形/lcm.v` | **RTL:** Hand-written module `lcm`; detailed behavior, connections and limits in [§3/§4](#s-lcm) |
| 64 | `src/硬件代码/tsn_switch/um_code/星形/lreport.v` | **RTL:** Hand-written module `lreport`; detailed behavior, connections and limits in [§3/§4](#s-lreport) |
| 65 | `src/硬件代码/tsn_switch/um_code/星形/lupdate.v` | **RTL:** Hand-written module `lupdate`; detailed behavior, connections and limits in [§3/§4](#s-lupdate) |
| 66 | `src/硬件代码/tsn_switch/um_code/星形/mb.v` | **RTL:** Hand-written module `mb`; detailed behavior, connections and limits in [§3/§4](#s-mb) |
| 67 | `src/硬件代码/tsn_switch/um_code/星形/pac.v` | **RTL:** Hand-written module `pac`; detailed behavior, connections and limits in [§3/§4](#s-pac) |
| 68 | `src/硬件代码/tsn_switch/um_code/星形/pfw.v` | **RTL:** Hand-written module `pfw`; detailed behavior, connections and limits in [§3/§4](#s-pfw) |
| 69 | `src/硬件代码/tsn_switch/um_code/星形/pke.v` | **RTL:** Hand-written module `pke`; detailed behavior, connections and limits in [§3/§4](#s-pke) |
| 70 | `src/硬件代码/tsn_switch/um_code/星形/qs.v` | **RTL:** Hand-written module `qs`; detailed behavior, connections and limits in [§3/§4](#s-qs) |
| 71 | `src/硬件代码/tsn_switch/um_code/星形/sync_sig.v` | **RTL:** Hand-written module `sync_sig`; detailed behavior, connections and limits in [§3/§4](#s-sync_sig) |
| 72 | `src/硬件代码/tsn_switch/um_code/星形/ts.v` | **RTL:** Hand-written module `ts`; detailed behavior, connections and limits in [§3/§4](#s-ts) |
| 73 | `src/硬件代码/tsn_switch/um_code/星形/um.v` | **RTL:** Hand-written module `um`; detailed behavior, connections and limits in [§3/§4](#s-um) |
| 74 | `src/硬件代码/tsn_switch/um_code/星形/zynq_tte_wrapper.bit` | **opaque FPGA image:** Xilinx implementation bitstream; board/netlist-dependent, no reproducible source build established |
| 75 | `src/硬件代码/tsn_switch/um_code/星形/zynq_tte_wrapper.ltx` | **generated debug data:** Vivado logic-analyzer/debug-probe mapping for the companion implementation; not functional source/timing evidence |
| 76 | `src/硬件代码/tsn_switch/um_code/环形/CYC_SYNC.v` | **RTL:** Hand-written module `CYC_SYNC`; detailed behavior, connections and limits in [§3/§4](#r-cyc_sync) |
| 77 | `src/硬件代码/tsn_switch/um_code/环形/DMUX.v` | **RTL:** Hand-written module `DMUX`; detailed behavior, connections and limits in [§3/§4](#r-dmux) |
| 78 | `src/硬件代码/tsn_switch/um_code/环形/MUX.v` | **RTL:** Hand-written module `MUX`; detailed behavior, connections and limits in [§3/§4](#r-mux) |
| 79 | `src/硬件代码/tsn_switch/um_code/环形/Manage_CTRL.v` | **RTL:** Hand-written module `Manage_CTRL`; detailed behavior, connections and limits in [§3/§4](#r-manage_ctrl) |
| 80 | `src/硬件代码/tsn_switch/um_code/环形/PTP.v` | **RTL:** Hand-written module `PTP`; detailed behavior, connections and limits in [§3/§4](#r-ptp) |
| 81 | `src/硬件代码/tsn_switch/um_code/环形/PTP_1588.v` | **RTL:** Hand-written module `PTP_1588`; detailed behavior, connections and limits in [§3/§4](#r-ptp_1588) |
| 82 | `src/硬件代码/tsn_switch/um_code/环形/PTP_CTRL.v` | **RTL:** Hand-written module `PTP_CTRL`; detailed behavior, connections and limits in [§3/§4](#r-ptp_ctrl) |
| 83 | `src/硬件代码/tsn_switch/um_code/环形/RX_PROC.v` | **RTL:** Hand-written module `RX_PROC`; detailed behavior, connections and limits in [§3/§4](#r-rx_proc) |
| 84 | `src/硬件代码/tsn_switch/um_code/环形/TX_PROC.v` | **RTL:** Hand-written module `TX_PROC`; detailed behavior, connections and limits in [§3/§4](#r-tx_proc) |
| 85 | `src/硬件代码/tsn_switch/um_code/环形/addr_mgmt.v` | **RTL:** Hand-written module `addr_mgmt`; detailed behavior, connections and limits in [§3/§4](#r-addr_mgmt) |
| 86 | `src/硬件代码/tsn_switch/um_code/环形/data_cache.v` | **RTL:** Hand-written module `data_cache`; detailed behavior, connections and limits in [§3/§4](#r-data_cache) |
| 87 | `src/硬件代码/tsn_switch/um_code/环形/data_ctrl.v` | **RTL:** Hand-written module `data_ctrl`; detailed behavior, connections and limits in [§3/§4](#r-data_ctrl) |
| 88 | `src/硬件代码/tsn_switch/um_code/环形/ebm.v` | **RTL:** Hand-written module `ebm`; detailed behavior, connections and limits in [§3/§4](#r-ebm) |
| 89 | `src/硬件代码/tsn_switch/um_code/环形/eos.v` | **RTL:** Hand-written module `eos`; detailed behavior, connections and limits in [§3/§4](#r-eos) |
| 90 | `src/硬件代码/tsn_switch/um_code/环形/esw.v` | **RTL:** Hand-written module `esw`; detailed behavior, connections and limits in [§3/§4](#r-esw) |
| 91 | `src/硬件代码/tsn_switch/um_code/环形/gc.v` | **RTL:** Hand-written module `gc`; detailed behavior, connections and limits in [§3/§4](#r-gc) |
| 92 | `src/硬件代码/tsn_switch/um_code/环形/goe.v` | **RTL:** Hand-written module `goe`; detailed behavior, connections and limits in [§3/§4](#r-goe) |
| 93 | `src/硬件代码/tsn_switch/um_code/环形/ibm.v` | **RTL:** Hand-written module `ibm`; detailed behavior, connections and limits in [§3/§4](#r-ibm) |
| 94 | `src/硬件代码/tsn_switch/um_code/环形/lcm.v` | **RTL:** Hand-written module `lcm`; detailed behavior, connections and limits in [§3/§4](#r-lcm) |
| 95 | `src/硬件代码/tsn_switch/um_code/环形/lreport.v` | **RTL:** Hand-written module `lreport`; detailed behavior, connections and limits in [§3/§4](#r-lreport) |
| 96 | `src/硬件代码/tsn_switch/um_code/环形/lupdate.v` | **RTL:** Hand-written module `lupdate`; detailed behavior, connections and limits in [§3/§4](#r-lupdate) |
| 97 | `src/硬件代码/tsn_switch/um_code/环形/mb.v` | **RTL:** Hand-written module `mb`; detailed behavior, connections and limits in [§3/§4](#r-mb) |
| 98 | `src/硬件代码/tsn_switch/um_code/环形/pac.v` | **RTL:** Hand-written module `pac`; detailed behavior, connections and limits in [§3/§4](#r-pac) |
| 99 | `src/硬件代码/tsn_switch/um_code/环形/pfw.v` | **RTL:** Hand-written module `pfw`; detailed behavior, connections and limits in [§3/§4](#r-pfw) |
| 100 | `src/硬件代码/tsn_switch/um_code/环形/ping_cnt.v` | **RTL:** Hand-written module `ping_cnt`; detailed behavior, connections and limits in [§3/§4](#r-ping_cnt) |
| 101 | `src/硬件代码/tsn_switch/um_code/环形/pke.v` | **RTL:** Hand-written module `pke`; detailed behavior, connections and limits in [§3/§4](#r-pke) |
| 102 | `src/硬件代码/tsn_switch/um_code/环形/qs.v` | **RTL:** Hand-written module `qs`; detailed behavior, connections and limits in [§3/§4](#r-qs) |
| 103 | `src/硬件代码/tsn_switch/um_code/环形/sync_sig.v` | **RTL:** Hand-written module `sync_sig`; detailed behavior, connections and limits in [§3/§4](#r-sync_sig) |
| 104 | `src/硬件代码/tsn_switch/um_code/环形/ts.v` | **RTL:** Hand-written module `ts`; detailed behavior, connections and limits in [§3/§4](#r-ts) |
| 105 | `src/硬件代码/tsn_switch/um_code/环形/um.v` | **RTL:** Hand-written module `um`; detailed behavior, connections and limits in [§3/§4](#r-um) |

### 9.5 TSNLight controller/SDK tree — 293 files

| # | Tracked path | Classification and exact role |
|---:|---|---|
| 106 | `src/软件代码/TSNLight/AUTHORS` | **empty:** Empty file; no implementation or instructions |
| 107 | `src/软件代码/TSNLight/COPYING` | **license text:** GPL version 3 text; source headers often say GPL-2-or-later, requiring per-component rights reconciliation |
| 108 | `src/软件代码/TSNLight/ChangeLog` | **project documentation:** Historical ChangeLog for TSNLight; boilerplate/legacy notes, not source-to-binary or standards test evidence |
| 109 | `src/软件代码/TSNLight/Debug/.lineno` | **empty:** Empty file; no implementation or instructions |
| 110 | `src/软件代码/TSNLight/Debug/Makefile` | **generated Makefile:** Configured debug-build make rules with historical host paths; derive from maintained build inputs instead |
| 111 | `src/软件代码/TSNLight/Debug/config.h` | **generated configuration:** Autoconf output for a historical local debug configuration; regenerate for the target |
| 112 | `src/软件代码/TSNLight/Debug/config.log` | **generated build state:** Historical Autotools debug configuration/log/helper/stamp; machine-specific, not an authoritative build recipe |
| 113 | `src/软件代码/TSNLight/Debug/config.status` | **generated build state:** Historical Autotools debug configuration/log/helper/stamp; machine-specific, not an authoritative build recipe |
| 114 | `src/软件代码/TSNLight/Debug/include/Makefile` | **generated Makefile:** Configured debug-build make rules with historical host paths; derive from maintained build inputs instead |
| 115 | `src/软件代码/TSNLight/Debug/lib/Makefile` | **generated Makefile:** Configured debug-build make rules with historical host paths; derive from maintained build inputs instead |
| 116 | `src/软件代码/TSNLight/Debug/lib/libjson/.deps/cJSON.Po` | **generated dependencies:** Compiler/Automake dependency list for cJSON; not source or a runnable test |
| 117 | `src/软件代码/TSNLight/Debug/lib/libjson/Makefile` | **generated Makefile:** Configured debug-build make rules with historical host paths; derive from maintained build inputs instead |
| 118 | `src/软件代码/TSNLight/Debug/lib/libnorthio/.deps/main_northio.Po` | **generated dependencies:** Compiler/Automake dependency list for main_northio; not source or a runnable test |
| 119 | `src/软件代码/TSNLight/Debug/lib/libnorthio/.deps/north_io.Po` | **generated dependencies:** Compiler/Automake dependency list for north_io; not source or a runnable test |
| 120 | `src/软件代码/TSNLight/Debug/lib/libnorthio/Makefile` | **generated Makefile:** Configured debug-build make rules with historical host paths; derive from maintained build inputs instead |
| 121 | `src/软件代码/TSNLight/Debug/lib/libnorthio/test_northio` | **opaque executable:** x86-64 prebuilt manual module test; source/binary build correspondence unverified; not executed |
| 122 | `src/软件代码/TSNLight/Debug/lib/libreserve/.deps/main_reserve.Po` | **generated dependencies:** Compiler/Automake dependency list for main_reserve; not source or a runnable test |
| 123 | `src/软件代码/TSNLight/Debug/lib/libreserve/.deps/reserve_mgr.Po` | **generated dependencies:** Compiler/Automake dependency list for reserve_mgr; not source or a runnable test |
| 124 | `src/软件代码/TSNLight/Debug/lib/libreserve/Makefile` | **generated Makefile:** Configured debug-build make rules with historical host paths; derive from maintained build inputs instead |
| 125 | `src/软件代码/TSNLight/Debug/lib/libreserve/test_reserve` | **opaque executable:** x86-64 prebuilt manual module test; source/binary build correspondence unverified; not executed |
| 126 | `src/软件代码/TSNLight/Debug/lib/libresource/.deps/main_resource.Po` | **generated dependencies:** Compiler/Automake dependency list for main_resource; not source or a runnable test |
| 127 | `src/软件代码/TSNLight/Debug/lib/libresource/.deps/resource_mgr.Po` | **generated dependencies:** Compiler/Automake dependency list for resource_mgr; not source or a runnable test |
| 128 | `src/软件代码/TSNLight/Debug/lib/libresource/Makefile` | **generated Makefile:** Configured debug-build make rules with historical host paths; derive from maintained build inputs instead |
| 129 | `src/软件代码/TSNLight/Debug/lib/libresource/test_resource` | **opaque executable:** x86-64 prebuilt manual module test; source/binary build correspondence unverified; not executed |
| 130 | `src/软件代码/TSNLight/Debug/lib/libsched/.deps/flow_config.Po` | **generated dependencies:** Compiler/Automake dependency list for flow_config; not source or a runnable test |
| 131 | `src/软件代码/TSNLight/Debug/lib/libsched/.deps/flow_reorder.Po` | **generated dependencies:** Compiler/Automake dependency list for flow_reorder; not source or a runnable test |
| 132 | `src/软件代码/TSNLight/Debug/lib/libsched/.deps/flow_sched.Po` | **generated dependencies:** Compiler/Automake dependency list for flow_sched; not source or a runnable test |
| 133 | `src/软件代码/TSNLight/Debug/lib/libsched/.deps/global_sched.Po` | **generated dependencies:** Compiler/Automake dependency list for global_sched; not source or a runnable test |
| 134 | `src/软件代码/TSNLight/Debug/lib/libsched/.deps/main_sched.Po` | **generated dependencies:** Compiler/Automake dependency list for main_sched; not source or a runnable test |
| 135 | `src/软件代码/TSNLight/Debug/lib/libsched/.deps/path_compute.Po` | **generated dependencies:** Compiler/Automake dependency list for path_compute; not source or a runnable test |
| 136 | `src/软件代码/TSNLight/Debug/lib/libsched/Makefile` | **generated Makefile:** Configured debug-build make rules with historical host paths; derive from maintained build inputs instead |
| 137 | `src/软件代码/TSNLight/Debug/lib/libsched/test_sched` | **opaque executable:** x86-64 prebuilt manual module test; source/binary build correspondence unverified; not executed |
| 138 | `src/软件代码/TSNLight/Debug/lib/libsouthio/.deps/main_southio.Po` | **generated dependencies:** Compiler/Automake dependency list for main_southio; not source or a runnable test |
| 139 | `src/软件代码/TSNLight/Debug/lib/libsouthio/.deps/south_io.Po` | **generated dependencies:** Compiler/Automake dependency list for south_io; not source or a runnable test |
| 140 | `src/软件代码/TSNLight/Debug/lib/libsouthio/Makefile` | **generated Makefile:** Configured debug-build make rules with historical host paths; derive from maintained build inputs instead |
| 141 | `src/软件代码/TSNLight/Debug/lib/libstate/.deps/main_state.Po` | **generated dependencies:** Compiler/Automake dependency list for main_state; not source or a runnable test |
| 142 | `src/软件代码/TSNLight/Debug/lib/libstate/.deps/state_mgr.Po` | **generated dependencies:** Compiler/Automake dependency list for state_mgr; not source or a runnable test |
| 143 | `src/软件代码/TSNLight/Debug/lib/libstate/Makefile` | **generated Makefile:** Configured debug-build make rules with historical host paths; derive from maintained build inputs instead |
| 144 | `src/软件代码/TSNLight/Debug/lib/libstate/test_state` | **opaque executable:** x86-64 prebuilt manual module test; source/binary build correspondence unverified; not executed |
| 145 | `src/软件代码/TSNLight/Debug/lib/libtool/.deps/tsn_tool.Po` | **generated dependencies:** Compiler/Automake dependency list for tsn_tool; not source or a runnable test |
| 146 | `src/软件代码/TSNLight/Debug/lib/libtool/Makefile` | **generated Makefile:** Configured debug-build make rules with historical host paths; derive from maintained build inputs instead |
| 147 | `src/软件代码/TSNLight/Debug/lib/libtopology/.deps/main_topology.Po` | **generated dependencies:** Compiler/Automake dependency list for main_topology; not source or a runnable test |
| 148 | `src/软件代码/TSNLight/Debug/lib/libtopology/.deps/topology_mgr.Po` | **generated dependencies:** Compiler/Automake dependency list for topology_mgr; not source or a runnable test |
| 149 | `src/软件代码/TSNLight/Debug/lib/libtopology/Makefile` | **generated Makefile:** Configured debug-build make rules with historical host paths; derive from maintained build inputs instead |
| 150 | `src/软件代码/TSNLight/Debug/lib/libtopology/test_topology` | **opaque executable:** x86-64 prebuilt manual module test; source/binary build correspondence unverified; not executed |
| 151 | `src/软件代码/TSNLight/Debug/libtool` | **generated build state:** Historical Autotools debug configuration/log/helper/stamp; machine-specific, not an authoritative build recipe |
| 152 | `src/软件代码/TSNLight/Debug/po/Makefile` | **generated Makefile:** Configured debug-build make rules with historical host paths; derive from maintained build inputs instead |
| 153 | `src/软件代码/TSNLight/Debug/po/Makefile.in` | **generated localization:** Historical gettext/localization build input/output for debug build |
| 154 | `src/软件代码/TSNLight/Debug/po/POTFILES` | **empty:** Empty file; no implementation or instructions |
| 155 | `src/软件代码/TSNLight/Debug/po/stamp-it` | **empty:** Empty file; no implementation or instructions |
| 156 | `src/软件代码/TSNLight/Debug/src/.deps/main.Po` | **generated dependencies:** Compiler/Automake dependency list for main; not source or a runnable test |
| 157 | `src/软件代码/TSNLight/Debug/src/Makefile` | **generated Makefile:** Configured debug-build make rules with historical host paths; derive from maintained build inputs instead |
| 158 | `src/软件代码/TSNLight/Debug/stamp-h1` | **generated build state:** Historical Autotools debug configuration/log/helper/stamp; machine-specific, not an authoritative build recipe |
| 159 | `src/软件代码/TSNLight/INSTALL` | **project documentation:** Historical INSTALL for TSNLight; boilerplate/legacy notes, not source-to-binary or standards test evidence |
| 160 | `src/软件代码/TSNLight/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 161 | `src/软件代码/TSNLight/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 162 | `src/软件代码/TSNLight/NEWS` | **empty:** Empty file; no implementation or instructions |
| 163 | `src/软件代码/TSNLight/README` | **project documentation:** Historical README for TSNLight; boilerplate/legacy notes, not source-to-binary or standards test evidence |
| 164 | `src/软件代码/TSNLight/aclocal.m4` | **generated build macros:** Collected Autoconf/Automake/libtool macros |
| 165 | `src/软件代码/TSNLight/autogen.sh` | **build bootstrap:** Regenerates historical Autotools/gettext project inputs; inspect tool-version dependencies |
| 166 | `src/软件代码/TSNLight/compile` | **build helper:** Standard Autotools compiler/platform/dependency/install/libtool helper; no TSN data/control logic |
| 167 | `src/软件代码/TSNLight/config.guess` | **build helper:** Standard Autotools compiler/platform/dependency/install/libtool helper; no TSN data/control logic |
| 168 | `src/软件代码/TSNLight/config.h.in` | **generated build template:** Autoconf configuration-header template |
| 169 | `src/软件代码/TSNLight/config.sub` | **build helper:** Standard Autotools compiler/platform/dependency/install/libtool helper; no TSN data/control logic |
| 170 | `src/软件代码/TSNLight/configure` | **generated configure:** Autoconf-generated configure script; not a verified complete build by itself |
| 171 | `src/软件代码/TSNLight/configure.ac` | **build input:** Autoconf project/dependency/subdirectory configuration; historical Anjuta/Automake/libtool setup |
| 172 | `src/软件代码/TSNLight/depcomp` | **build helper:** Standard Autotools compiler/platform/dependency/install/libtool helper; no TSN data/control logic |
| 173 | `src/软件代码/TSNLight/fast-0.4.4/.anjuta/default.profile` | **IDE state:** Anjuta project/session/symbol database or layout; not implementation or reproducible build evidence |
| 174 | `src/软件代码/TSNLight/fast-0.4.4/.anjuta/session/anjuta.session` | **IDE state:** Anjuta project/session/symbol database or layout; not implementation or reproducible build evidence |
| 175 | `src/软件代码/TSNLight/fast-0.4.4/.anjuta/session/dock-layout.xml` | **IDE state:** Anjuta project/session/symbol database or layout; not implementation or reproducible build evidence |
| 176 | `src/软件代码/TSNLight/fast-0.4.4/.anjuta_sym_db.db` | **IDE state:** Anjuta project/session/symbol database or layout; not implementation or reproducible build evidence |
| 177 | `src/软件代码/TSNLight/fast-0.4.4/AUTHORS` | **project documentation:** Historical AUTHORS for FAST SDK; boilerplate/legacy notes, not source-to-binary or standards test evidence |
| 178 | `src/软件代码/TSNLight/fast-0.4.4/COPYING` | **license text:** GPL version 3 text; source headers often say GPL-2-or-later, requiring per-component rights reconciliation |
| 179 | `src/软件代码/TSNLight/fast-0.4.4/ChangeLog` | **project documentation:** Historical ChangeLog for FAST SDK; boilerplate/legacy notes, not source-to-binary or standards test evidence |
| 180 | `src/软件代码/TSNLight/fast-0.4.4/INSTALL` | **project documentation:** Historical INSTALL for FAST SDK; boilerplate/legacy notes, not source-to-binary or standards test evidence |
| 181 | `src/软件代码/TSNLight/fast-0.4.4/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 182 | `src/软件代码/TSNLight/fast-0.4.4/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 183 | `src/软件代码/TSNLight/fast-0.4.4/NEWS` | **project documentation:** Historical NEWS for FAST SDK; boilerplate/legacy notes, not source-to-binary or standards test evidence |
| 184 | `src/软件代码/TSNLight/fast-0.4.4/README` | **project documentation:** Historical README for FAST SDK; boilerplate/legacy notes, not source-to-binary or standards test evidence |
| 185 | `src/软件代码/TSNLight/fast-0.4.4/aclocal.m4` | **generated build macros:** Collected Autoconf/Automake/libtool macros |
| 186 | `src/软件代码/TSNLight/fast-0.4.4/app/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 187 | `src/软件代码/TSNLight/fast-0.4.4/app/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 188 | `src/软件代码/TSNLight/fast-0.4.4/app/ams/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 189 | `src/软件代码/TSNLight/fast-0.4.4/app/ams/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 190 | `src/软件代码/TSNLight/fast-0.4.4/app/ams/main_delay_ams.c` | **source:** AMS delay-measurement example: constructs packets and runs hardware-timed tests |
| 191 | `src/软件代码/TSNLight/fast-0.4.4/app/l2switch/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 192 | `src/软件代码/TSNLight/fast-0.4.4/app/l2switch/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 193 | `src/软件代码/TSNLight/fast-0.4.4/app/l2switch/main_l2switch.c` | **source:** Generic FAST Layer-2 switching demonstration/application, not TSN switch RTL |
| 194 | `src/软件代码/TSNLight/fast-0.4.4/app/l3route/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 195 | `src/软件代码/TSNLight/fast-0.4.4/app/l3route/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 196 | `src/软件代码/TSNLight/fast-0.4.4/app/l3route/main_l3route.c` | **source:** Skeletal FAST Layer-3 routing example/initialization, not a complete TSN-aware router |
| 197 | `src/软件代码/TSNLight/fast-0.4.4/app/openflow/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 198 | `src/软件代码/TSNLight/fast-0.4.4/app/openflow/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 199 | `src/软件代码/TSNLight/fast-0.4.4/app/openflow/main_xofp.c` | **source:** OpenFlow application entry; starts FAST OpenFlow library agent |
| 200 | `src/软件代码/TSNLight/fast-0.4.4/compile` | **build helper:** Standard Autotools compiler/platform/dependency/install/libtool helper; no TSN data/control logic |
| 201 | `src/软件代码/TSNLight/fast-0.4.4/config.guess` | **build helper:** Standard Autotools compiler/platform/dependency/install/libtool helper; no TSN data/control logic |
| 202 | `src/软件代码/TSNLight/fast-0.4.4/config.h.in` | **generated build template:** Autoconf configuration-header template |
| 203 | `src/软件代码/TSNLight/fast-0.4.4/config.sub` | **build helper:** Standard Autotools compiler/platform/dependency/install/libtool helper; no TSN data/control logic |
| 204 | `src/软件代码/TSNLight/fast-0.4.4/configure` | **generated configure:** Autoconf-generated configure script; not a verified complete build by itself |
| 205 | `src/软件代码/TSNLight/fast-0.4.4/configure.ac` | **build input:** Autoconf project/dependency/subdirectory configuration; historical Anjuta/Automake/libtool setup |
| 206 | `src/软件代码/TSNLight/fast-0.4.4/depcomp` | **build helper:** Standard Autotools compiler/platform/dependency/install/libtool helper; no TSN data/control logic |
| 207 | `src/软件代码/TSNLight/fast-0.4.4/fast-0.4.4.anjuta` | **IDE state:** Anjuta project/session/symbol database or layout; not implementation or reproducible build evidence |
| 208 | `src/软件代码/TSNLight/fast-0.4.4/include/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 209 | `src/软件代码/TSNLight/fast-0.4.4/include/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 210 | `src/软件代码/TSNLight/fast-0.4.4/include/fast.h` | **header:** FAST SDK umbrella API; includes device, packet, rule, register and UA interfaces |
| 211 | `src/软件代码/TSNLight/fast-0.4.4/include/fast_err.h` | **header:** FAST error/status-number definitions |
| 212 | `src/软件代码/TSNLight/fast-0.4.4/include/fast_struct.h` | **header:** FAST packet metadata, control transactions, flow keys and rule structure layouts; board ABI, not portable TSN stream objects |
| 213 | `src/软件代码/TSNLight/fast-0.4.4/include/fast_sys_dev.h` | **header:** FAST platform/device-selection and build-time hardware definitions |
| 214 | `src/软件代码/TSNLight/fast-0.4.4/include/fast_type.h` | **header:** FAST fixed-width integer/basic type aliases |
| 215 | `src/软件代码/TSNLight/fast-0.4.4/include/fast_vaddr.h` | **header:** FAST hardware virtual/register address map |
| 216 | `src/软件代码/TSNLight/fast-0.4.4/include/fast_version.h` | **header:** SDK/library and platform version constants |
| 217 | `src/软件代码/TSNLight/fast-0.4.4/include/netmagic08.h` | **header:** Alternative NetMagic08 platform register/constants header |
| 218 | `src/软件代码/TSNLight/fast-0.4.4/include/openboxS28.h` | **header:** Alternative OpenBox-S28 platform register/constants header; not the S4 TSN implementation |
| 219 | `src/软件代码/TSNLight/fast-0.4.4/include/openboxS4.h` | **header:** OpenBox-S4-specific register/base-address and hardware constants |
| 220 | `src/软件代码/TSNLight/fast-0.4.4/include/xdl_debug.h` | **header:** FAST debug-target placeholder register map (mostly zero addresses, rule count 16), not a functional board map |
| 221 | `src/软件代码/TSNLight/fast-0.4.4/install-sh` | **build helper:** Standard Autotools compiler/platform/dependency/install/libtool helper; no TSN data/control logic |
| 222 | `src/软件代码/TSNLight/fast-0.4.4/lib/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 223 | `src/软件代码/TSNLight/fast-0.4.4/lib/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 224 | `src/软件代码/TSNLight/fast-0.4.4/lib/libams/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 225 | `src/软件代码/TSNLight/fast-0.4.4/lib/libams/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 226 | `src/软件代码/TSNLight/fast-0.4.4/lib/libams/main_libams.c` | **source:** AMS hardware timed-packet measurement setup/control and delay calculation |
| 227 | `src/软件代码/TSNLight/fast-0.4.4/lib/libofp/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 228 | `src/软件代码/TSNLight/fast-0.4.4/lib/libofp/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 229 | `src/软件代码/TSNLight/fast-0.4.4/lib/libofp/main_libofp.c` | **source:** FAST OpenFlow agent: controller messages, rule mapping, packet-in/out, pcap, port state/statistics |
| 230 | `src/软件代码/TSNLight/fast-0.4.4/lib/libofp/main_libofp.h` | **header:** OpenFlow-agent internal structures, ports, rules, capture and debug declarations |
| 231 | `src/软件代码/TSNLight/fast-0.4.4/lib/libofp/md5.c` | **source:** Bundled MD5 digest algorithm implementation for SDK support; not a secure management protocol |
| 232 | `src/软件代码/TSNLight/fast-0.4.4/lib/libofp/md5.h` | **header:** MD5 context, round macros and digest API used by FAST OpenFlow support |
| 233 | `src/软件代码/TSNLight/fast-0.4.4/lib/libofp/ofp_v4.h` | **header:** Bundled OpenFlow wire protocol v4 message/enum/structure definitions; not TSN configuration standard support |
| 234 | `src/软件代码/TSNLight/fast-0.4.4/lib/libreg/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 235 | `src/软件代码/TSNLight/fast-0.4.4/lib/libreg/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 236 | `src/软件代码/TSNLight/fast-0.4.4/lib/libreg/main_libreg.c` | **source:** FAST privileged /dev/mem register mapping and board-specific register read/write implementation |
| 237 | `src/软件代码/TSNLight/fast-0.4.4/lib/librule/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 238 | `src/软件代码/TSNLight/fast-0.4.4/lib/librule/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 239 | `src/软件代码/TSNLight/fast-0.4.4/lib/librule/main_librule.c` | **source:** FAST software rule lookup and hardware rule/action programming; generic pipeline, not EOS shaping |
| 240 | `src/软件代码/TSNLight/fast-0.4.4/lib/libua/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 241 | `src/软件代码/TSNLight/fast-0.4.4/lib/libua/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 242 | `src/软件代码/TSNLight/fast-0.4.4/lib/libua/main_libua.c` | **source:** FAST user-agent Netlink/proc-file registration, send/receive callbacks and control-transaction ABI |
| 243 | `src/软件代码/TSNLight/fast-0.4.4/ltmain.sh` | **build helper:** Standard Autotools compiler/platform/dependency/install/libtool helper; no TSN data/control logic |
| 244 | `src/软件代码/TSNLight/fast-0.4.4/missing` | **build helper:** Standard Autotools compiler/platform/dependency/install/libtool helper; no TSN data/control logic |
| 245 | `src/软件代码/TSNLight/fast-0.4.4/src/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 246 | `src/软件代码/TSNLight/fast-0.4.4/src/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 247 | `src/软件代码/TSNLight/fast-0.4.4/src/main.c` | **source:** FAST SDK top-level setup/launcher/tool dispatch entry |
| 248 | `src/软件代码/TSNLight/fast-0.4.4/tools/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 249 | `src/软件代码/TSNLight/fast-0.4.4/tools/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 250 | `src/软件代码/TSNLight/fast-0.4.4/tools/ctl_rw/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 251 | `src/软件代码/TSNLight/fast-0.4.4/tools/ctl_rw/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 252 | `src/软件代码/TSNLight/fast-0.4.4/tools/ctl_rw/main_ctl_rw.c` | **source:** Command-line FAST control-transaction/register read/write tool |
| 253 | `src/软件代码/TSNLight/fast-0.4.4/tools/debug/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 254 | `src/软件代码/TSNLight/fast-0.4.4/tools/debug/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 255 | `src/软件代码/TSNLight/fast-0.4.4/tools/debug/main_debug.c` | **source:** Command-line FAST hardware/SDK debugging tool |
| 256 | `src/软件代码/TSNLight/fast-0.4.4/tools/mem_rw/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 257 | `src/软件代码/TSNLight/fast-0.4.4/tools/mem_rw/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 258 | `src/软件代码/TSNLight/fast-0.4.4/tools/mem_rw/main_mem_rw.c` | **source:** Command-line raw hardware memory/register read/write tool; can alter board state |
| 259 | `src/软件代码/TSNLight/fast-0.4.4/tools/port_counts/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 260 | `src/软件代码/TSNLight/fast-0.4.4/tools/port_counts/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 261 | `src/软件代码/TSNLight/fast-0.4.4/tools/port_counts/main_port_counts.c` | **source:** Command-line per-port hardware packet/counter query tool |
| 262 | `src/软件代码/TSNLight/fast-0.4.4/tools/port_status/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 263 | `src/软件代码/TSNLight/fast-0.4.4/tools/port_status/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 264 | `src/软件代码/TSNLight/fast-0.4.4/tools/port_status/main_port_status.c` | **source:** Command-line hardware link/port status query tool |
| 265 | `src/软件代码/TSNLight/fast-0.4.4/tools/reg_rw/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 266 | `src/软件代码/TSNLight/fast-0.4.4/tools/reg_rw/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 267 | `src/软件代码/TSNLight/fast-0.4.4/tools/reg_rw/main_reg_rw.c` | **source:** Command-line FAST register access tool; required by board-ID initialization scripts |
| 268 | `src/软件代码/TSNLight/fast-0.4.4/tools/rule_rw/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 269 | `src/软件代码/TSNLight/fast-0.4.4/tools/rule_rw/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 270 | `src/软件代码/TSNLight/fast-0.4.4/tools/rule_rw/main_rule.c` | **source:** Command-line generic FAST match/action rule table access tool |
| 271 | `src/软件代码/TSNLight/fast-0.4.4/tools/ua_fwd/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 272 | `src/软件代码/TSNLight/fast-0.4.4/tools/ua_fwd/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 273 | `src/软件代码/TSNLight/fast-0.4.4/tools/ua_fwd/main_ua_fwd.c` | **source:** FAST UA forwarding example/tool for user-agent packet dispatch |
| 274 | `src/软件代码/TSNLight/fast-0.4.4/tools/version/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 275 | `src/软件代码/TSNLight/fast-0.4.4/tools/version/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 276 | `src/软件代码/TSNLight/fast-0.4.4/tools/version/main_version.c` | **source:** Command-line SDK/hardware version query |
| 277 | `src/软件代码/TSNLight/include/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 278 | `src/软件代码/TSNLight/include/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 279 | `src/软件代码/TSNLight/include/ant_driver.h` | **header:** Tester/ANT packet-generation and receive data types/parameters |
| 280 | `src/软件代码/TSNLight/include/fast.h` | **header:** FAST SDK umbrella API; includes device, packet, rule, register and UA interfaces |
| 281 | `src/软件代码/TSNLight/include/fast_err.h` | **header:** FAST error/status-number definitions |
| 282 | `src/软件代码/TSNLight/include/fast_struct.h` | **header:** FAST packet metadata, control transactions, flow keys and rule structure layouts; board ABI, not portable TSN stream objects |
| 283 | `src/软件代码/TSNLight/include/fast_sys_dev.h` | **header:** FAST platform/device-selection and build-time hardware definitions |
| 284 | `src/软件代码/TSNLight/include/fast_type.h` | **header:** FAST fixed-width integer/basic type aliases |
| 285 | `src/软件代码/TSNLight/include/fast_vaddr.h` | **header:** FAST hardware virtual/register address map |
| 286 | `src/软件代码/TSNLight/include/fast_version.h` | **header:** SDK/library and platform version constants |
| 287 | `src/软件代码/TSNLight/include/openboxS4.h` | **header:** OpenBox-S4-specific register/base-address and hardware constants |
| 288 | `src/软件代码/TSNLight/include/tsn_public.h` | **header:** Controller shared basic types, node limit, debug/error macros and default 250-µs model slot |
| 289 | `src/软件代码/TSNLight/install-sh` | **build helper:** Standard Autotools compiler/platform/dependency/install/libtool helper; no TSN data/control logic |
| 290 | `src/软件代码/TSNLight/intltool-extract.in` | **empty:** Empty file; no implementation or instructions |
| 291 | `src/软件代码/TSNLight/intltool-merge.in` | **empty:** Empty file; no implementation or instructions |
| 292 | `src/软件代码/TSNLight/intltool-update.in` | **empty:** Empty file; no implementation or instructions |
| 293 | `src/软件代码/TSNLight/lib/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 294 | `src/软件代码/TSNLight/lib/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 295 | `src/软件代码/TSNLight/lib/libfast/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 296 | `src/软件代码/TSNLight/lib/libfast/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 297 | `src/软件代码/TSNLight/lib/libfast/bak` | **historical scratch:** Stored shell PATH/build flag text; not a library implementation |
| 298 | `src/软件代码/TSNLight/lib/libfast/fast.h` | **header:** FAST SDK umbrella API; includes device, packet, rule, register and UA interfaces |
| 299 | `src/软件代码/TSNLight/lib/libfast/fast_err.h` | **header:** FAST error/status-number definitions |
| 300 | `src/软件代码/TSNLight/lib/libfast/fast_struct.h` | **header:** FAST packet metadata, control transactions, flow keys and rule structure layouts; board ABI, not portable TSN stream objects |
| 301 | `src/软件代码/TSNLight/lib/libfast/fast_sys_dev.h` | **header:** FAST platform/device-selection and build-time hardware definitions |
| 302 | `src/软件代码/TSNLight/lib/libfast/fast_type.h` | **header:** FAST fixed-width integer/basic type aliases |
| 303 | `src/软件代码/TSNLight/lib/libfast/fast_vaddr.h` | **header:** FAST hardware virtual/register address map |
| 304 | `src/软件代码/TSNLight/lib/libfast/fast_version.h` | **header:** SDK/library and platform version constants |
| 305 | `src/软件代码/TSNLight/lib/libfast/libreg.a` | **opaque library:** Precompiled static `libreg.a` library; architecture/ABI/build provenance must match selected SDK and host |
| 306 | `src/软件代码/TSNLight/lib/libfast/librule.a` | **opaque library:** Precompiled static `librule.a` library; architecture/ABI/build provenance must match selected SDK and host |
| 307 | `src/软件代码/TSNLight/lib/libfast/libua.a` | **opaque library:** Precompiled static `libua.a` library; architecture/ABI/build provenance must match selected SDK and host |
| 308 | `src/软件代码/TSNLight/lib/libfast/netmagic08.h` | **header:** Alternative NetMagic08 platform register/constants header |
| 309 | `src/软件代码/TSNLight/lib/libfast/openboxS28.h` | **header:** Alternative OpenBox-S28 platform register/constants header; not the S4 TSN implementation |
| 310 | `src/软件代码/TSNLight/lib/libfast/openboxS4.h` | **header:** OpenBox-S4-specific register/base-address and hardware constants |
| 311 | `src/软件代码/TSNLight/lib/libfast/xdl_debug.h` | **header:** FAST debug-target placeholder register map (mostly zero addresses, rule count 16), not a functional board map |
| 312 | `src/软件代码/TSNLight/lib/libjson/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 313 | `src/软件代码/TSNLight/lib/libjson/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 314 | `src/软件代码/TSNLight/lib/libjson/cJSON.c` | **source:** Bundled third-party C JSON parser/serializer (MIT-style license); controller serialization dependency |
| 315 | `src/软件代码/TSNLight/lib/libjson/cJSON.h` | **header:** Bundled cJSON parse/tree/serialize API and permissive license notice |
| 316 | `src/软件代码/TSNLight/lib/libnorthio/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 317 | `src/软件代码/TSNLight/lib/libnorthio/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 318 | `src/软件代码/TSNLight/lib/libnorthio/controller_info` | **configuration:** Static northbound controller/Insight endpoint settings for this example copy; no secure discovery |
| 319 | `src/软件代码/TSNLight/lib/libnorthio/main_northio.c` | **source:** Manual northbound I/O test entry point; not an automated protocol test suite |
| 320 | `src/软件代码/TSNLight/lib/libnorthio/north_io.c` | **source:** Custom TCP northbound telemetry connection and message transmission |
| 321 | `src/软件代码/TSNLight/lib/libnorthio/north_io.h` | **header:** Northbound TCP connection/send API |
| 322 | `src/软件代码/TSNLight/lib/libnorthio/north_prtcl.h` | **header:** Custom northbound message types/header for TCP telemetry and JSON |
| 323 | `src/软件代码/TSNLight/lib/libreserve/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 324 | `src/软件代码/TSNLight/lib/libreserve/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 325 | `src/软件代码/TSNLight/lib/libreserve/flow_feature.h` | **header:** TS/RC/BE flow request and feature structures |
| 326 | `src/软件代码/TSNLight/lib/libreserve/flow_info` | **configuration:** Example TS/RC/BE flow traffic/latency/bandwidth descriptors; demo display/admission input, not automatically enforced reservations |
| 327 | `src/软件代码/TSNLight/lib/libreserve/main_reserve.c` | **source:** Manual flow-feature/reservation parsing test entry point |
| 328 | `src/软件代码/TSNLight/lib/libreserve/reserve_mgr.c` | **source:** Loads flow-feature text into TS/RC/BE request data structures |
| 329 | `src/软件代码/TSNLight/lib/libreserve/reserve_mgr.h` | **header:** Flow-request parsing/list management API |
| 330 | `src/软件代码/TSNLight/lib/libresource/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 331 | `src/软件代码/TSNLight/lib/libresource/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 332 | `src/软件代码/TSNLight/lib/libresource/main_resource.c` | **source:** Manual resource-manager test entry point |
| 333 | `src/软件代码/TSNLight/lib/libresource/resource.h` | **header:** Per-node queue and bandwidth resource bookkeeping structures |
| 334 | `src/软件代码/TSNLight/lib/libresource/resource_mgr.c` | **source:** Loads/updates per-node packet-slot and bandwidth resources and emits JSON |
| 335 | `src/软件代码/TSNLight/lib/libresource/resource_mgr.h` | **header:** Resource initialization/query/update/JSON API |
| 336 | `src/软件代码/TSNLight/lib/libsched/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 337 | `src/软件代码/TSNLight/lib/libsched/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 338 | `src/软件代码/TSNLight/lib/libsched/flow_config.c` | **source:** Attempts configuration/resource updates; TS configuration function is a no-op returning success; RC configuration is incomplete/needs ABI review |
| 339 | `src/软件代码/TSNLight/lib/libsched/flow_config.h` | **header:** Scheduling-result hardware/resource update function API |
| 340 | `src/软件代码/TSNLight/lib/libsched/flow_reorder.c` | **source:** Sorts TS/RC requested flows before scheduling |
| 341 | `src/软件代码/TSNLight/lib/libsched/flow_reorder.h` | **header:** Requested-flow reordering function API |
| 342 | `src/软件代码/TSNLight/lib/libsched/flow_sched.c` | **source:** Clockwise-ring TS latency/queue and RC bandwidth admission heuristic, not a wire-time proof |
| 343 | `src/软件代码/TSNLight/lib/libsched/flow_sched.h` | **header:** TS/RC admission heuristic function API |
| 344 | `src/软件代码/TSNLight/lib/libsched/global_sched.c` | **source:** Coordinates flow paths/order/admission/configuration/resource updates and JSON result reporting |
| 345 | `src/软件代码/TSNLight/lib/libsched/global_sched.h` | **header:** Global scheduling/orchestration API |
| 346 | `src/软件代码/TSNLight/lib/libsched/main_sched.c` | **source:** Manual scheduling heuristic test entry point |
| 347 | `src/软件代码/TSNLight/lib/libsched/path_compute.c` | **source:** Computes clockwise ring paths from static node indices |
| 348 | `src/软件代码/TSNLight/lib/libsched/path_compute.h` | **header:** Ring-path calculation API |
| 349 | `src/软件代码/TSNLight/lib/libsched/sched_info.h` | **header:** Ring path, TS/RC scheduling result and configuration structures |
| 350 | `src/软件代码/TSNLight/lib/libsouthio/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 351 | `src/软件代码/TSNLight/lib/libsouthio/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 352 | `src/软件代码/TSNLight/lib/libsouthio/a.out` | **opaque executable:** x86-64 prebuilt controller/SDK application; source/binary build correspondence unverified; not executed |
| 353 | `src/软件代码/TSNLight/lib/libsouthio/debug_info` | **empty:** Empty file; no implementation or instructions |
| 354 | `src/软件代码/TSNLight/lib/libsouthio/main_southio.c` | **source:** Manual southbound/FAST packet I/O test entry point; may touch hardware |
| 355 | `src/软件代码/TSNLight/lib/libsouthio/makefile` | **build recipe:** Manual southbound/libnet/hardware experiment recipe; inspect local libraries/target settings |
| 356 | `src/软件代码/TSNLight/lib/libsouthio/makefile2` | **build recipe:** Manual southbound/libnet/hardware experiment recipe; inspect local libraries/target settings |
| 357 | `src/软件代码/TSNLight/lib/libsouthio/south_io.c` | **source:** NA/OpenBox FAST packet callbacks, report/configuration handling and hardware-rule initialization |
| 358 | `src/软件代码/TSNLight/lib/libsouthio/south_io.h` | **header:** Southbound FAST/libnet configuration/report I/O API |
| 359 | `src/软件代码/TSNLight/lib/libsouthio/south_io_cnc.c` | **source:** CNC/PC libnet sender and manual node configuration, using proprietary 0x88F7 update frames |
| 360 | `src/软件代码/TSNLight/lib/libsouthio/south_prtcl.h` | **header:** Topology-conditional packed proprietary update/report Ethernet/PTP-like structures and constants |
| 361 | `src/软件代码/TSNLight/lib/libsouthio/test_hw_rule.c` | **hardware test source:** Manual FAST hardware match/action-rule test; can write board registers, not a TSN compliance test |
| 362 | `src/软件代码/TSNLight/lib/libsouthio/test_liibnet.c` | **network test source:** Manual libnet Ethernet packet-construction/send experiment (filename spelling retained) |
| 363 | `src/软件代码/TSNLight/lib/libsouthio/test_rule` | **opaque executable:** ARM32 prebuilt manual module test; source/binary build correspondence unverified; not executed |
| 364 | `src/软件代码/TSNLight/lib/libsouthio/test_southio` | **opaque executable:** ARM32 prebuilt manual module test; source/binary build correspondence unverified; not executed |
| 365 | `src/软件代码/TSNLight/lib/libstate/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 366 | `src/软件代码/TSNLight/lib/libstate/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 367 | `src/软件代码/TSNLight/lib/libstate/main_state.c` | **source:** Manual state/report manager test entry point |
| 368 | `src/软件代码/TSNLight/lib/libstate/state_mgr.c` | **source:** Aggregates timed reports/counters by sequence/device, computes relative synchronization and link-fault/status JSON |
| 369 | `src/软件代码/TSNLight/lib/libstate/state_mgr.h` | **header:** Sequence/node report aggregation and timing/status API |
| 370 | `src/软件代码/TSNLight/lib/libstate/state_table.h` | **header:** Report-sequence/node/counter/synchronization state records |
| 371 | `src/软件代码/TSNLight/lib/libtool/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 372 | `src/软件代码/TSNLight/lib/libtool/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 373 | `src/软件代码/TSNLight/lib/libtool/tsn_tool.c` | **source:** MAC/string/integer/byte-order utility conversions |
| 374 | `src/软件代码/TSNLight/lib/libtool/tsn_tool.h` | **header:** Shared conversion/MAC parsing/debug helper API |
| 375 | `src/软件代码/TSNLight/lib/libtopology/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 376 | `src/软件代码/TSNLight/lib/libtopology/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 377 | `src/软件代码/TSNLight/lib/libtopology/main_topology.c` | **source:** Manual static topology parser/lookup test entry point |
| 378 | `src/软件代码/TSNLight/lib/libtopology/topology.h` | **header:** Static switch/host topology and forwarding-route data types |
| 379 | `src/软件代码/TSNLight/lib/libtopology/topology_info` | **configuration:** Static switch/host MAC, ID/role and topology/forwarding-route example for this deployment copy; not dynamic discovery |
| 380 | `src/软件代码/TSNLight/lib/libtopology/topology_mgr.c` | **source:** Parses static topology/role/MAC/port records and provides switch/host lookup functions |
| 381 | `src/软件代码/TSNLight/lib/libtopology/topology_mgr.h` | **header:** Topology parser, node/MAC lookup and configured-route API |
| 382 | `src/软件代码/TSNLight/ltmain.sh` | **build helper:** Standard Autotools compiler/platform/dependency/install/libtool helper; no TSN data/control logic |
| 383 | `src/软件代码/TSNLight/missing` | **build helper:** Standard Autotools compiler/platform/dependency/install/libtool helper; no TSN data/control logic |
| 384 | `src/软件代码/TSNLight/po/Makefile.in.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 385 | `src/软件代码/TSNLight/src/1.txt` | **generated diagnostic:** GNU make database/environment dump from a historical workstation; not required source/build specification |
| 386 | `src/软件代码/TSNLight/src/Makefile.am` | **build input:** Automake source/library/program/subdirectory recipe for this directory; may differ from manual build |
| 387 | `src/软件代码/TSNLight/src/Makefile.in` | **generated build template:** Autotools/gettext intermediate Makefile template; configured by configure, not a second source implementation |
| 388 | `src/软件代码/TSNLight/src/main.c` | **source:** TSNLight CNC/NA main: loads configs, initializes components and I/O; NA scheduling call commented out |
| 389 | `src/软件代码/TSNLight/src/makefile` | **build recipe:** Manual CNC/NA topology/toolchain recipe; CNC source filename case mismatch needs repair |
| 390 | `src/软件代码/TSNLight/src/resource_info` | **configuration:** Initial per-node queue and bandwidth accounting used by resource manager |
| 391 | `src/软件代码/TSNLight/src/test.Makefile` | **build experiment:** Small compiler-selection experiment; not an automated controller/RTL test suite |
| 392 | `src/软件代码/TSNLight/src/topology_info` | **configuration:** Static switch/host MAC, ID/role and topology/forwarding-route example for this deployment copy; not dynamic discovery |
| 393 | `src/软件代码/TSNLight/src/tsn_controller` | **opaque executable:** ARM32 prebuilt controller/SDK application; source/binary build correspondence unverified; not executed |
| 394 | `src/软件代码/TSNLight/src/tsn_controller_CNC_huan` | **opaque executable:** x86-64 prebuilt controller/SDK application; source/binary build correspondence unverified; not executed |
| 395 | `src/软件代码/TSNLight/src/tsn_controller_CNC_xing` | **opaque executable:** x86-64 prebuilt controller/SDK application; source/binary build correspondence unverified; not executed |
| 396 | `src/软件代码/TSNLight/test.txt` | **historical log:** Stored debug/runtime output; not a reproducible test or independent performance evidence |
| 397 | `src/软件代码/TSNLight/test1.txt` | **historical log:** Stored debug/runtime output; not a reproducible test or independent performance evidence |
| 398 | `src/软件代码/TSNLight/tsn_controller.anjuta` | **IDE state:** Anjuta project/session/symbol database or layout; not implementation or reproducible build evidence |

### 9.6 Insight source and generated build — 35 files

| # | Tracked path | Classification and exact role |
|---:|---|---|
| 399 | `src/软件代码/tsn_insight/build-tsn_kd-Desktop_Qt_5_8_0_GCC_64bit-Debug/.qmake.stash` | **generated build state:** qmake toolchain cache for historical local Qt/GCC environment |
| 400 | `src/软件代码/tsn_insight/build-tsn_kd-Desktop_Qt_5_8_0_GCC_64bit-Debug/Makefile` | **generated Makefile:** Qt 5.8 desktop debug build rules with local paths; regenerate using qmake |
| 401 | `src/软件代码/tsn_insight/build-tsn_kd-Desktop_Qt_5_8_0_GCC_64bit-Debug/Qt_recv.o` | **generated object:** x86-64 object file for `Qt_recv`; rebuild from corresponding source, not separately auditable behavior |
| 402 | `src/软件代码/tsn_insight/build-tsn_kd-Desktop_Qt_5_8_0_GCC_64bit-Debug/TuoPu.jpg` | **image:** Topology/background diagram used by Insight UI; presentation asset, not connectivity inferred from RTL |
| 403 | `src/软件代码/tsn_insight/build-tsn_kd-Desktop_Qt_5_8_0_GCC_64bit-Debug/cJSON.o` | **generated object:** x86-64 object file for `cJSON`; rebuild from corresponding source, not separately auditable behavior |
| 404 | `src/软件代码/tsn_insight/build-tsn_kd-Desktop_Qt_5_8_0_GCC_64bit-Debug/main.o` | **generated object:** x86-64 object file for `main`; rebuild from corresponding source, not separately auditable behavior |
| 405 | `src/软件代码/tsn_insight/build-tsn_kd-Desktop_Qt_5_8_0_GCC_64bit-Debug/mainwindow.o` | **generated object:** x86-64 object file for `mainwindow`; rebuild from corresponding source, not separately auditable behavior |
| 406 | `src/软件代码/tsn_insight/build-tsn_kd-Desktop_Qt_5_8_0_GCC_64bit-Debug/moc_mainwindow.cpp` | **generated Qt source:** Qt Meta-Object Compiler output for mainwindow; regenerate, not a hand-written module |
| 407 | `src/软件代码/tsn_insight/build-tsn_kd-Desktop_Qt_5_8_0_GCC_64bit-Debug/moc_mainwindow.o` | **generated object:** x86-64 object file for `moc_mainwindow`; rebuild from corresponding source, not separately auditable behavior |
| 408 | `src/软件代码/tsn_insight/build-tsn_kd-Desktop_Qt_5_8_0_GCC_64bit-Debug/moc_predefs.h` | **generated Qt source:** Qt Meta-Object Compiler output for predefs.h; regenerate, not a hand-written module |
| 409 | `src/软件代码/tsn_insight/build-tsn_kd-Desktop_Qt_5_8_0_GCC_64bit-Debug/moc_qcustomplot.cpp` | **generated Qt source:** Qt Meta-Object Compiler output for qcustomplot; regenerate, not a hand-written module |
| 410 | `src/软件代码/tsn_insight/build-tsn_kd-Desktop_Qt_5_8_0_GCC_64bit-Debug/moc_qcustomplot.o` | **generated object:** x86-64 object file for `moc_qcustomplot`; rebuild from corresponding source, not separately auditable behavior |
| 411 | `src/软件代码/tsn_insight/build-tsn_kd-Desktop_Qt_5_8_0_GCC_64bit-Debug/qcustomplot.o` | **generated object:** x86-64 object file for `qcustomplot`; rebuild from corresponding source, not separately auditable behavior |
| 412 | `src/软件代码/tsn_insight/build-tsn_kd-Desktop_Qt_5_8_0_GCC_64bit-Debug/qrc_resources.cpp` | **generated Qt source:** rcc-generated embedded resource code from resources.qrc |
| 413 | `src/软件代码/tsn_insight/build-tsn_kd-Desktop_Qt_5_8_0_GCC_64bit-Debug/qrc_resources.o` | **generated object:** x86-64 object file for `qrc_resources`; rebuild from corresponding source, not separately auditable behavior |
| 414 | `src/软件代码/tsn_insight/build-tsn_kd-Desktop_Qt_5_8_0_GCC_64bit-Debug/tsn` | **opaque executable:** x86-64 prebuilt Qt UI application; source/binary build correspondence unverified; not executed |
| 415 | `src/软件代码/tsn_insight/build-tsn_kd-Desktop_Qt_5_8_0_GCC_64bit-Debug/ui_mainwindow.h` | **generated Qt source:** uic-generated C++ UI from mainwindow.ui |
| 416 | `src/软件代码/tsn_insight/tsn_kd/Qt_recv.cpp` | **source:** Insight TCP receive loop and per-message cJSON parsing into shared application data |
| 417 | `src/软件代码/tsn_insight/tsn_kd/Qt_recv.h` | **header:** Insight socket parser and receive-thread declarations/data types |
| 418 | `src/软件代码/tsn_insight/tsn_kd/TuoPu.jpg` | **image:** Topology/background diagram used by Insight UI; presentation asset, not connectivity inferred from RTL |
| 419 | `src/软件代码/tsn_insight/tsn_kd/cJSON.cpp` | **source:** Bundled third-party JSON parser/serializer compiled as C++ for Insight |
| 420 | `src/软件代码/tsn_insight/tsn_kd/cJSON.h` | **header:** Bundled cJSON parse/tree/serialize API and permissive license notice |
| 421 | `src/软件代码/tsn_insight/tsn_kd/main.cpp` | **source:** Insight entry: creates socket receiver pthread then Qt QApplication/MainWindow |
| 422 | `src/软件代码/tsn_insight/tsn_kd/mainwindow.cpp` | **source:** Insight 1-second UI refresh, fixed topology labels/tables and timing plot |
| 423 | `src/软件代码/tsn_insight/tsn_kd/mainwindow.h` | **header:** Qt MainWindow class, slots and plotting state declarations |
| 424 | `src/软件代码/tsn_insight/tsn_kd/mainwindow.ui` | **UI source:** Qt Designer XML defining the fixed topology/counter/flow/plot window |
| 425 | `src/软件代码/tsn_insight/tsn_kd/qcustomplot.cpp` | **source:** Bundled QCustomPlot 2.0.1 plotting implementation; GPL/commercial licensing, not TSN logic |
| 426 | `src/软件代码/tsn_insight/tsn_kd/qcustomplot.h` | **header:** QCustomPlot plotting classes/API and license notice |
| 427 | `src/软件代码/tsn_insight/tsn_kd/qt_info_io.h` | **header:** Insight message, topology, flow, resource and counter data model |
| 428 | `src/软件代码/tsn_insight/tsn_kd/resources.qrc` | **empty resource manifest:** Contains only `<RCC/>`; embeds no assets. TuoPu.jpg is loaded separately from the filesystem |
| 429 | `src/软件代码/tsn_insight/tsn_kd/test.cpp` | **unused experiment:** Three-line file including test.h and bare `c=1;`; not valid standalone C++ as written, not included in tsn_kd.pro SOURCES |
| 430 | `src/软件代码/tsn_insight/tsn_kd/test.h` | **experiment header:** Only declares `extern int c`, defined in main.cpp; no TSN data model |
| 431 | `src/软件代码/tsn_insight/tsn_kd/tsn.pro.user.c21fcbc` | **IDE state:** Qt Creator user/kit/session settings; machine-specific, not required logic |
| 432 | `src/软件代码/tsn_insight/tsn_kd/tsn_kd.pro` | **build input:** qmake source/header/UI/resource list; Qt core/gui/widgets/printsupport application target tsn |
| 433 | `src/软件代码/tsn_insight/tsn_kd/tsn_kd.pro.user` | **IDE state:** Qt Creator user/kit/session settings; machine-specific, not required logic |

### 9.7 System/platform archives and manuals — 18 files

| # | Tracked path | Classification and exact role |
|---:|---|---|
| 434 | `sys/TF卡/TF.rar` | **opaque/runtime archive:** TF-card historical OS/boot/driver/SDK/controller snapshot; 48 file entries, no HDL paths; §10 lists members, internals not source-audited |
| 435 | `sys/fast/fast_lib/fast_lib.zip` | **archive:** See §5 and §10 member ledger: generic FAST library C/build snapshot |
| 436 | `sys/fast/fast_lib/readme.txt` | **empty:** Empty file; no implementation or instructions |
| 437 | `sys/fast/fast_os/FPGA OS 5in_5out_tsnnic使用文档.pdf` | **platform manual:** FAST FPGA-OS 5in_5out_tsnnic interface/timing/metadata documentation; applies only to that platform version |
| 438 | `sys/fast/fast_os/FPGA_OS_1in_1out.zip` | **archive:** See §5 and §10 member ledger: platform black-box stub/netlist/constraints and version-specific companion material |
| 439 | `sys/fast/fast_os/FPGA_OS_1in_1out使用文档.pdf` | **platform manual:** FAST FPGA-OS 1in_1out interface/timing/metadata documentation; applies only to that platform version |
| 440 | `sys/fast/fast_os/FPGA_OS_1in_4out.zip` | **archive:** See §5 and §10 member ledger: platform black-box stub/netlist/constraints and version-specific companion material |
| 441 | `sys/fast/fast_os/FPGA_OS_1in_4out使用文档.pdf` | **platform manual:** FAST FPGA-OS 1in_4out interface/timing/metadata documentation; applies only to that platform version |
| 442 | `sys/fast/fast_os/FPGA_OS_5in_5out.zip` | **archive:** See §5 and §10 member ledger: platform black-box stub/netlist/constraints and version-specific companion material |
| 443 | `sys/fast/fast_os/FPGA_OS_5in_5out_mac.zip` | **archive:** See §5 and §10 member ledger: platform black-box stub/netlist/constraints and version-specific companion material |
| 444 | `sys/fast/fast_os/FPGA_OS_5in_5out_mac使用文档.pdf` | **platform manual:** FAST FPGA-OS 5in_5out_mac interface/timing/metadata documentation; applies only to that platform version |
| 445 | `sys/fast/fast_os/FPGA_OS_5in_5out_tsnnic.zip` | **archive:** See §5 and §10 member ledger: platform black-box stub/netlist/constraints and version-specific companion material |
| 446 | `sys/fast/fast_os/FPGA_OS_5in_5out使用文档.pdf` | **platform manual:** FAST FPGA-OS 5in_5out interface/timing/metadata documentation; applies only to that platform version |
| 447 | `sys/fast/fast_os/OpenTSN硬件开发手册.pdf` | **development manual:** Manual Vivado 2018.3/netlist project/IP setup; no complete machine-reproducible build; unsafe tool-license advice not followed |
| 448 | `sys/fast/fast_os/readme.txt` | **documentation:** Legacy package readme; companion files/version/use notes |
| 449 | `sys/fast/fast_um/.keep` | **empty:** Directory placeholder |
| 450 | `sys/fast/fast_um/readme.txt` | **documentation:** Legacy generic FAST UM/platform integration description; decode Chinese using GBK when needed |
| 451 | `sys/fast/fast_um/um_2.0.zip` | **archive:** See §5 and §10 member ledger: eight-module generic FAST reference pipeline |

### 9.8 Standalone tester/analyzer bundles — 10 files

| # | Tracked path | Classification and exact role |
|---:|---|---|
| 452 | `tool/ANT测试仪/BOOT.bin` | **opaque firmware:** OpenBox/Zynq boot image for ANT tester; not portable RTL and not independently rebuilt |
| 453 | `tool/ANT测试仪/GUI/ANT` | **opaque executable:** x86-64 prebuilt Qt UI application; source/binary build correspondence unverified; not executed |
| 454 | `tool/ANT测试仪/GUI/ant.jpg` | **image:** Fast-Ant logo on a blank GUI background; presentation asset, not architectural evidence |
| 455 | `tool/ANT测试仪/ant` | **opaque executable:** ARM32 prebuilt ANT tester application; source/binary build correspondence unverified; not executed |
| 456 | `tool/ANT测试仪/upload.sh` | **unsafe legacy deployment:** Hard-coded credential/destination transfer script for ANT output; secrets deliberately omitted; do not execute as-is |
| 457 | `tool/流量分析器/BOOT.bin` | **opaque firmware:** OpenBox/Zynq boot image for flow/state analyzer; not portable RTL and not independently rebuilt |
| 458 | `tool/流量分析器/controller_info` | **configuration:** Static northbound controller/Insight endpoint settings for this example copy; no secure discovery |
| 459 | `tool/流量分析器/flow_info` | **configuration:** Example TS/RC/BE flow traffic/latency/bandwidth descriptors; demo display/admission input, not automatically enforced reservations |
| 460 | `tool/流量分析器/topology_info` | **configuration:** Static switch/host MAC, ID/role and topology/forwarding-route example for this deployment copy; not dynamic discovery |
| 461 | `tool/流量分析器/tsn_NA` | **opaque executable:** ARM32 prebuilt flow/state analyzer application; source/binary build correspondence unverified; not executed |

## 10. Archive-member ledger

The 56 regular-file entries in the seven outer ZIPs, eight regular-file entries in the nested update ZIP, and 48 regular-file entries in the TF RAR are listed below. Archive directories are containers, not implementations: the outer ZIPs have 70 entries including directories; the nested ZIP has 9; the RAR has 58. Nested compressed OS files are opaque and not recursively source-audited.

### 10.1 `sys/fast/fast_lib/fast_lib.zip` — 21 file members

| Member | Explanation / inspection level |
|---|---|
| `lib/libams/main_libams.c` | AMS hardware timed-packet measurement setup/control and delay calculation; C source, see §6.2 |
| `lib/libams/Makefile.am` | Automake library/subdirectory recipe |
| `lib/libams/Makefile.in` | Generated Automake template, not an additional library implementation |
| `lib/libofp/main_libofp.c` | FAST OpenFlow agent: controller messages, rule mapping, packet-in/out, pcap, port state/statistics; C source, see §6.2 |
| `lib/libofp/main_libofp.h` | OpenFlow-agent internal structures, ports, rules, capture and debug declarations; header |
| `lib/libofp/Makefile.am` | Automake library/subdirectory recipe |
| `lib/libofp/Makefile.in` | Generated Automake template, not an additional library implementation |
| `lib/libofp/md5.c` | Bundled MD5 digest algorithm implementation for SDK support; not a secure management protocol; C source, see §6.2 |
| `lib/libofp/md5.h` | MD5 context, round macros and digest API used by FAST OpenFlow support; header |
| `lib/libofp/ofp_v4.h` | Bundled OpenFlow wire protocol v4 message/enum/structure definitions; not TSN configuration standard support; header |
| `lib/libreg/main_libreg.c` | FAST privileged /dev/mem register mapping and board-specific register read/write implementation; C source, see §6.2 |
| `lib/libreg/Makefile.am` | Automake library/subdirectory recipe |
| `lib/libreg/Makefile.in` | Generated Automake template, not an additional library implementation |
| `lib/librule/main_librule.c` | FAST software rule lookup and hardware rule/action programming; generic pipeline, not EOS shaping; C source, see §6.2 |
| `lib/librule/Makefile.am` | Automake library/subdirectory recipe |
| `lib/librule/Makefile.in` | Generated Automake template, not an additional library implementation |
| `lib/libua/main_libua.c` | FAST user-agent Netlink/proc-file registration, send/receive callbacks and control-transaction ABI; C source, see §6.2 |
| `lib/libua/Makefile.am` | Automake library/subdirectory recipe |
| `lib/libua/Makefile.in` | Generated Automake template, not an additional library implementation |
| `lib/Makefile.am` | Automake library/subdirectory recipe |
| `lib/Makefile.in` | Generated Automake template, not an additional library implementation |

### 10.2 `sys/fast/fast_os/FPGA_OS_1in_1out.zip` — 5 file members

| Member | Explanation / inspection level |
|---|---|
| `FPGA_OS_1in_1out/FPGA_OS_wrapper.edf` | Opaque Xilinx netlist payload (`XlxV18EB` header); internal cells/implementation not established |
| `FPGA_OS_1in_1out/FPGA_OS_wrapper.v` | Verilog; detailed module or black-box/top-level explanation in §5 |
| `FPGA_OS_1in_1out/FPGA_OS_wrapper.xdc` | Vendor/board timing and pin constraints, including 8-ns clocks; hierarchical paths tied to companion netlist, not portable generic constraints |
| `FPGA_OS_1in_1out/OPENBOX_V2.v` | Verilog; detailed module or black-box/top-level explanation in §5 |
| `FPGA_OS_1in_1out/readme.txt` | Package version/platform/use notes; some original Chinese text is GBK-encoded |

### 10.3 `sys/fast/fast_os/FPGA_OS_1in_4out.zip` — 5 file members

| Member | Explanation / inspection level |
|---|---|
| `FPGA_OS_1in_4out/FPGA_OS_wrapper.edf` | Opaque Xilinx netlist payload (`XlxV18EB` header); internal cells/implementation not established |
| `FPGA_OS_1in_4out/FPGA_OS_wrapper.v` | Verilog; detailed module or black-box/top-level explanation in §5 |
| `FPGA_OS_1in_4out/FPGA_OS_wrapper.xdc` | Vendor/board timing and pin constraints, including 8-ns clocks; hierarchical paths tied to companion netlist, not portable generic constraints |
| `FPGA_OS_1in_4out/OPEN_TSN.v` | Verilog; detailed module or black-box/top-level explanation in §5 |
| `FPGA_OS_1in_4out/readme.txt` | Package version/platform/use notes; some original Chinese text is GBK-encoded |

### 10.4 `sys/fast/fast_os/FPGA_OS_5in_5out.zip` — 4 file members

| Member | Explanation / inspection level |
|---|---|
| `FPGA_OS_5in_5out/FPGA_OS_wrapper.edf` | Opaque Xilinx netlist payload (`XlxV18EB` header); internal cells/implementation not established |
| `FPGA_OS_5in_5out/FPGA_OS_wrapper.v` | Verilog; detailed module or black-box/top-level explanation in §5 |
| `FPGA_OS_5in_5out/FPGA_OS_wrapper.xdc` | Vendor/board timing and pin constraints, including 8-ns clocks; hierarchical paths tied to companion netlist, not portable generic constraints |
| `FPGA_OS_5in_5out/readme.txt` | Package version/platform/use notes; some original Chinese text is GBK-encoded |

### 10.5 `sys/fast/fast_os/FPGA_OS_5in_5out_mac.zip` — 9 file members

| Member | Explanation / inspection level |
|---|---|
| `FPGA_OS_5in_5out_mac/hw/FPGA_OS_wrapper.edf` | Opaque Xilinx netlist payload (`XlxV18EB` header); internal cells/implementation not established |
| `FPGA_OS_5in_5out_mac/hw/FPGA_OS_wrapper.v` | Verilog; detailed module or black-box/top-level explanation in §5 |
| `FPGA_OS_5in_5out_mac/hw/FPGA_OS_wrapper.xdc` | Vendor/board timing and pin constraints, including 8-ns clocks; hierarchical paths tied to companion netlist, not portable generic constraints |
| `FPGA_OS_5in_5out_mac/hw/readme.txt` | Package version/platform/use notes; some original Chinese text is GBK-encoded |
| `FPGA_OS_5in_5out_mac/readme.txt` | Package version/platform/use notes; some original Chinese text is GBK-encoded |
| `FPGA_OS_5in_5out_mac/sw/OpenBox-S4系统手动升级操作手册.pdf` | Archived system-update manual: Windows/Linux management-port update workflow, not HDL |
| `FPGA_OS_5in_5out_mac/sw/readme.txt` | Package version/platform/use notes; some original Chinese text is GBK-encoded |
| `FPGA_OS_5in_5out_mac/sw/系统更新示例文件.zip` | Nested system-update images/scripts; every member listed in §10.8 |
| `FPGA_OS_5in_5out_mac/sw/系统更新说明.pdf` | Archived system-update release note: example package explicitly not guaranteed stable |

### 10.6 `sys/fast/fast_os/FPGA_OS_5in_5out_tsnnic.zip` — 4 file members

| Member | Explanation / inspection level |
|---|---|
| `FPGA_OS_5in_5out_tsnnic/FPGA_OS_wrapper.edf` | Opaque Xilinx netlist payload (`XlxV18EB` header); internal cells/implementation not established |
| `FPGA_OS_5in_5out_tsnnic/FPGA_OS_wrapper.v` | Verilog; detailed module or black-box/top-level explanation in §5 |
| `FPGA_OS_5in_5out_tsnnic/FPGA_OS_wrapper.xdc` | Vendor/board timing and pin constraints, including 8-ns clocks; hierarchical paths tied to companion netlist, not portable generic constraints |
| `FPGA_OS_5in_5out_tsnnic/readme.txt` | Package version/platform/use notes; some original Chinese text is GBK-encoded |

### 10.7 `sys/fast/fast_um/um_2.0.zip` — 8 file members

| Member | Explanation / inspection level |
|---|---|
| `um_2.0/data_cache.v` | Verilog; detailed module or black-box/top-level explanation in §5 |
| `um_2.0/gac.v` | Verilog; detailed module or black-box/top-level explanation in §5 |
| `um_2.0/gke.v` | Verilog; detailed module or black-box/top-level explanation in §5 |
| `um_2.0/gme.v` | Verilog; detailed module or black-box/top-level explanation in §5 |
| `um_2.0/goe.v` | Verilog; detailed module or black-box/top-level explanation in §5 |
| `um_2.0/gpp.v` | Verilog; detailed module or black-box/top-level explanation in §5 |
| `um_2.0/sync_sig.v` | Verilog; detailed module or black-box/top-level explanation in §5 |
| `um_2.0/um.v` | Verilog; detailed module or black-box/top-level explanation in §5 |

### 10.8 Nested `FPGA_OS_5in_5out_mac/sw/系统更新示例文件.zip` — eight files

Names in the original non-Unicode ZIP directory need GBK filename decoding for the two Chinese script names. Shown here in readable form. Scripts were not executed.

| Member | Role |
|---|---|
| `readme.txt` | Historical update package instructions |
| `update/BOOT.bin` | Opaque replacement Zynq/OpenBox boot image |
| `update/devicetree.dtb` | Opaque compiled device tree |
| `update/uImage` | Opaque Linux kernel image |
| `update/update.sh` | Board-side privileged update script; not executed |
| `update/uramdisk.image.gz` | Compressed board root filesystem; contents not audited |
| `更新系统文件-linux.sh` | Linux/Windows host update launcher; transfers board images and invokes update, not executed |
| `更新系统文件-win.bat` | Linux/Windows host update launcher; transfers board images and invokes update, not executed |

### 10.9 `sys/TF卡/TF.rar` — 48 files, 10 directories

Inspection level: **member inventory only**. Descriptions identify intended roles from paths; they do not assert behavior/license/build identity of the contained executables or root filesystem. No HDL file paths occur.

| Member | Intended role |
|---|---|
| `TF/BOOT.bin` | Opaque board boot/FPGA image |
| `TF/devicetree.dtb` | Compiled platform device tree |
| `TF/openbox/bin/ams` | Prebuilt FAST/OpenBox measurement app |
| `TF/openbox/bin/ctl_rw` | Prebuilt FAST/OpenBox control read/write tool |
| `TF/openbox/bin/debug` | Prebuilt FAST/OpenBox debug tool |
| `TF/openbox/bin/fast` | Prebuilt FAST/OpenBox SDK launcher |
| `TF/openbox/bin/l2switch` | Prebuilt FAST/OpenBox Layer-2 switch app |
| `TF/openbox/bin/mem_rw` | Prebuilt FAST/OpenBox memory-access tool |
| `TF/openbox/bin/port_counts` | Prebuilt FAST/OpenBox port counter query |
| `TF/openbox/bin/port_status` | Prebuilt FAST/OpenBox port status query |
| `TF/openbox/bin/reg_rw` | Prebuilt FAST/OpenBox register-access tool |
| `TF/openbox/bin/rule_rw` | Prebuilt FAST/OpenBox rule-table tool |
| `TF/openbox/bin/ua_fwd` | Prebuilt FAST/OpenBox UA forwarding app |
| `TF/openbox/bin/version` | Prebuilt FAST/OpenBox version query |
| `TF/openbox/bin/xofp` | Prebuilt FAST/OpenBox OpenFlow agent |
| `TF/openbox/config/hostname` | Board hostname configuration |
| `TF/openbox/config/interfaces` | Board network-interface configuration |
| `TF/openbox/config/S99hnxs.sh` | Board startup/OpenFlow/update helper script; archived copy not executed |
| `TF/openbox/include/fast.h` | FAST SDK umbrella API; includes device, packet, rule, register and UA interfaces; runtime SDK header copy |
| `TF/openbox/include/fast_err.h` | FAST error/status-number definitions; runtime SDK header copy |
| `TF/openbox/include/fast_struct.h` | FAST packet metadata, control transactions, flow keys and rule structure layouts; board ABI, not portable TSN stream objects; runtime SDK header copy |
| `TF/openbox/include/fast_sys_dev.h` | FAST platform/device-selection and build-time hardware definitions; runtime SDK header copy |
| `TF/openbox/include/fast_type.h` | FAST fixed-width integer/basic type aliases; runtime SDK header copy |
| `TF/openbox/include/fast_vaddr.h` | FAST hardware virtual/register address map; runtime SDK header copy |
| `TF/openbox/include/fast_version.h` | SDK/library and platform version constants; runtime SDK header copy |
| `TF/openbox/include/netmagic08.h` | Alternative NetMagic08 platform register/constants header; runtime SDK header copy |
| `TF/openbox/include/openboxS28.h` | Alternative OpenBox-S28 platform register/constants header; not the S4 TSN implementation; runtime SDK header copy |
| `TF/openbox/include/openboxS4.h` | OpenBox-S4-specific register/base-address and hardware constants; runtime SDK header copy |
| `TF/openbox/include/xdl_debug.h` | FAST debug-target placeholder register map (mostly zero addresses, rule count 16), not a functional board map; runtime SDK header copy |
| `TF/openbox/of.sh` | Board startup/OpenFlow/update helper script; archived copy not executed |
| `TF/openbox/openbox-s4.ko` | Prebuilt OpenBox kernel module; source not supplied here |
| `TF/openbox/share/doc/fast/AUTHORS` | FAST runtime documentation/license copy |
| `TF/openbox/share/doc/fast/ChangeLog` | FAST runtime documentation/license copy |
| `TF/openbox/share/doc/fast/COPYING` | FAST runtime documentation/license copy |
| `TF/openbox/share/doc/fast/INSTALL` | FAST runtime documentation/license copy |
| `TF/openbox/share/doc/fast/NEWS` | FAST runtime documentation/license copy |
| `TF/openbox/share/doc/fast/README` | FAST runtime documentation/license copy |
| `TF/openbox/up.sh` | Board startup/OpenFlow/update helper script; archived copy not executed |
| `TF/System Volume Information/IndexerVolumeGuid` | Incidental Windows removable-volume indexing metadata; unrelated to TSN |
| `TF/System Volume Information/WPSettings.dat` | Incidental Windows removable-volume indexing metadata; unrelated to TSN |
| `TF/tsn/controller_info` | Historical static controller configuration copy |
| `TF/tsn/DEBUG_FILE` | Historical controller runtime/debug log |
| `TF/tsn/flow_info` | Historical static flow configuration copy |
| `TF/tsn/topology_info` | Historical static topology configuration copy |
| `TF/tsn/tsn_controller` | Historical prebuilt board TSNLight/controller executable |
| `TF/uImage` | Linux kernel image |
| `TF/uramdisk.image.gz` | Compressed board root filesystem; not unpacked |

## 11. Audit coverage check

- 461/461 original tracked files have a unique ledger row in §9.
- 74/74 loose Verilog files have detailed descriptions in §3–4; 15/15 archived Verilog members have separate descriptions in §5.
- All seven ZIPs, the nested update ZIP and the RAR have member-level accounting in §10. Directory entries are counted separately from files.
- These reports add documentation only; no RTL/software source, boot image, board configuration or tracked pre-existing report was modified.
- Completeness of **inventory/explanation** must not be confused with functional coverage, conformance certification, reverse-engineering opaque binaries or a successful FPGA build.
