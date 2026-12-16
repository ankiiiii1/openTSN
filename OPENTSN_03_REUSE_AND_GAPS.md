# OpenTSN reuse assessment and engineering plan for a modular Verilog TSN IP

**Audited source:** `ankiiiii1/openTSN` at `54524b224093008ca91e9476d12467e48ab18e5e`  
**Assessment date:** 16 December 2026  
**Companions:** [complete repository/file audit](OPENTSN_01_REPOSITORY_AUDIT.md) · [verified architecture/flowcharts](OPENTSN_02_ARCHITECTURE.md)

Source prefixes used below: `R/` = ring switch RTL; `S/` = star switch RTL; `N/` = NIC/tester RTL; `T/` = TSNLight software; `G/` = Insight GUI. Their full repository paths are in report 1, §1.3. A proposed modification below is **not** a claim that the repository has already been fixed.

## 1. Decision in relation to your first objective

Your objective is a **modular, reusable Verilog TSN IP core** with guaranteed bandwidth, bounded latency, synchronization, traffic shaping, existing-Ethernet-MAC compatibility, and relevant IEEE 802.1 TSN support.

### Verdict

**Use this repository as a research/reference design and a possible source of selected mechanisms, subject to explicit rights. Do not use it unchanged as the promised TSN IP.** It is a board-specific experimental system with useful RTL and documentation, but the supplied source does not establish a portable, reproducibly buildable, interoperable or guaranteed-latency core.

The useful mechanisms are:

- a comprehensible **descriptor/payload split** with small fixed packet buffers;
- a simple **two-phase cyclic queue scheduler** and traffic-class admission policy;
- a separate **eight-stream test generator**, equal-slot gate-mask sequencer, counters and sampled receiver;
- static forwarding/configuration and telemetry examples spanning RTL, controller and UI.

The largest gaps are **rights, reproducible builds/dependencies, a MAC-independent packet/time contract, standard-profile synchronization, real egress TAS/guard handling, admission proofs and verification**. Fixing syntax alone does not close these gaps.

| Your requirement | What is actually available | What prevents claiming the requirement now |
|---|---|---|
| Modular/reusable Verilog IP | Source-level blocks for parsing, buffering, scheduling, control and measurement | Repeated conflicting module names; fixed widths/counts; implicit memory latency; FAST/board coupling; no complete IP package/build/test flow |
| Guaranteed bandwidth | Aggregate token policing in switch; per-template token requests in tester | A rate cap is not a minimum service guarantee; no complete per-stream reservation/enforcement or admission proof; RC can be starved by TS; controller programming incomplete |
| Bounded latency | CQF-like opposite-phase queue service; example controller latency heuristic | No proven arrival/clock/serialization/queue bounds; no transmit-time-to-close rule; downstream output buffering is outside scheduling control; small buffers can overflow |
| Synchronization | Fixed-role custom four-timestamp exchange; platform counter corrections | No demonstrated complete 802.1AS/gPTP profile/interoperability; custom encoding/timebase; no standards test suite; NIC uses a separate local counter |
| Traffic shaping | Switch discards token-deficient RC; NIC limits synthetic generation and masks requests | Switch behavior is policing, not waiting-based shaping; neither CBS nor ATS was established; NIC GCM is not a full egress TAS |
| Existing Ethernet MAC compatibility | FAST metadata interface and opaque FPGA-OS platform netlists | Need real packet adapter, framing/error/FCS semantics, CDC, flow control, timestamp hooks and bounded launch/departure latency; no generic AXI-Stream MAC wrapper supplied |
| IEEE TSN support | Mechanisms inspired by TSN and README goals | Names/README/manual claims do not establish conformance. Define selected standards, editions, options and a profile, then verify each |

**Rights are a release blocker:** `Readme.md:3–4` says no general license and learning-only without author permission. RTL headers reserve rights. Public source visibility is not a reusable-IP grant. Component-specific software licenses do not automatically license the RTL/netlists.

## 2. Standards: mechanism present versus conformance demonstrated

### 2.1 Set the scope before writing more RTL

TSN is a **family of standards**, not one universal feature checklist. The IEEE TSN task group describes deterministic connectivity in terms of bounded latency, low delay variation and low loss; its current overview lists IEEE 802.1Q-2022 and 802.1AS-2025 among the base standards. Qbv/Qch and other amendments are incorporated into later 802.1Q editions. Select the exact editions/profile required by your intended network, rather than advertising “supports all TSN.” [1](https://1.ieee802.org/tsn/)

For an initial MAC-independent egress IP, a reasonable **proposed project scope**, not a claim about OpenTSN, is:

1. A fixed, documented Ethernet link-speed/MTU and eight traffic classes with VLAN-priority classification.
2. A synchronized time/timestamp service and the hardware/software integration needed for a selected **802.1AS profile/edition**.
3. Real egress scheduled-traffic gating corresponding to selected **802.1Q scheduled-traffic/Qbv** requirements.
4. Explicit admission and ingress protection so admitted traffic remains within the engineered envelope.
5. Add **Qav CBS**, **Qch CQF**, **Qcr ATS**, **Qci PSFP**, redundancy, preemption or standardized management only where the intended profile/use case requires them. Do not label an unimplemented optional feature as supported.

IEEE's Qbv project description specifically concerns time-aware queue draining based on timing derived from 802.1AS, plus managed objects/protocol extensions and performance assurances in an **engineered LAN**. Gates alone are not that whole contract. [1](https://www.ieee802.org/1/pages/802.1bv.html)

### 2.2 Feature/gap matrix

The following is a high-level engineering mapping from the inspected source and official IEEE project/tutorial material. It is **not a clause-by-clause conformance assessment**; the full normative editions and profile-specific mandatory requirements still need to be obtained and reviewed.

| Standard / mechanism | Evidence in this repository | Assessment | Required work if selected |
|---|---|---|---|
| **802.1AS timing / gPTP** | `R/S/{PTP,PTP_1588,PTP_CTRL,CYC_SYNC,RX_PROC,TX_PROC,Manage_CTRL}.v`; platform correction interface | Custom static-role exchange, not demonstrated gPTP. Fixed all-ones destination/message patterns, mixed-radix timestamp, no identified complete Announce/selection/peer-delay/rate/port-state implementation. N/UM contains no PTP instance | Specify AS edition/profile/domain/roles; hardware ingress/egress event timestamps and correction path; validated clock/time representation, rate/offset control and holdover; implement remaining protocol state in RTL and/or a defined software stack; interoperability and timing-error tests. IEEE tutorial describes gPTP as an IEEE 1588 profile with link-delay/rate functions [3](https://www.ieee802.org/1/files/public/docs2017/tsn-farkas-intro-0517-v01.pdf) |
| **802.1Q scheduled traffic / Qbv TAS** | NIC `GCM` ANDs eight generation requests with a RAM-selected mask; switch EOS only alternates two TS queues | Useful gate concept, **not full switch TAS**. NIC has no arbitrary application TX queues, standard admin/oper/base-time/config-change machinery, variable interval list or guard/admission logic | Eight actual egress traffic-class queues; synchronized list execution; chosen standard operations/managed state; atomic activation; frame-length/link-rate-aware eligibility; close/open boundary and downstream MAC timing tests. Qbv mechanism is queue-draining scheduling, not just a periodic bitmap [1](https://www.ieee802.org/1/pages/802.1bv.html) |
| **802.1Qch CQF** | `qs` enqueues TS in current-phase Q0/Q1; `gc` drains the other | **Simplified CQF-like mechanism present.** Full bounded-hop timing, capacity/arrival-window protection and interoperability not demonstrated | Define cycle, phase, bounded clock/link/residence times and traffic envelope; enforce one-cycle capacity; guard against phase spill; handle late frames/config changes; prove buffer and per-hop bounds. IEEE tutorial describes alternating synchronized reception/transmission buffers [3](https://www.ieee802.org/1/files/public/docs2017/tsn-farkas-intro-0517-v01.pdf) |
| **802.1Qci PSFP** | Fixed PCP class policy and free-ID thresholds; one aggregate RC token bucket; NIC masked flow **statistics** | No complete inspectable per-stream filtering/gating/metering implementation. Counting masked five-tuples is not PSFP | Stream identification/handles, filters/max-SDU, per-stream gate and meter state, counters/actions, managed configuration and error behavior. IEEE Qci project explicitly targets stream-specific counting/filtering/policing/service-class selection [4](https://1.ieee802.org/tsn/802-1qci/) |
| **802.1Qav CBS** | No identified idleSlope/sendSlope/credit state; token buckets use byte counts | Token bucket **is not** CBS | Implement the selected credit-based algorithm with correct link/queue/gate interactions and prove bandwidth/latency under admitted load; do not rename RT/CT as credit. IEEE tutorials distinguish CBS from time gates and other queuing mechanisms [3](https://www.ieee802.org/1/files/public/docs2017/tsn-farkas-intro-0517-v01.pdf) |
| **802.1Qcr ATS** | No identified eligibility-time calculation/interleaved regulator | Not implemented in the inspected RTL | Eligibility-time/regulator state, queue organization, limits and management if ATS is in scope. IEEE overview describes ATS as a separate mechanism, not generic token-drop behavior [5](https://ieee802.org/1/files/public/docs2021/webinar-farkas-TSN-overview-1221.pdf) |
| **802.1Qbu + 802.3br preemption** | No inspectable MAC Merge, fragment/reassembly/verification or express/preemptable control in UM | Not demonstrated; hidden FPGA-OS internals cannot be credited without evidence | Requires a preemption-capable MAC/MAC Merge integration and selected protocol/management support, not just a UM scheduler change. Alternatively budget nonpreemptive blocking/guard time if the profile permits. IEEE tutorial separates bridge-side preemption and MAC-side IET [3](https://www.ieee802.org/1/files/public/docs2017/tsn-farkas-intro-0517-v01.pdf) |
| **802.1CB FRER** | Star bitmap replication; ring early tap | Replication alone is **not** FRER | Stream/sequence generation, path replication, recovery/elimination, history/reset handling and management if required. IEEE overview lists FRER as a separate standard [1](https://1.ieee802.org/tsn/) |
| **802.1Qcc configuration / reservation** | App called CNC, static route/resource files, custom update frames, TS config stub | No established standard UNI/configuration model realization or end-to-end deployed reservation | Chosen centralized/distributed model, validated traffic specs/topology, schedule/admission engine, atomic device provisioning with success/failure and actual hardware readback. IEEE configuration overview distinguishes CUC/CNC models and requirement/response behavior [5](https://ieee802.org/1/files/public/docs2021/webinar-farkas-TSN-overview-1221.pdf) |
| **802.1Q bridge behavior** | Fixed single-VLAN PCP mapping, static ring policy or 12 destination entries; platform MAC handling | Not a general standards-verified VLAN-aware learning bridge | Decide end-station egress IP versus bridge product; add only required VID/priority/filtering/multicast/loop-control behaviors and test them. Lack of bridge features is not necessarily a blocker for a deliberately scoped end-station core |

Important nuance: not every project must implement CBS, ATS, FRER, PSFP, preemption and CQF simultaneously. The blocker is **claiming an undefined standards set without a conformance/traffic model**, not simply lacking every optional mechanism.

Likewise, Qcc configuration information is specified independently of a particular schema/encoding/transport. A custom transport is **not by itself proof of nonconformance**. The concrete gaps here are incomplete TS provisioning, an unaligned resource model, and no demonstrated required configuration/response behavior—not merely the choice of JSON or proprietary frames. [5](https://ieee802.org/1/files/public/docs2021/webinar-farkas-TSN-overview-1221.pdf)

## 3. What to reuse, how to extract it, and what to replace

All reuse recommendations below are **conditional on obtaining appropriate rights**. “Reuse the idea” does not imply permission to copy copyrighted implementation text. Retain provenance and license notices for any authorized reused files.

### 3.1 Selection matrix

| Candidate | Recommendation | How to reuse it | Required modifications / acceptance evidence |
|---|---|---|---|
| `pke` fixed class/key extraction; NIC `fsm` parse/mask pattern | **Adapt selected parser ideas** | Split an ingress parser/classifier from the rest of ESW; output explicit fields/class/stream handle rather than overloaded FAST metadata | Parameterize bus width, VLAN policy and traffic-class mapping; respect valid/ready and bad-frame status; handle required tagged PTP/headers/MTU; reject unsupported/malformed formats deterministically; test single/stacked VLAN/IPv4 options/IPv6 only as required |
| `qs`/`mb` descriptor queues | **Reuse architecture, rewrite contracts** | Keep descriptors separate from payload; instantiate parameterized per-class FIFOs; optionally support CQF paired-queue mode | Clear every output write strobe each cycle, define one acceptance transaction, enforce full/empty rules and abort/reclaim; explicit FWFT/registered FIFO interface; tests for consecutive descriptors, all-full and simultaneous enqueue/dequeue |
| `data_cache`/`data_ctrl`/`addr_mgmt` | **Substantial redesign before functional reuse** | Start with fixed blocks if the small MTU/port count suits your demonstrator; expose allocate/write/commit/read/free transactions | Fix ownership sequencing, particularly star early return; one free event after last reader completes; oversize/abort handling; reset initialization complete flag; parameterized sizes and RAM latency; prove no double allocation, stale read or ID leak |
| `eos`/`gc`/`ts` CQF/priority concept | **Adapt only if CQF is in your chosen design** | Make cycle-phase eligibility a selectable scheduler backend on the new descriptor queues | Shared synchronized time; deterministic gate/phase transitions; explicit one-hot dequeue; no hidden idle-cycle contract; remaining-wire-time/guard rules; admission bounds. Separate RC policing from scheduling. Does not become Qbv TAS by renaming |
| NIC `GCM` | **Useful seed for gate-list sequencing; not drop-in TAS** | Extract word/slot-mask indexing as a reference test model; build a separate list engine driving actual egress queue gates | Standard-scoped entry operations/intervals, admin/oper storage, base-time/cycle-time/config-change, atomic update; rational time units; clock-step behavior and frame-admission guard; prefetch latency tests |
| Switch `gc` token logic; NIC `TGR` | **Algorithm/reference only; rewrite arithmetic/interface** | Implement a separately testable token policer or regulator when needed | Define byte/wire accounting and refill units; widened saturating arithmetic, single-edge state, minimum/zero-rate behavior, per-stream/per-class separation. If traffic must wait, keep it queued. If CBS/ATS is required, implement the different algorithm rather than rebranding tokens |
| Star `pfw`/`pac` table/replication | **Optional static-forwarding backend** | Small configured DA→egress-mask lookup is reasonable for a fixed demonstrator; keep forwarding independent of TSN egress scheduling | Parameterize entries/ports/VID; atomic table commit; reject/handle unknown addresses per spec; per-copy reservation/reclamation; correct counter typo; separate multicast/FRER/tap semantics and control-plane trust |
| Ring `pfw`/`pac`/`goe` | **Keep only in a deliberate ring-specific mode** | Useful for reproducing the original experiment; make topology policy a replaceable module | Remove direct local/tap bypasses from guaranteed traffic paths or explicitly exclude them from guarantees; define loop prevention and route changes; obtain/validate matching board interface |
| `PTP` subsystem | **Reference/replace for standards target** | Study timestamp extraction, correction distribution and hardware event paths; expose a new clean time/timestamp API | Do not preserve custom wire protocol as claimed 802.1AS. Pair validated hardware timestamp/clock control with a selected AS protocol implementation; calibrate MAC/PHY delays and test independent peers |
| `lreport`/`lupdate`, NIC `LAU`/`PHU`/`ARM` | **Reuse control/telemetry concepts, not wire ABI unchanged** | Build register/config schemas with counters and inactive-bank updates; optional legacy-control adapter outside the core | Standard bus adapter (e.g. AXI4-Lite or Wishbone), shadow/commit, bounds/version/error checks, authorization, snapshot counters; remove hard-coded destination/source MACs and live partial updates; packet-boundary template-bank switch |
| `ebm`/ring `goe` | **Adapt packet-read/output concept** | One frame-in-flight egress reader is simple for an initial store-and-forward port | Explicit valid/ready, end-of-read versus end-of-wire distinction, backpressure, route tag not magic metadata offsets, error/drop completion, no stale control latches |
| NIC `PGM`/`DRM`/`PHE`, eight `fsm`, `ssm*` | **Best reused as verification/test instrumentation** | Generate background/TS/RC classes, sequence IDs and received samples around the new IP | Remove fixed clock/metadata assumptions, repair checksums when needed, control sampling/drop reporting, add true MAC departure/arrival timestamp correlation, randomize lengths/gates/bursts. These do not replace real application packet queues |
| `ping_cnt`, debug marker paths | **Exclude from production datapath** | Keep only an optional test-only monitor | Do not overwrite protocol metadata for ping/debug counting; remove fixed IPv4/ICMP offsets from guaranteed forwarding |
| Generic FAST archive (`gpp/gke/gme/gac/goe`) | **Separate reference, not an automatic dependency** | Use only if you intentionally retain the FAST match/action ecosystem | External matcher, many missing memory blocks, incompatible module names and board-top version mismatch. Avoid adding this complexity to an eight-class egress IP without a concrete need |
| FPGA-OS `.edf`, `.bit`, `BOOT.bin`, XDC | **Not portable reusable IP** | At most retain as an explicitly licensed board-specific experiment backend | Obtain matching vendor tooling/rights/interface implementation and a source/build manifest; reimplement a portable MAC/time adapter for the actual project. Do not infer internal timing or standards features from a stub |
| TSNLight planner/config and Insight | **Reference/prototype utilities** | Reuse data-model/telemetry ideas after license review; use as scaffolding for test tooling | Complete TS provisioning, generalized routes, units/byte order, safe TCP/JSON parsing, reproducible build, live hardware capabilities/readback and verification. Not a standards-compliant CNC merely by name |

### 3.2 Sensible extraction order

1. Choose **one** starting mode: a single MAC-facing egress with eight classes and TAS, or a deliberately CQF-only research prototype. Do not combine ring switch, star switch and NIC wholesale.
2. Define a clean Ethernet-frame/descriptor/time/register interface and write test models first. Treat FAST ingress/egress as optional adapters around that interface.
3. Bring up generic FIFOs/RAM wrappers and a proven packet allocator. Port parser/queue logic only after their transaction contracts are explicit.
4. Implement synchronized time and actual egress scheduling, then optional shaping/policing. Keep generation/telemetry in the verification environment until core invariants pass.
5. Add multiport forwarding/replication and an admission/configuration compiler only after a single-port timing contract is measured and proven.

This preserves valuable concepts while avoiding dependence on opaque MAC/platform behavior and accidental source-set mixing.

## 4. What was actually checked — reproducible evidence

### 4.1 Static HDL checks

Tools used: **pyslang 12.2.0**, **Yosys 0.72** (`fef57373c`, via `yowasp-yosys 0.72.0.0.post1310`). Vendor memories were **not** fabricated or stubbed to claim a successful full compile. The original source was not patched for these checks.

Separate-file Slang compilation produced the following error categories under its default settings:

| Source set | Unknown module locations | Declaration-use ordering | Mixed/missing timescales | Other hard error | Total errors |
|---|---:|---:|---:|---:|---:|
| Ring | 18 (10 distinct RAM/FIFO types) | 16 | 14 | 1 unnamed module instance | 49 |
| Star | 18 (same 10 types) | 16 | 13 | 0 | 47 |
| NIC | 2 RAM types | 0 | 14 | 0 | 16 |

There were additional warnings: truncated/expanded ports, unconnected ports, missing case defaults, old source encoding/no final newline and debug attributes. **These are not 112 independent hardware bugs.** In particular, timescale and old non-ANSI declaration diagnostics depend on compilation-unit/tool rules. Grouping files into one Slang syntax tree inherits timescales differently and reduces those counts. Missing dependencies and the malformed ring instance remain concrete reproducibility problems.

Minimal reproduction (install the stated tool version in an isolated environment if needed):

```python
from pathlib import Path
from collections import Counter
from pyslang import syntax, ast

for variant in ("tsn_switch/um_code/环形", "tsn_switch/um_code/星形",
                "tsn_nic/um_code"):
    compilation = ast.Compilation()
    for source in sorted((Path("src/硬件代码") / variant).glob("*.v")):
        compilation.addSyntaxTree(syntax.SyntaxTree.fromFile(str(source)))
    diagnostics = compilation.getAllDiagnostics()
    print(variant, Counter(str(d.code) for d in diagnostics))
```

Yosys frontend/hierarchy check, one source set at a time:

```bash
# Run from repository root; choose only one of these file sets per invocation.
yowasp-yosys -Q -T -p 'read_verilog src/硬件代码/tsn_switch/um_code/环形/*.v; hierarchy -check -top um'
yowasp-yosys -Q -T -p 'read_verilog src/硬件代码/tsn_switch/um_code/星形/*.v; hierarchy -check -top um'
yowasp-yosys -Q -T -p 'read_verilog src/硬件代码/tsn_nic/um_code/*.v; hierarchy -check -top UM'
```

Observed terminal errors (ordering of the first missing cell can vary with file order):

```text
ring: .../环形/um.v:342: ERROR: syntax error, unexpected '(', expecting TOK_ID or '#'
star: ERROR: Module `\mux_fifo_w1_d64' referenced in module `\MUX'
      in cell `\parser_vfifo' is not part of the design.
nic:  ERROR: Module `\ram_128_64' referenced in module `\UM'
      in cell `\cache_pkt_hdr' is not part of the design.
```

Leaf `prep; check` runs were also performed on ring `CYC_SYNC`, ring `gc`, star `pac`, and NIC `TGR`. Yosys warned about **32 conflicting `send_sync_cnt` bit drivers** during CYC_SYNC processing. Later optimization/check stages reported no remaining problems for that optimized leaf; this is not evidence of a usable whole PTP implementation. The other checked leaves returned without structural check errors; their algorithms/interfaces were not thereby functionally certified. Unused debug counters may disappear in synthesis, so structural optimizers are not reliable detectors of the star telemetry typo.

### 4.2 Bounded sequential check: QS stale writes

`R/qs.v:73–95` sets only the chosen queue's write strobe inside a recognized-class input branch. The strobe for a previously selected queue is not cleared until an idle/unrecognized input cycle. This exact-source SAT trace demonstrates the resulting module-level assumption:

```bash
yowasp-yosys -Q -T -p "read_verilog src/硬件代码/tsn_switch/um_code/环形/qs.v; \
prep -top qs; async2sync; opt; \
sat -seq 4 -set rst_n 1 -set in_qs_time_slot_flag 0 \
-set in_qs_md_wr 0 -set in_qs_md 0 -set-at 1 rst_n 0 \
-set-at 2 in_qs_md_wr 1 -set-at 2 in_qs_md 6340608 \
-set-at 3 in_qs_md_wr 1 -set-at 3 in_qs_md 2146305 \
-show in_qs_md_wr -show in_qs_md \
-show out_qs_md0_wr -show out_qs_md1_wr \
-show out_qs_md2_wr -show out_qs_md3_wr"
```

Shell line continuations above keep the `sat` arguments in one Yosys command; this exact Markdown command was rerun successfully. Decimal 6,340,608 is `(3<<21) | (96<<9) | 0` (TS); 2,146,305 is `(1<<21) | (96<<9) | 1` (RC). Both descriptors specify a nonzero 96-byte FAST length (32 metadata +64 Ethernet bytes), with IDs 0/1 and output selector 0. This is an isolated control-strobe test, not a complete packet-path arrival scenario. The same overlap was first observed with zero-length descriptor fields, then reproduced with the nonzero lengths above.

| SAT time step | Input write/class | Q0 write | Q2 write | Meaning |
|---:|---|---:|---:|---|
| 1 | reset | 0 | 0 | reset state |
| 2 | TS descriptor | 0 | 0 | before registered result appears |
| 3 | RC descriptor, consecutive | 1 | 0 | TS result |
| 4 | idle input | **1** | **1** | stale Q0 strobe overlaps Q2 result |

Ring/star QS logic is the same. The normal top-level path emits one descriptor per packet, usually separated by many clocks, which can mask this issue. Thus this is a **verified local counterexample for consecutive descriptor inputs and a portability/contract defect**, not a claimed observed network loss under the supplied packet timing. Fix by defaulting all queue-write strobes to zero on every active clock, then setting only the accepted destination; add one-hot/enqueue-count assertions.

No full-system functional simulation or proof was run. No “100% coverage” or conformance result is implied by a four-step trace.

### 4.3 C syntax checks

Native `gcc -fsyntax-only -Wall` was run on `T/src/main.c` and each `T/lib/lib*/*.c` implementation except the manual `main_*`/`test_*` harnesses, for topology values 0 and 1, defining `TSN_APP_CNC=1`: **30 translation-unit/configuration combinations**. Result: **28 passed syntax checking; two `south_io_cnc.c` cases failed at missing `libnet.h`**. Warnings included type signedness, unused variables and older cJSON indentation.

Reproduction from the repository root:

```python
import subprocess
from pathlib import Path
root = Path("src/软件代码/TSNLight")
files = [root / "src/main.c", *root.glob("lib/lib*/*.c")]
for topology in (0, 1):
    for source in files:
        if source.name.startswith(("main_", "test_")):
            continue
        result = subprocess.run([
            "gcc", "-fsyntax-only", "-Wall", f"-DTOPOLOGY_TYPE={topology}",
            "-DTSN_APP_CNC=1", str(source)
        ], capture_output=True, text=True)
        print(source, topology, result.returncode, result.stderr)
```

This did **not** link libraries, cross-compile for ARM, build the Qt apps, test every preprocessor mode, or execute network/board I/O. The manual CNC filename-case error and incomplete/stub functionality are independent source findings, not consequences of missing libnet in this sandbox.

### 4.4 Binary/archive checks and limits

- Enumerated 461 original tracked files, seven ZIPs, one nested ZIP and the RAR; read all 89 Verilog files including archive members. Report 1 has the complete ledgers.
- `.edf` signatures are Xilinx opaque payloads; plain-text cell-name searches are **not valid evidence about their contents**. No claim is made that missing UM FIFO definitions are or are not hidden inside a platform netlist. The developer manual nevertheless instructs adding needed FIFO/RAM IP, and the source-only builds lack their standalone definitions/settings.
- Boot-image SHA-256 values establish that bundles differ, **not** what source each implements:

| Tracked image | SHA-256 |
|---|---|
| `bin/tsn_switch/BOOT.bin` | `8ca15eb784daaaddbaf1a2a57355b064c3bbf3320d7970c4a0fd59933fbe3c6e` |
| `src/硬件代码/tsn_switch/um_code/星形/BOOT.bin` | `d24e7160506843dfd81ae99039c6893430a26a07827cfc0e9073660f1cb781b4` |
| `bin/TSNNic/硬件/BOOT.bin` | `e2cca5839d50f4fe28214ff13832d85f2dc9673c8e1bdb0bb748b219d4cc6d32` |
| `tool/ANT测试仪/BOOT.bin` | `3b63747abd809c2bba0f6461c05273e60cab9d29a5acb0b8cc2812912b8e1c1d` |
| `tool/流量分析器/BOOT.bin` | `6c7c7d9312bf9cfa623c19edbd1584f3c51d2c5aba547fd3d4c5cd283d29e00b` |

No bundled executable or deployment script was run, no FPGA synthesis/implementation was completed, and no independent hardware latency/synchronization/compliance result was obtained.

## 5. Defects, risks and remediation priorities

**Confidence categories:** **verified source/tool finding** means directly observed in text/tool output; **conditional risk** means a plausible failure mode still requiring a targeted test and an interface/traffic assumption; **architectural gap** means the requested product behavior is not established by these sources. Severity refers to reuse in your project, not an assertion that the historical demonstration never worked.

| Priority / category | Finding and evidence | Impact / required action |
|---|---|---|
| **P0 — rights blocker** | Root learning-only warning, reserved-rights RTL, opaque netlist provenance | Obtain explicit use/modification/distribution permission and review vendor/third-party terms before delivering derived IP |
| **P0 — verified build blocker** | `R/um.v:342`, unnamed `goe (` instance; Yosys frontend rejects | Name the instance in a separately reviewed fix; reconcile top ports/counters and rerun independent toolchains |
| **P0 — verified source dependency gap** | Ten unresolved switch RAM/FIFO type names, two NIC RAM types; no recovered XCI/project scripts | Supply explicit behavioral/synthesizable wrappers or pinned legal vendor IP definitions, read latency/FWFT/reset settings and a scripted project |
| **P0 — architectural guarantee gap** | `gc` occupancy/phase checks and `GCM/TSM` request gating have no wire-time-to-close admission | No bounded-latency/gate-departure claim without link-rate/MTU/guard/downstream-latency model; build a MAC-aware egress commit contract |
| **P0 — synchronization scope gap** | Custom PTP-family encoding/role/timer; no AS interoperability test; NIC independent local time | Replace/complete time service and selected AS protocol integration; test against an independent peer before using schedule guarantees |
| **P1 — conditional ownership race** | Star returns ID to free FIFO at read-request start (`S/addr_mgmt.v:184–201`), unlike ring completion | Under exhaustion a new write can share an ID with an ongoing read; exact corruption depends on FIFO/RAM/pipeline timing. Reproduce with matching memory models; prefer free-after-read-done, prove ownership |
| **P1 — verified structural warning** | `send_sync_cnt` assigned in two CYC_SYNC always blocks (`R/S/CYC_SYNC.v:36–50,123–128`); Yosys warns about conflicting drivers | Single sequential owner, remove/clean unused debug state; validate clock correction independently. Do not count optimizer removal as verification |
| **P1 — verified telemetry bug** | `S/pac.v:748–752`, port-2 idle branch writes `esw_pktout_cnt_1 <= esw_pktout_cnt_2` | Corrupts port-1 counter updates/reporting; assign/hold port-2 counter correctly and test all independent output combinations |
| **P1 — verified local counterexample** | Consecutive different-class QS input leaves old write high (`R/S/qs.v:73–95`, §4.2) | Duplicate/stale descriptor enqueues if reused with consecutive accepted descriptors. Explicit default strobes, one-hot writes and accepted/enqueued-count equality |
| **P1 — conditional scheduler contract** | TS only sets the selected read-enable in matched `casex` branches (`R/S/ts.v:65–75`) | Usually cleared by a GC idle round, but not safe as a generic independent arbiter. Rewrite with one-hot default and formal checks; do not claim an unconditional top-level failure from this alone |
| **P1 — storage/flow-control gap** | MB full outputs unused; payload writer has no enforced block-length bound; many FSMs keep writing through packet-internal data_wr gaps | Define/adapt frame-contiguous contract or truly support stalls. Enforce maximum frame, reserve storage before accepting, handle invalid/aborted frames, prove no overflow/desynchronization |
| **P1 — live configuration gap** | `lupdate` fields and NIC LAU GCL/parameters updated in place; PHU bank flips without explicit DRM-idle handshake | Truncated or concurrent updates can combine old/new state; atomic shadow/validate/commit with scheduled activation and packet-boundary template switch |
| **P1 — verified software incompleteness** | `T/lib/libsched/flow_config.c:28–31` stub; `T/src/main.c:119` scheduling commented | Reported planning success is not actual TS flow provisioning. Finish end-to-end config/readback or exclude the planner from deliverable claims |
| **P1 — verified software interfaces** | RC config uses base `bd_cfg.sw_mac` instead of indexed entry; assigns `htonl(...)` to 16-bit `cfg.tb_rate` (`flow_config.c:44–46`) | Wrong switch/rate possible, especially little-endian truncation; use correct per-hop array element and explicit 16-bit wire encoding, test serialized bytes |
| **P1 — build/version mismatch** | Manual CNC source case (`T/src/makefile:36`); generic board top `.ctrl_valid()` absent in its UM; lookup width 6 vs16 | Separate file sets, correct recipe/version pairing and schema; build from a clean checkout with pinned dependencies |
| **P2 — disconnected/mismatched telemetry** | Ring GOE counter inputs open (`R/um.v:194–197`); RX type width 5→4 (`R/S/PTP_1588.v:164`); ring slot parameter16→32 | Wire real counters or mark unsupported; explicitly size fields/ports; remove undriven unused local-MAC outputs; test report ABI and counter snapshots |
| **P2 — time/config parameter risks** | Ring phase depends on exact residue; star has fallback logic; unsupported exponents/default cases sparse; hard-coded clocks/refill intervals | Validate units/ranges, monotonic schedule epoch and time jumps; make clock period/tick and rate units capabilities, not incidental constants |
| **P2 — NIC measurement limits** | Fixed packet offsets/checksums, sample_freq=0 underflow, no backpressure on ARM/SSM, packet counter rather than complete MAC error path | Define valid instrument ranges; reject invalid config; track every dropped/invalid/sample-overflow event; use calibrated MAC timestamps for performance evaluation |
| **P1 — deployment/security debt** | Plaintext credentials/fixed targets in historical upload workflow; unauthenticated management; privileged `/dev/mem` SDK access | Do not execute/reuse defaults; rotate credentials on real affected systems, key-based deployment, trusted management boundary, bounded parsers and safer driver access |

A report-format inconsistency also merits a packet-byte test: star `lreport` metadata total length is 336 bytes, but another embedded length field is 272 (`S/lreport.v:325–465`). The exact receiver interpretation must be checked before claiming malformed-packet impact. Inventory explanations flag additional leaf-specific limits; not every warning is promoted to a confirmed functional bug.

## 6. Making bandwidth and latency guarantees real

### 6.1 Define an explicit traffic contract

For each admitted stream, record at least:

- identification/class, ingress/egress/path, source period or arrival envelope, frames per interval, maximum frame size and burst;
- link speed at each hop, required latency/jitter/loss guarantee, tolerated failure/clock conditions;
- gate/scheduler mode, route/phase, maximum clock error, configuration epoch, and behavior for excess/late traffic.

A fixed PCP mapping does not distinguish two independent streams of the same priority. A token bucket that discards excess RC only caps an aggregate **offered/forwarded** rate; it does not reserve service against higher-priority TS. The new IP must enforce the admitted envelope and preserve a service allocation for conforming traffic.

### 6.2 Use wire-time, not UM transfer-time, accounting

At 125 MHz the UM moves 16 bytes every 8 ns when continuous (16 Gbit/s raw packet-data width). The board links described are 1-Gbit/s. Therefore EOS finishing a packet or observing a low output-FIFO occupancy says little by itself about its final departure relative to a gate edge.

For nonpreemptive Ethernet, a useful planning equation is:

```text
T_wire(L) = 8 * (L + 8 + 12) / link_rate
```

Here `L` is the MAC frame length **including FCS** in bytes, 8 is preamble/SFD, and 12 is IFG. Adapt this accounting if the MAC-facing length omits FCS (add four bytes), or if a selected physical encoding/profile changes the model. This is an engineering model, not a measured repository result.

Example: 1,518-byte MAC frame at 1 Gbit/s occupies about **12.304 µs** with preamble/IFG. The switch slot exponent is nominally `2^n ×8 ns`, not `2^n ns`:

| Exponent n | Nominal slot duration | Implication |
|---:|---:|---|
| 7 (ring reset default) | 1.024 µs | Too short to contain a full-size nonpreemptive frame |
| 10 (star reset default) | 8.192 µs | Still shorter than that example full-size wire time |
| 14 (software help default) | 131.072 µs | Not the controller admission model's hard-coded 250 µs |
| 15 | 262.144 µs | Close to, but not equal to, 250 µs |
| 16 | 524.288 µs | Upper exponent explicitly handled by current switch case logic |

This does **not** prove those defaults always cause failure: actual tests may use shorter frames/configured larger slots and constrained loads. It proves that source defaults plus a phase bit do not establish the requested general latency bound.

For a scheduled window, budget something like:

```text
sum(admitted frame wire times)
  + guard/nonpreemptive blocking budget
  + clock-error margins
  + bounded implementation/MAC launch jitter
  <= allocated usable window
```

The exact margins and gate/frame-hold behavior must follow the selected standard/profile and MAC contract. An opaque downstream FIFO of unbounded scheduled-to-wire delay invalidates this simple budget; move the scheduling commit point close to the MAC or explicitly bound that FIFO.

### 6.3 Token units and aggregate capacity

- Switch `gc` refills `rate` bytes every **1,000 clocks**, nominally 8 µs, not once per CQF slot. Ignoring wrap/overhead/quantization, a value R gives approximately **R Mbit/s of charged bytes** at 125 MHz. `qs` charges FAST length minus 32 for RC; establish whether platform lengths include FCS and add preamble/IFG to physical-capacity admission separately.
- Switch buckets start empty. Deficient RC is read and dropped, not queued until enough credit arrives. If you require non-dropping rate shaping, refill must feed eligibility/holding, not unconditional select-and-discard.
- NIC TGR refills by its configured rate once per **NIC slot** and charges frame length+4. Changing slot duration changes the effective byte rate. Do not copy the switch's rate conversion into the tester or vice versa.
- Arithmetic needs widened intermediate additions/subtractions and saturation. A comparison after a fixed-width overflow is not a mathematically correct saturating bucket.
- One ring cache has only **16 total packet blocks**, shared across all four descriptor queues and both ring destinations. It does not hold 16 packets per traffic class per output. Star has 16 blocks **per physical egress cache**. Reserve enough simultaneous old/new-cycle backlog plus lower-class/control traffic and in-flight writes/reads.

### 6.4 Derive and verify an end-to-end bound

For an engineered path, define and bound every term, for example:

```text
D_max <= endpoint_TX_bound
       + sum_over_hops(parse/store_bound + queue_bound
                       + serialization_bound + propagation_bound)
       + endpoint_RX_bound
```

Do not double-count terms if store/queue/serialization overlap; state the precise model. A CQF derivation can become tighter by correlating cycles across hops, but only after proving phase, traffic-capacity and late-arrival assumptions. The controller's `(path_len+1) ×250 µs` expression (`T/lib/libsched/flow_sched.c:36`) is **a heuristic under unstated/mismatched assumptions**, not that proof.

At minimum, prove: conforming arrivals fit each cycle/window; no queue exceeds its reserved capacity; lower-priority blocking is bounded; synchronization stays within its declared error; downstream latency is bounded; reconfiguration occurs only at an agreed epoch; excess traffic cannot invalidate other streams' guarantees. Guarantee loss/latency for **conforming admitted traffic under specified assumptions**, not arbitrary overload or link failure.

## 7. Proposed modular IP architecture — new work, not existing RTL

```mermaid
flowchart LR
    RX["Existing MAC RX\nframe + byte enables + errors"] --> AD["MAC/FAST adapter + CDC\nframe validation / timestamp tag"]
    APP["Application / host frame source"] --> AD
    AD --> PAR["parser + stream identification\nclass / egress / length"]
    PAR --> POL["admission / per-stream protection\noptional selected PSFP backend"]
    POL --> BUF["packet store + ownership\nallocate / commit / abort / free"]
    POL -. "descriptor" .-> Q["per-egress class queues\noptional CQF paired queues"]
    Q -. "head descriptors" .-> SCH["scheduler\nTAS and selected shaper/CQF backend"]
    SCH -. "read/commit grant" .-> BUF
    BUF --> TXAD["bounded TX adapter\nframe launch handshake"]
    TXAD --> TX["Existing MAC TX\nready / timestamp / preemption capabilities"]
    TX -. "accept / departure timestamp" .-> SCH
    TIME["time service\nselected AS integration + clock control"] -. "time + quality/error bound" .-> SCH
    RX -. "RX timestamp events" .-> TIME
    TX -. "TX timestamp events" .-> TIME
    REGS["register/config interface\nshadow / validate / commit epoch"] -.-> TIME
    REGS -.-> PAR
    REGS -.-> POL
    REGS -.-> SCH
    MON["snapshot counters / fault telemetry"] -. "status" .-> REGS
```

ASCII equivalent:

```text
MAC/application -> adapter/CDC -> parser/stream ID -> protection/admission
                                                     | payload     | descriptor
                                                     v             v
                                                packet store   class queues
                                                     ^             |
                                                     |       scheduler/shapers
                                                     +---grant-----+
                                                     |
                                          bounded launch adapter -> MAC TX

shared time service + hardware timestamps -> scheduler
shadowed register/config plane -> all blocks; counters/faults -> snapshots
```

### 7.1 Interface contracts to freeze

| Interface | Proposed contract |
|---|---|
| Frame stream | A documented AXI-Stream-like or equivalent valid/ready stream with byte enables, end-of-frame, error and immutable frame tag; define handling of malformed/aborted frames and internal bubbles |
| Descriptor | Packet handle/generation, actual length, ingress/egress, class/stream handle, timestamp tag and relevant scheduling state. No magic reuse of FAST dmid/ping-marker bits |
| Buffer manager | Allocate/reserve before admission; explicit commit on valid frame and abort on invalid frame; free exactly once after all readers/copies finish; parameterized maximum frame/depth |
| RAM/FIFO wrapper | Latency/read mode, full-depth encoding, reset/read-during-write semantics and all clock domains explicitly parameterized/tested; vendor implementation behind one stable interface |
| Time | Chosen seconds/nanoseconds/fraction representation or well-defined internal tick scale with lossless conversions; monotonic schedule epoch, time-valid/quality/error bound, controlled frequency/offset adjustment |
| MAC TX | Distinguish stream transfer complete, MAC accepted/committed frame, and actual start-of-frame departure. Bound launch latency. Correlate hardware timestamps by tag; define behavior if MAC stalls/link speed changes |
| Configuration | Version/capability discovery, checked units/ranges, inactive-bank writes, validate, atomic epoch-based activation, readback/error status, safe defaults, authorized management path |
| Telemetry | Snapshot epoch, clear semantics, rollover/saturation policy, per-reason drops, queue high-water marks, missed-window/time-invalid events and actual MAC error/overflow counts |

MAC compatibility needs more than data-width matching. Specify whether FCS is stripped/generated, minimum padding, byte order/tail masks, maximum frame, RX bad-frame indication, TX backpressure, full-duplex/link-rate assumptions, timestamp reference point and clock-domain crossings. Preemption cannot be promised for an arbitrary existing MAC that lacks the needed MAC Merge capabilities.

An implementation may keep protocol-heavy synchronization/control in software while the Verilog implements timestamps, clock control and deterministic datapath. If the deliverable must be **entirely hardware**, that is an additional scope decision: write and verify the required protocol state machines too. Neither choice should be hidden behind the word “PTP.”

## 8. Implementation roadmap with exit criteria

No calendar estimates are asserted: effort depends on the chosen standards/profile, ports, MACs, link speeds and rights. Each phase has a measurable gate.

| Phase | Work | Exit criterion |
|---|---|---|
| **0. Requirements and rights** | Decide end station vs bridge, supported MAC interfaces, speeds/MTU/queues/streams, FPGA/tool targets, standards editions/options and guarantee assumptions; obtain permissions/licenses | Written requirements/claims matrix and component provenance; no unresolved redistribution/reuse blocker |
| **1. Reproducible reference baseline** | Independent file lists, named ring instance, clean declarations/resets/strobes, correct counters/ports, matching memory models, legal pinned vendor IP or portable replacements; archived top compatibility; safe build recipes | Clean-checkout scripted elaboration/simulation; no unresolved modules; documented justified warnings; no destructive board steps in CI |
| **2. Portable single-port datapath** | New stream/descriptor/ownership contracts, parser, parameterized store/queues, MAC adapters/error/CDC behavior | Data integrity, no overflow/double free, valid abort handling, full-rate/backpressure/random-length tests and invariants pass |
| **3. Time service and synchronization** | Hardware ingress/egress timestamps; clock/time API; selected AS protocol integration, quality/holdover and calibration | Independent-peer interoperability; measured timestamp/clock-error envelope under declared load/drift conditions; schedule disabled safely when time invalid |
| **4. Actual scheduling/protection** | TAS admin/oper/list/activation and guard logic; chosen CQF/CBS/ATS/policing backend; verified units/arithmetic and admission model | Gates obey selected requirements; no unauthorized transmission start; conforming service/latency guarantees demonstrated in model/tests; overload contained |
| **5. Configuration and multiport** | Atomic multi-register/port epochs, static/required forwarding, replication ownership, real provisioning compiler/readback and topology capability model | Reconfiguration cannot corrupt an in-flight frame or mix epochs; multiport contention/replication/route cases pass; planner output matches device state |
| **6. FPGA and standards validation** | Synthesis/timing/CDC, MAC integration hardware tests, independent standards/profile testing, resource scaling and documentation | Reproducible timing-closed builds, documented PPA at target parameters, requirement-to-test traceability, measured bounds and qualified conformance claims |

You may use the NIC generator earlier as a separate test instrument, but first validate its clocks, counter/timestamp reference points and loss/sample behavior. A self-contained generator/receiver pair sharing the same assumptions is not an independent compliance oracle.

## 9. Verification plan required before a guarantee claim

| Test layer | Essential cases / properties |
|---|---|
| Protocol/stream unit tests | All required frame sizes and tail masks, valid/invalid/truncated/oversize frames, back-to-back packets, packet-internal stalls, unsupported EtherTypes/VLANs/headers, exact class and stream mapping |
| FIFO/allocator formal or exhaustive small-parameter tests | Free+reserved+committed+reading ownership equals capacity; no duplicate live ID; no read of uncommitted data; no leak after drop/abort; no read/write collision outside declared RAM semantics; replication frees only after last reader |
| Scheduler properties | Exactly one legal dequeue per grant; no selection from empty/closed gate; no double charge; conforming queue service within bound; phase enqueue/drain separation; guard/admission accounts for actual frame length/link rate |
| Rate/shaper arithmetic | Zero/minimum/maximum rate and depth, saturation/overflow/underflow, refill+debit same cycle, idle-to-active and stop/start transitions, quantization error, window/gate interactions and malformed configuration |
| Time/synchronization | Tick/second rollover, negative/positive correction, rate changes, reset, loss of sync/holdover, asymmetry assumptions, selected profile messages/roles, timestamp tag accuracy and no unbudgeted gate jumps |
| GCL/configuration | Shortest/longest intervals, wraparound, base-time in past/future, admin/oper activation races, mid-packet writes, bank switch during template read, bad lengths/parameters, reset and safe disable |
| Port/MAC integration | RX errors, TX stalls, output-FIFO pressure, minimum IFG/padding/FCS policy, actual departure versus UM completion, CDC/reset sequencing, selected speed changes, optional preemption protocol |
| Adversarial traffic | Misclassified/excess/babbling stream, all classes saturated, near-full buffers, broadcast/multicast replication, congested destination, delayed management/PTP, legal minimum frames and maximum bursts |
| System timing | Multi-hop phase alignment, worst arrival phase, all admitted paths under cross-traffic, maximum frame blocking, bounded clock offset/drift, endpoint/link/implementation delay terms, loss/latency/jitter checked against model |
| Hardware/tool implementation | Pinned build/file/IP manifests, synthesis warnings/latch/multiple-driver audit, target Fmax and timing closure, memory utilization, CDC analysis, reset recovery and independent captures |
| Management/software | Exact byte-order/packing tests, topology-dependent report lengths, malformed TCP/JSON/command input, reconnect/partial/coalesced messages, atomic counter snapshots and configuration success/readback |
| Interoperability/conformance | Independent selected-802.1AS peers and the applicable 802.1Q/profile test procedures; preserve captures/results and map every public claim to a test/requirement |

Suggested tools for future work include a cycle-accurate simulator (e.g. Icarus/Verilator with Python/cocotb tests), formal assertions on small parameterizations, synthesis/CDC tools for the selected FPGA, and calibrated hardware packet/timestamp capture. These are **recommendations**, not tools/tests claimed to have been run in this audit beyond §4.

## 10. Claims you can and cannot make now

### Defensible now

- “The repository contains a FAST/OpenBox experimental TSN-oriented environment with ring/non-ring switching, simplified cyclic queuing and traffic-generation/telemetry blocks.”
- “We inspected 74 loose Verilog files and 15 additional archived Verilog files, with separate accounting for platform stubs and opaque binaries.”
- “Several architectural ideas may help a new modular IP, but reuse rights, builds, interfaces and conformance need further work.”

### Not supported by this audit

- “Drop-in vendor-independent TSN IP,” “compatible with any Ethernet MAC,” or “complete IEEE 802.1AS/Qbv/Qci implementation.”
- “Guaranteed bandwidth/latency for arbitrary traffic” or a specific synchronization-accuracy number derived only from a README, plot or source comment.
- “All files simulate/synthesize successfully,” “timing is closed at 125 MHz,” or “formal verification passed” for the system.
- “Open-source license permits product reuse” solely because the files are on a public repository.

### Recommended project conclusion

Proceed with a **cleanly specified, selectively adapted modular architecture**, keeping this repository as an annotated reference and, where authorized and repaired, a test-instrument/source mechanism library. Make synchronization, MAC timing, admission and verification first-class work items. That path can serve your objective; treating the present bundle as an already compliant TSN core cannot.

## 11. Evidence and reference guide

### Repository evidence to retain with the project

- Report 1: every-file/module explanation, all tracked/archive ledgers, missing dependencies, provenance/rights and limits of inspection.
- Report 2: separate ring, star, NIC, PTP, EOS, generic FAST and control-plane diagrams, with direct source references.
- Original manuals: `doc/设计文档/TSNSwitch硬件设计文档.pdf`, `TSNNic硬件设计文档.pdf`; both operation manuals; six platform/development PDFs under `sys/fast/fast_os/`; archived MAC upgrade notes.
- This report §4: tool versions, commands and observed diagnostics/trace/hash evidence. These are intentionally limited source/leaf checks, not vendor implementation reports.

### Official IEEE background consulted

Accessed 16 December 2026. These sources establish feature scope and terminology; they do not certify OpenTSN or replace full normative/profile requirements.

- IEEE TSN Task Group overview and current standard/edition list: [1](https://1.ieee802.org/tsn/).
- IEEE 802.1Qbv project description, time-aware queue draining and engineered-LAN scope: [1](https://www.ieee802.org/1/pages/802.1bv.html).
- IEEE 802.1 TSN introduction/tutorial, 2017: synchronization, scheduled traffic, CQF, PSFP and preemption distinction: [3](https://www.ieee802.org/1/files/public/docs2017/tsn-farkas-intro-0517-v01.pdf).
- IEEE Qci project description, per-stream filtering/policing scope: [4](https://1.ieee802.org/tsn/802-1qci/).
- IEEE 802.1 TSN overview webinar, 2021: ATS/PSFP and configuration models: [5](https://ieee802.org/1/files/public/docs2021/webinar-farkas-TSN-overview-1221.pdf).

---

**Change scope of this audit:** only the three Markdown reports were added. All reported fixes/additions are a plan, not silently applied RTL/software changes. No branch switch, firmware deployment, vendor-license bypass or live-hardware command was used.
