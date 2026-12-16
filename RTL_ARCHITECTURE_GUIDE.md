# OpenTSN RTL Architecture Guide
### Complete functionality, interconnection & reuse map for the openTSN Verilog sources

> Generated from a full read-through of every `.v` file in this repository.
> Covers: `src/硬件代码/tsn_switch/um_code/` (star 星形 & ring 环形) and `src/硬件代码/tsn_nic/um_code/`.
> Companion to `Readme.md` (project overview) and `doc/设计文档/*.pdf` (detailed Chinese design docs).

---

## 0. Contents

1. [RTL Inventory](#1-rtl-inventory)
2. [Common Conventions (the "FAST" packet interface)](#2-common-conventions)
3. [Missing Dependencies (Xilinx IP — required for simulation)](#3-missing-dependencies)
4. [TSN Switch — Top Level & Data Flow](#4-tsn-switch--top-level)
5. [TSN Switch — Subsystem Diagrams & Module Reference](#5-tsn-switch--subsystems)
6. [TSN NIC — Top Level & Module Reference](#6-tsn-nic)
7. [IEEE 802.1 Standards → Module Mapping](#7-standards-mapping)
8. [How To Use This Code In Your Project (Work 1 & Work 2)](#8-how-to-use)
9. [Simulation / Verification Notes & Gotchas](#9-simulation-notes)

---

## 1. RTL Inventory

### 1.1 TSN Switch — `src/硬件代码/tsn_switch/um_code/环形/` (ring, primary; 31 files, ~6,812 lines)

| File | Lines | Role |
|---|---:|---|
| `um.v` | 368 | **Top level** — instantiates & wires the whole pipeline |
| `PTP.v` | 173 | 802.1AS subsystem wrapper (DMUX + PTP_1588 + MUX) |
| `DMUX.v` | 273 | Ingress demux/classifier: PTP-vs-normal, MAC match, route to RX or forward path |
| `MUX.v` | 253 | Egress mux: PTP TX frames + forwarded frames → switch core |
| `PTP_1588.v` | 204 | PTP subsystem wrapper (Manage_CTRL + PTP_CTRL + CYC_SYNC + RX_PROC + TX_PROC) |
| `Manage_CTRL.v` | 133 | **cfg register bus slave** — device MAC/role, sync control, offset/time readback |
| `PTP_CTRL.v` | 204 | PTP protocol FSM (master/slave two-step delay request-response) |
| `CYC_SYNC.v` | 301 | **Local time base + clock offset calculator** (802.1AS servo) |
| `RX_PROC.v` | 312 | PTP frame parser → extracts t1..t4 timestamps, keys, msg types |
| `TX_PROC.v` | 425 | PTP frame builder (Sync / Delay_Req / Delay_Resp / test), RTT calc |
| `lcm.v` | 323 | Local control & telemetry hub: CQF slot generator + lreport + lupdate |
| `lreport.v` | 407 | Generates periodic **beacon report** frames carrying all counters |
| `lupdate.v` | 234 | Parses **beacon update** frames → runtime registers (rate, depth, direction, slot period) |
| `ping_cnt.v` | 149 | ICMP ping detector & PST marker (ring only) |
| `esw.v` | 163 | Switch fabric wrapper = `pke` + `pfw` + `pac` |
| `pke.v` | 236 | **Packet parse/classify** (PTP / VLAN-PCP → TSN / reserved-BE / BE) |
| `pfw.v` | 277 | **Forwarding decision** (MAC match, direction, local-direct, drop) |
| `pac.v` | 372 | **Action exec**: rewrites outport, builds TSN metadata, congestion drop, port2/3 local egress |
| `ibm.v` | 204 | Ingress buffer manager: filters by DstModuleID, tags metadata with buffer ID |
| `data_cache.v` | 109 | Packet store wrapper = `addr_mgmt` + `data_ctrl` |
| `addr_mgmt.v` | 246 | Buffer **ID allocator** (16 IDs from FIFO) + RAM address generation |
| `data_ctrl.v` | 264 | Packet **RAM write/read engine** (2048 × 134-bit dual-port BRAM) |
| `eos.v` | 220 | **Scheduler wrapper** (802.1Qch CQF + shaping): = `qs` + `mb` + `gc` + `ts` |
| `qs.v` | 125 | Queue select: classify metadata → Q0/Q1/Q2/Q3 |
| `mb.v` | 161 | Metadata buffers: 4 FIFOs (queue occupancy counters) |
| `gc.v` | 178 | **Gate/schedule judge + token-bucket bandwidth policing** |
| `ts.v` | 98 | **Priority arbiter** Q0>Q1>Q2>Q3, pops metadata |
| `ebm.v` | 169 | Egress buffer manager: pops packet by scheduled ID, applies bandwidth discard |
| `goe.v` | 168 | Egress output: routes stream → port0 / port1 by outport field |
| `sync_sig.v` | 63 | 2-FF synchronizer (CDC helper) |
| `MUX/DMUX` | — | (listed above) |
| `星形/` variant | ~6,800 | 4-port star topology — same modules, per-port replicated pipelines (see §5.9) |

### 1.2 TSN NIC — `src/硬件代码/tsn_nic/um_code/` (16 files, ~3,780 lines)

| File | Lines | Role |
|---|---:|---|
| `UM.v` | 543 | **Top level** — CPU port + 4 ports, instantiates LCM/PGM/fsm×8/ssm + 2 RAMs |
| `LCM.v` | 408 | Local control: config parser, slot timing, test start/stop (contains PHU, LAU, ARM) |
| `PHU.v` | 323 | Packet-Header Update: writes 8 packet headers into `PKT_HDR_RAM` from config frames |
| `LAU.v` | 442 | **List & Array Update: writes the Gate Control List (GCL)** + stream lengths + token-bucket params into `GCL_RAM` |
| `ARM.v` | 415 | Array Report Module: builds status report frames (counters/state) for the host |
| `PGM.v` | 305 | Packet Generation scheduler (contains TGR×8, GCM, TSM, DRM, PHE) |
| `TGR.v` | 142 | **Traffic Generation Request — per-stream token-bucket rate limiter** (×8) |
| `GCM.v` | 161 | **Gate Control Module — reads GCL_RAM, opens/closes the 8 traffic gates** (802.1Qbv) |
| `TSM.v` | 105 | Transmit Scheduling — fixed-priority selection among gate-open streams |
| `DRM.v` | 133 | Data Reading Module — fetches selected header from `PKT_HDR_RAM` |
| `PHE.v` | 305 | Packet Header Extension — adds timestamp/slot-ID to generated frames, counts TX |
| `fsm.v` | 157 | Flow Statistics Module ×8 — 5-tuple match, byte/packet counters (RX stats) |
| `ssm.v` | 71 | Sampling wrapper = `ssm_encap` + `ssm_sample` |
| `ssm_encap.v` | 302 | Parses/encapsulates sampled packets (5-tuple extraction) |
| `ssm_sample.v` | 140 | Takes 1-in-N sample, stamps capture time, counts samples |

---

## 2. Common Conventions

### 2.1 The FAST 134-bit packet stream (used by EVERY module)

All packet movement uses a 134-bit word stream with sideband `*_wr` (write/valid) and
`*_valid` / `*_valid_wr` (packet-boundary) signals, plus `ready`/`alf` (almost-full) backpressure.

```
 word[133:132]  frame type : 2'b01 = FIRST word (metadata)
                             2'b11 = MIDDLE word (payload)
                             2'b10 = LAST  word (payload, end-of-packet)
 word[131:128]  vbyte      : valid bytes in this 128-bit payload word
 word[127:0]    payload / metadata content
```

**First word = FAST metadata header** (from `TX_PROC.v` field comments):

```
133:132  01        first-word marker          111:109  priority (PCP)
131:128  vbyte     valid bytes                108      discard
127      pktsrc    packet source flag         107:96   pkt_length (bytes)
126      pktdst    packet dest flag            95:88    SrcModuleID
125:120  IngressPort (also used as "in_port"  87:80    DstModuleID  (routing filter!)
         key[5:0] by pke/pfw)                  79:72    pst (priority/seg type)
119:118  outtype   output type                 71:64    pkt id / seq
117:112  outport   output port (goe uses bit0) 63:50    flowid
                                          49:48  reserved
                                          47:0   timestamp (8ns ticks, {ms[30:0],cyc[16:0]})
```

**Payload words** carry the raw Ethernet frame:
`{2-bit marker, 4-bit vbyte, DMAC[47:0], SMAC[47:0], EtherType[15:0], ...}`
→ inside a payload word: `DMAC = [127:80]`, `SMAC = [79:32]`, `EtherType = [31:16]`,
VLAN PCP (if `0x8100`) = `[15:13]`, PTP msgType (if `0x88F7`) = `[11:8]`.

**Handshake rules observed in the code:**
- `*_wr=1` marks a carried word; stream runs until a word with `[133:132]==2'b10`.
- `*_valid` + `*_valid_wr` pulse with the LAST word = "packet complete".
- `ready` / `alf` (almost-full, active-high here) = backpressure; sender checks before starting.

### 2.2 The `cfg_*` register bus (CPU access)

Used by the switch's `Manage_CTRL` (inside PTP):

```
cfg_cs_n   (active-low chip select, synchronized by sync_sig)
cfg_rw     0 = write, 1 = read
cfg_addr   32-bit (register index = addr[9:2])
cfg_wdata  32-bit write data        cfg_rdata 32-bit read data
cfg_ack_n  (active-low acknowledge)
```

Register map of `Manage_CTRL` (switch):

| addr[9:2] | R/W | Meaning |
|---:|---|---|
| 0 | W | write device MAC[7:0]; `wdata[7:0]==0` → role=master(2'b11), else slave(2'b10); sets `sync_start` |
| 0 | R | `sync_start` |
| 1 | R | `device_role[1:0]` |
| 2/3 | R | `device_mac[47:16]` / `[15:0]` |
| 4 | R | `error` (PTP protocol error) |
| 5 | R | `error1` (offset magnitude error) |
| 6/7 | R | clock `offset[47:17]` / `[16:0]` |
| 8/9 | R | current `precision_time` (temp_cnt) hi/lo |
| 10/11 | R | `rtt_time` hi/lo |
| 12 | R | `sync_cnt` (sync period, default 12500) |

### 2.3 Runtime registers set over the network (not cfg bus)

`lupdate` (inside `lcm`) decodes **beacon update** frames (msgType `4'hf`) from the CNC and updates:

| Register | Default | Used by | Meaning |
|---|---|---|---|
| `direction` | 0 | pfw | forwarding direction bit |
| `token_bucket_para` | 10 | gc | tokens added per 1000 cycles (8 µs) |
| `token_bucket_depth` | 2048 | gc | bucket capacity (bytes) |
| `direct_mac_addr` | 0 | pfw | local-direct destination MAC |
| `time_slot_period` | 7 | lcm | CQF slot = 2^period cycles (7 → 128 cyc = 1.024 µs @125 MHz) |

---

## 3. Missing Dependencies

⚠️ **The repo does NOT contain these instantiated Xilinx IP cores.** You must regenerate them
(Vivado IP Catalog: FIFO Generator / Block Memory Generator) **or write behavioral models** before any simulation:

| IP module | Used by | Width × Depth | Needed behavior |
|---|---|---|---|
| `mux_fifo_w134_d256` | DMUX, MUX, RX_PROC | 134 × 256 | sync, FWFT, `data_count` out |
| `mux_fifo_w1_d64` | DMUX, MUX, TX_PROC | 1 × 64 | sync, FWFT, `empty` out |
| `fifo_w48_d64` | TX_PROC | 48 × 64 | sync, FWFT |
| `fifo_w54_d64` | TX_PROC | 54 × 64 | sync, FWFT |
| `fifo_8_16` | addr_mgmt | 8 × 16 | sync, FWFT, `data_count` |
| `q0fifo_9_16` `q1fifo_9_16` `q3fifo_9_16` | mb | 9 × 16 | sync, FWFT, `empty`, `data_count` |
| `q2fifo_20_16` | mb | 20 × 16 | sync, FWFT, `empty`, `data_count` |
| `ram_134_2048` | data_ctrl | 134 × 2048 | true dual-port, **2-cycle read latency** |
| `ram_128_32` | NIC UM (`cache_gcl`) | 128 × 32 | GCL RAM, 1-cycle read |
| `ram_128_64` | NIC UM (`cache_pkt_hdr`) | 128 × 64 | packet-header RAM, 1-cycle read |

`sync_sig`, `sync_sig`-style CDC, and all FSMs are plain RTL — no dependency.

---

## 4. TSN Switch — Top Level

### 4.1 Block diagram — ring variant (`环形/um.v`)

```
                         ┌──────────────────────────────────────────────────────────────┐
   pktin_* ─────────────►│  PTP  (802.1AS subsystem)                                    │
   (from FPGA-OS/MAC)    │  ┌────────┐   ┌─────────┐    ┌──────────────┐   ┌────────┐   │
   cfg_* ───────────────►│  │ DMUX   │──►│ RX_PROC │───►│  CYC_SYNC    │   │ MUX    │   │
   (CPU register bus)    │  │(classify│   │(t1..t4) │    │ timer+offset │   │(TX ∪   │   │
                         │  │ PTP?)  │   └────┬────┘    │  servo calc  │   │ fwd)   │   │
                         │  └───┬────┘        │         └──────┬───────┘   └───┬────┘   │
                         │      │        ┌────▼─────┐   ┌──────▼──────┐        │        │
                         │      │        │PTP_CTRL  │   │Manage_CTRL  │        │        │
                         │      │        │ master/  │   │ cfg regs    │        │        │
                         │      │        │ slave FSM│   └─────────────┘        │        │
                         │      │        └────┬─────┘                          │        │
                         │      │        ┌────▼─────┐                          │        │
                         │      └───────►│ TX_PROC  │ (Sync/Delay_Req/Resp)    │        │
                         │               └──────────┘                          │        │
                         └───────┬─────────────────────────────────────────────┘        │
                                 │ ptp2lcm_*  (ALL frames leave PTP block here)          │
                                 ▼                                                       │
                         ┌───────────────┐    counters (pktin/out, q0-q3, goe)           │
                         │  LCM          │◄───────────────────────────────────────────────┤
                         │ ├ lreport ────┼──► periodic beacon report frames              │
                         │ ├ lupdate ◄───┼─── beacon update frames → runtime regs        │
                         │ └ time_slot   │──► time_slot_flag (CQF even/odd)              │
                         └──────┬────────┘                                               │
                                ▼                                                        │
                         ┌──────────────┐                                                │
                         │  ping_cnt    │  ICMP detect + PST mark (ring only)            │
                         └──────┬───────┘                                                │
                                ▼                                                        │
   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
   │  ESW  (switch fabric)      tsn_md[23:0] ─────────────┐                         │   │
   │  ┌─────┐  ┌─────┐  ┌─────┐                           ▼                         │   │
   │  │ pke │─►│ pfw │─►│ pac │── data stream ──► IBM ──► data_cache ──► EBM ──┐   │   │
   │  │parse│  │fwd  │  │exec │        │           (ID alloc + 2048×134 RAM)   │   │   │
   │  └─────┘  └─────┘  └──┬──┘        │ tsn_md                              │   │   │
   │                        │          ▼                                     ▼   │   │   │
   │                        │     ┌──────────────────────────────────────────┐   │   │   │
   │                        │     │  EOS  (scheduler: 802.1Qch CQF+shaping) │   │   │   │
   │                        │     │  qs ─► mb(4 meta-FIFOs) ─► ts ◄── gc    │   │   │   │
   │                        │     │        (Q0/Q1 even/odd TSN, Q2 reserved,│   │   │   │
   │                        │     │         Q3 BE; gc = token bucket)       │   │   │   │
   │                        │     └───────────────┬──────────────────────────┘   │   │   │
   │                        │                     │ scheduled ID + discard flag  │   │   │
   │                        │                     ▼                             ▼   │   │   │
   │                        │               ┌────────────────────────────────────┐  │   │   │
   │                        └──► port2 ◄────│  EBM pops packet, applies discard  │  │   │   │
   │                            port3 ◄─────└──────────────┬─────────────────────┘  │   │   │
   │               (local-direct / CPU egress)             ▼                        │   │   │
   │                                                  ┌─────────┐                  │   │   │
   └──────────────────────────────────────────────────│  GOE    │──────────────────┘   │
                                                      │ outport │                      │
                                                      └────┬────┘                      │
                                       pktout_data_0/1 ◄───┘   pktout_usedw_0/1 ──────►│ (backpressure)
                                       (to FPGA-OS → MAC)
```

### 4.2 End-to-end packet walkthrough (ring)

```
RX frame ─► PTP/DMUX ─ non-PTP ─► MUX ─► LCM(lreport passthru) ─► ping_cnt ─► ESW
                                                                                 │
   pke: read in_port, DMAC/SMAC, ethertype/VLAN-PCP ──► pkttype {2=PTP,1=resv,3=TSN,0=BE}
   pfw: match direct_mac / broadcast / direction ──────► action {outtype, pkttype, outport}
   pac: rewrite FAST_MD outport, build tsn_md, apply congestion-drop, fan-out local ports
                                                                                 │
                                                                                 ▼
   ibm: drop if DstModuleID∉{1,>4}, attach buffer ID to metadata ──┬── data stream ──► data_cache (store in RAM, get 8-bit ID)
                                                                   └── tsn_md (type,len,ID) ──► EOS:
                                                                         qs → Q0/Q1 (TSN, split by CQF slot)
                                                                                 Q2 (reserved+PTP, token bucket)
                                                                                 Q3 (best effort)
                                                                         gc → schedule windows + policing
                                                                         ts → priority: Q0>Q1>Q2>Q3
                                                                   ┌───────────────────────────────┘
   EBM ◄── scheduled ID ── read packet out of data_cache ── apply bandwidth_discard?
   GOE ◄── outport bit0 ──► pktout_0 / pktout_1 ──► MAC TX
```

---

## 5. TSN Switch — Subsystems

### 5.1 PTP / 802.1AS subsystem (`PTP.v`)

```
                       pktin_*                                   ptp2lcm_*
                          │                                          ▲
                          ▼                                          │
   ┌──────────────────────────────────────────────────────────────────────────┐
   │ DMUX:  word1=meta, word2=ethertype test                                 │
   │   ethertype==0x88F7 (PTP)?                                              │
   │     role[1]=1 (switch): DMAC==me&msg∈{3,4} ──► RX_PROC                  │
   │                           DMAC=bcast & I'm slave ──► RX_PROC + MUX(fwd) │
   │                           else ────────────────────► MUX (forward)      │
   │     role master/slave:  DMAC==me|bcast ──► RX_PROC ; else discard       │
   │   not PTP ──────────────────────────────────────────► MUX (forward)     │
   └──────────────┬───────────────────────────────────────┬──────────────────┘
                  ▼                                       ▲
   ┌──────────────────────────┐                 ┌──────────┴─────────┐
   │ RX_PROC (parse)          │                 │ MUX (priority:     │
   │  FIFO-buffer frame       │   TX frames     │  TX_PROC first,    │
   │  meta[47:0]=ingress ts   │                 │  then forwarded)   │
   │  SMAC → key[53:6]        │                 └──────────▲─────────┘
   │  msgType[11:8]:          │                            │
   │   1 Sync → ts_1 latched  │      ┌─────────────────────┴──────────┐
   │   3 DlyReq→ rx time ts_4 │      │ TX_PROC: builds 0x88F7 frames  │
   │   4 DlyResp→ ts_4 latched│      │  Sync(t1), Delay_Req(t3),      │
   └──────────┬───────────────┘      │  Delay_Resp(t4), test; RTT calc│
              │ ts_1/ts_2/ts_4       └───────────▲────────────────────┘
              ▼                                  │ send_* requests
   ┌──────────────────────────┐        ┌────────┴────────┐
   │ CYC_SYNC (time servo)    │        │ PTP_CTRL (FSM)  │
   │ timer={ms_cnt,cyc_cnt}   │◄───────│ CLOSED→master/  │
   │  125000×8ns = 1 ms tick  │ status │ slave; Sync→    │
   │ offset=((t2+t3)-(t1+t4))/2        │ DlyReq→DlyResp │
   │ apply offset → temp_cnt  │  ok    │ error on wrong  │
   │ cyc_init pulse @125000   │        │ msg type        │
   │ send_sync every 1 ms     │        └─────────────────┘
   └──────────┬───────────────┘
              ▼
   precision_time[47:0] ──► LCM (CQF slot gen) & everyone
   device_id / device_mac / offset / rtt ──► Manage_CTRL (cfg_* read/write)
```

**Key facts**
- Two-step PTP (Sync + Followup style via `t1/t2/t3/t4` timestamps), `0x88F7` EtherType.
- Timer units: `timer = {ms_cnt[30:0], cyc_cnt[16:0]}`, `cyc_cnt` counts 0..124999 (8 ns ticks → 1 ms), so **1 tick = 8 ns @125 MHz**.
- `offset` is computed as half the sum-difference (classic two-way servo), then applied as a `temp_cnt` correction load.
- Role is chosen by writing MAC LSB to cfg reg0: `0 → master`, else `slave`.

### 5.2 LCM — telemetry & runtime config (`lcm.v`)

```
                 ┌────────────────────────────────────────────────┐
   in_lcm_data ─►│ lreport                              counters ◄┼── esw/eos/goe
                 │  • transparently forwards normal traffic       │   (pktin/out, q0-q3
                 │  • every N cycles emits BEACON REPORT frames   │    occupancy, goe out)
                 │    carrying {direction, tb_depth, tb_para,     │
                 │              time_slot_period, all counters}   │
                 └───────────────┬────────────────────────────────┘
                                 ▼
                 ┌────────────────────────────────────────────────┐
   out_lcm_data◄─│ lupdate                                          │
                 │  • detects msgType=0xF frames addressed to me   │
                 │  • cycle 5: latch {direction, tb_para, tb_depth, │
                 │                   direct_mac, time_slot_period}  │
                 │  • cycle 11: toggle beacon_update (commit)       │
                 └────────────────────────────────────────────────┘

   time_slot generator (in lcm.v):
   slot_time = ms*125000 + cyc ;  toggle time_slot_flag when
   slot_time[period-1:0]==0   (period=7 → every 128 cycles = 1.024 µs)
   → drives CQF even/odd alternation for qs/gc
```

### 5.3 ESW — classify → forward → actuate (`esw.v` = pke+pfw+pac)

```
   pke (parse)                       pfw (decide)                       pac (execute)
   ────────────                      ────────────                       ─────────────
   key[5:0]   ← in_port              compare SMAC vs direct_mac_addr    rewrite FAST_MD outport
   key[101:6] ← DMAC+SMAC            flags: from LCM(128)/PTP(4)/port   build tsn_md {type,len,ID}
   pkttype:                          decide outport & drop:              congestion gate:
    0x88F7 → 2 (PTP)                 • to direct_mac & in_port==2 → fwd  bufm_ID_count==0 → drop all
    0x8100 PCP 3-5 → 1 (reserved)      to port2                         ==1-2 → drop BE+reserved
             6-7 → 3 (TSN)           • from port2/3 & not mine → drop   ==3 → drop BE only
    else → 0 (BE)                    • bcast → direction/~direction     counts pkt out, ping mark
   counts esw_pktin_cnt               • unicast → port2 / direction      port2 = local-direct out
                                      action = {outtype[1:0],           port3 = mirror of stream
                                                pkttype[2:0],
                                                outport[5:0]}
```

**tsn_md[23:0]** produced by `pac` and consumed by `eos`:
`{pkttype[2:0], pkt_length[11:0], outport_lsb, 8'h0}` → later the buffer-ID occupies `[7:0]`.

### 5.4 IBM → data_cache → EBM (the store-and-forward core)

```
   ibm                       addr_mgmt + data_ctrl               ebm
   ────                      ─────────────────────               ────
   accept only               ID FIFO = {0..15} (16 buffers)      on scheduled ID:
   DstModuleID==1 or >4      write: base_addr = {ID[3:0],7'h0}   1. assert out_ID → data_cache read
   attach ID to meta          read : pop ID, stream words until   2. forward words to GOE
   → data_cache (store)       LAST marker                          3. if bandwidth_discard_flag:
   → tsn_md → eos               RAM: 134b × 2048 (128 pkt slots)     swallow the frame instead
                                                             4. return ID to allocator
   backpressure: out_ID_count (free IDs) → ibm → esw (congestion)
```

### 5.5 EOS — CQF + shaping + arbitration (`eos.v` = qs+mb+gc+ts)  ★ core of Qch/Qbv

```
   tsn_md[23:0] (type=len=ID)
          │
          ▼
   ┌──────────── qs: route by type ────────────┐
   │ type 3 (TSN)  + slot_flag=0 → Q0 (even)   │   Q0/Q1 = double-buffered CQF
   │ type 3 (TSN)  + slot_flag=1 → Q1 (odd)    │   (802.1Qch store&forward one slot)
   │ type 2 (PTP)               → Q2 (len=0)   │
   │ type 1 (reserved)          → Q2 (len-32)  │   Q2 = bandwidth-guaranteed
   │ type 0 (BE)                → Q3           │   Q3 = best effort
   └──────────────────┬────────────────────────┘
                      ▼
   ┌──────────── mb: 4 metadata FIFOs ─────────┐  occupancy → lcm (beacon reports)
   │ head: outport[3:0], empty[3:0], pkt_len   │
   └───────┬───────────────────────┬───────────┘
           │                       │ rden (pop)
           ▼                       │
   ┌──────────── gc ───────────────┴───────────────────────────────┐
   │ schedule_valid[0] = !empty(Q0) && slot_flag==1 && outFIFO ok  │
   │ schedule_valid[1] = !empty(Q1) && slot_flag==0 && outFIFO ok  │
   │ schedule_valid[2] = !empty(Q2) && outFIFO ok  (token check)   │
   │ schedule_valid[3] = !empty(Q3) && outFIFO ok                  │
   │ "outFIFO ok" = target port pktout_usedw ≤ 20                  │
   │                                                              │
   │ TOKEN BUCKET (Q2 policing, 1 token = 1 byte):                │
   │   every 1000 clk (8 µs): RT ← min(RT + rate_limit, TB_size)  │
   │   on Q2 pop: RT ≥ pkt_len ? consume : bandwidth_discard=1     │
   └───────────────────────────┬───────────────────────────────────┘
                               ▼
   ┌──────────── ts: fixed priority ────────────┐
   │ sv=10xx→Q0  01xx→Q1  001x→Q2  0001→Q3     │   emits out_ts_md (8-bit ID) → EBM
   └────────────────────────────────────────────┘
```

**Why this gives you the Work-1 features:**
- *Guaranteed bandwidth* → `gc` token bucket (`token_bucket_para/depth`, min CIR comment says 1 Mbps units).
- *Bounded latency* → CQF even/odd slots: a TSN frame waits ≤ 2 slots (2 × `time_slot_period`).
- *Traffic shaping* → same token bucket + CQF slot pacing.
- *Priority isolation* → strict priority Q0/Q1 > Q2 > Q3 with per-queue occupancy telemetry.

### 5.6 GOE (`goe.v`)

```
   in_goe_data[117:112]==0 ─► pktout_data_0*   (stream until LAST word)
   in_goe_data[117:112]==1 ─► pktout_data_1*
   counts port_ping_cnt (metadata pst==0xff marker)
```

### 5.7 ping_cnt (`ping_cnt.v`, ring only)

3-cycle delay pipeline; if ethertype `0x0800` & protocol `0x01` (ICMP) → increments counter and rewrites metadata `pst` to `8'hff` (mark so pac/goe can count it).

### 5.8 sync_sig (`sync_sig.v`)

2-stage shift + majority-hold synchronizer for the async `cfg_cs_n` (a tiny CDC block you can reuse).

### 5.9 Star (星形) vs Ring (环形) differences

| | Ring 环形 | Star 星形 |
|---|---|---|
| Top `um.v` | 368 lines, **1 shared pipeline** | 894 lines, **4 replicated pipelines** |
| Ports | 2 network (pktout_0/1) + port2/port3 local-direct | 4 network ports (`pktout_usedw_0..3`) |
| `esw` | 1 output stream + port2/3 side outputs | fans out to 4 streams (`out_esw_data_0..3`) |
| `ibm/data_cache/eos/ebm` | single instance | **×4 instances** (per-port) |
| `goe` | steers by outport bit | merges 4 inputs to 4 outputs |
| extras | `ping_cnt.v` | — |
| token bucket rate | 1 token/8 µs (`rate/(1 Mbps)` units) | 1 token/800 ns (`rate/(10 Mbps)` units) |

→ For a *single IP core* project, **use the ring variant**: it is the smaller, self-contained, shared-pipeline design.

---

## 6. TSN NIC

### 6.1 Top level (`UM.v`)

```
 cpu2um_* ◄──────────────────────► (hardwired pass-through to CPU port)
 port0..3 ◄──────────────────────► (port2 TX is tied off to 0)
        │
        ▼
 ┌──────────────────────────────────────────────────────────────────────────────┐
 │  LCM (local control)                                                         │
 │   ├ PHU: config frames → write 8 packet headers into PKT_HDR_RAM (128×64)   │
 │   ├ LAU: config frames → write GCL into GCL_RAM (128×32), stream lengths,   │
 │   │       token-bucket size/rate ×8, gcl_time_slot_cycle, test start/stop    │
 │   └ ARM: builds report frames from all counters (PHU seq, GCL seq, lengths) │
 └──────────────┬───────────────────────────────────────────────────────────────┘
                │ lengths, tb params, rules, sample_freq, test_start, slot counters
                ▼
 ┌──────────────────────────────────────────────────────────────────────────────┐
 │  PGM (traffic generator)                                                    │
 │   TGR×8  token bucket per stream ── req[8] ──►                               │
 │   GCM    reads GCL_RAM @ slot_ID, gate-open ∧ req ──► valid[8]              │
 │   TSM    priority pick among valid ──► selected[8] (to DRM/TGR/PHE)         │
 │   DRM    read selected header from PKT_HDR_RAM                              │
 │   PHE    extend header (+timestamp, slot_ID), TX counters per stream        │
 │   ──► out_pgm_data_* (134-bit stream) ──► FPGA-OS / MAC TX                  │
 └──────────────────────────────────────────────────────────────────────────────┘

 pktin_* ──┬──► fsm_1..fsm_8 : 5-tuple rule/mask match → pkt/byte counters (per stream)
           └──► ssm : ssm_encap (5-tuple extract) → ssm_sample (1-in-N with timestamp)
                        └──► sampled frames out + pkt_num

 RAMs: cache_gcl = ram_128_32 (GCL)      cache_pkt_hdr = ram_128_64 (headers)
```

### 6.2 NIC module notes

- **GCL entry** = 128 bits read per `slot_ID[8:0]` (up to 32 entries), gate bits select which of the 8 streams may transmit in that slot → this is the **true 802.1Qbv gate control list** in this repo.
- **TGR** = per-stream token bucket: `tb_rate` tokens/slot added, `pkt_len+4` consumed, `req` only when RT ≥ len.
- **TSM** = strict priority selection, gated by output FIFO free (`fifo_usedw`) and `outport_free`.
- **fsm×8** = Qci-style per-stream measurement (104-bit 5-tuple + 104-bit mask from LCM).
- **ssm** = remote telemetry sampling path.

---

## 7. Standards → Module Mapping

| Standard | Feature | Where implemented |
|---|---|---|
| **802.1AS** (gPTP) | time sync, two-step delay | Switch: `PTP/DMUX/MUX/RX_PROC/TX_PROC/PTP_CTRL/CYC_SYNC/Manage_CTRL` |
| **802.1Qbv** (TAS) | time-aware gate control | NIC: `LAU`+`GCL_RAM`+`GCM`+`TSM` (true GCL). Switch: time-slot scheduling in `lcm(time_slot_flag)`+`gc` (CQF-style approximation) |
| **802.1Qch** (CQF) | cyclic queuing & forwarding | Switch: `eos`→`qs`(Q0/Q1 even/odd) + `lcm` slot toggle + `mb` double buffers |
| **802.1Qci** (PSFP) | per-stream filter/policer | Switch: `pke`(classify)+`pfw`(filter)+`gc`(token-bucket policer, `bandwidth_discard`). NIC: `fsm×8` stream counters. *(Full stream-handle/gate tables NOT present)* |
| **802.1Qav** (CBS) | credit-based shaper | ❌ not present (token bucket used instead) |
| **802.1CB** (FRER) | redundancy / replication | ❌ **not present — this is your Work 2** |
| **802.1Qci/CRC FEC** | error detection | ❌ no CRC/FEC anywhere in RTL (FCS is in external MAC) |

---

## 8. How To Use This Code In Your Project

### 8.1 Work 1 — TSN IP core (bandwidth / latency / sync / shaping)

**Recommended base: `tsn_switch/um_code/环形/`** — one self-contained pipeline with a clean
top-level boundary (`um.v`: packet streams in/out + `cfg_*` + `pktout_usedw` backpressure).

**Reuse map:**

| Your feature | Copy / adapt from | Keep or change |
|---|---|---|
| Synchronization (802.1AS) | `PTP*.v`, `CYC_SYNC.v`, `RX/TX_PROC.v`, `Manage_CTRL.v` | **Keep as-is** — it's complete & self-testable |
| Guaranteed bandwidth | `gc.v` token bucket + `lupdate` `token_bucket_*` regs | Keep; expose rate/depth as your IP's registers |
| Bounded latency (CQF) | `eos.v` (`qs`,`mb`,`gc`,`ts`) + `lcm` slot generator | Keep; parameterize slot period |
| Traffic shaping | `gc` + `eos` Q2 path (+ `TGR.v` from NIC if you need per-stream shaping) | Keep |
| Qbv gate lists | NIC `LAU.v`+`GCM.v`+`GCL_RAM` | Adopt for a *true* GCL if required; else note switch uses time-slots |
| Classification/filtering (Qci) | `pke.v`+`pfw.v` | Keep, extend table depth if needed |
| MAC compatibility | keep the **134-bit FAST stream + `pktout_usedw`** contract | Or write a thin AXI-Stream adapter around `um` for standard MACs |
| CPU control | `Manage_CTRL` cfg-bus pattern + `lreport/lupdate` beacon pattern | Extend register map for your control/status |

**Suggested deliverable structure:**

```
my_tsn_core/
├── rtl/
│   ├── tsn_core_top.v        ← adapted from um.v (renamed ports, AXIS option)
│   ├── sync/  (PTP files)    ← verbatim
│   ├── sched/ (eos, qs, mb, gc, ts) ← verbatim
│   ├── switch/(pke, pfw, pac, ibm, ebm, goe, data_cache…) ← verbatim
│   ├── ctrl/  (lcm, lreport, lupdate, Manage_CTRL, sync_sig)
│   └── ip_models/            ← behavioral replacements for the 12 Xilinx FIFOs/RAMs
├── sim/                     ← testbenches (nothing exists in repo — you write these)
├── sw/                      ← small cfg-bus driver (pattern from TSNLight southio)
└── docs/RTL_ARCHITECTURE_GUIDE.md (this file)
```

### 8.2 Work 2 — Redundancy (DMR/TMR, CRC, FEC, graceful degradation)

Nothing redundant exists in the repo — you build it **around** these modules. Natural insertion points:

```
                    ┌─────────────── DMR / TMR wrapper (YOU BUILD) ───────────────┐
   134-bit in ─────►│  replica A  ┐                                                │
   cfg_*    ───────►│  replica B  ├─► per-word comparator / majority voter ──► out │
                    │  replica C  ┘        │                                     │
                    │   (critical module:  ├─► mismatch → err_cnt++, health reg   │
                    │    eos/gc or PTP     │    2 agree 1 differs → isolate C     │
                    │    or whole um)      ▼                                      │
                    │   fault detector: heartbeat, FSM-stuck, counter sanity ──►  │
                    │   graceful-degradation FSM: DEGRADED → SAFE → FAIL          │
                    └─────────────────────────────────────────────────────────────┘
```

**Concrete plan:**

| Redundancy feature | Where to put it | Suggested approach |
|---|---|---|
| **DMR/TMR + voting** | Around `eos` (scheduler) and `PTP/CYC_SYNC` (time) first — these are the determinism-critical blocks; optionally whole-`um` | Instantiate 2–3 copies on the same inputs; compare output *metadata* streams (valid, ID, discard, offset) — packet payload compare via CRC digest (below) |
| **CRC** | (a) new `crc32_gen/check` on `data_ctrl` RAM write/read path; (b) CRC-8 over metadata words in `mb`/`tsn_md` | Ethernet CRC-32 polynomial `0x04C11DB7`; run-time ≈ 1 bit/clk is fine at 134-bit width with byte-serial engines |
| **FEC** | `Manage_CTRL`/`lupdate` registers (SEC-DED Hamming on 32/48-bit regs) and `ram_134_2048` (Hamming per 8–16 bits or RS over payload) | Start with SEC-DED on control regs — cheap, easy to verify |
| **Error detection hooks** | Extend `lreport` beacon frame with `err_cnt`, `vote_fail_cnt`, `health` fields (already a telemetry vehicle!) | Also mirror into `cfg_*` readback regs |
| **Graceful degradation** | New top FSM: if one replica fails → drop to DMR/single with policing tightened (lower `token_bucket_para`); if time-sync fails (`error/error1` already exist!) → hold last offset & flag `SAFE_CLOCK` | The PTP FSM already exposes `error`/`error1` — perfect inputs |
| **Fault injection (for verification)** | Testbench force/block on: replica input, FIFO output, RAM bits, FSM state, `precision_time` freezes | Also inject CRC errors on the wire to prove drop/count behavior |

**Where the existing signals help you:** `esw_pktin/out_cnt`, `eos_q*_used_cnt`, `eos_mdin/out_cnt`, `goe_*_cnt`, `error`, `error1`, `rtt_time`, `offset`, `bandwidth_discard`, `bufm_ID_count` — all observable via beacon frames or cfg reads → they become your **health-monitoring API** for free.

### 8.3 What you must write from scratch (both works)

1. **Behavioral models for the 12 Xilinx IP cores** (§3) — ~200 lines total.
2. **Testbenches + packet driver/monitor** (repo has none): a 134-bit stream BFMs (task `send_pkt`, `recv_pkt`, scoreboard).
3. **Simulator flow**: Icarus Verilog (`iverilog -g2012`) or Verilator; Makefile.
4. **Vivado project** if you need synthesis (only finished `.bit` files are provided).
5. **CRC/FEC/voters/comparators** (Work 2).

---

## 9. Simulation Notes & Gotchas

1. **Order of ports/declarations** — `PTP_CTRL.v` and `CYC_SYNC.v` declare `input`/`output` *after* the first `always` block; legal Verilog-2001 but some linters complain. iverilog accepts it.
2. **`gc.v` token refill runs on `negedge clk`** (`always @(negedge clk ...)`) — intentional in the original; keep it (or convert to posedge with a careful rewrite) — do not "fix" silently, it changes bucket timing.
3. **`MARK_DEBUG` / `mark_debug` attributes** — Vivado-only, ignored by simulators (safe).
4. **CRLF line endings** and Chinese comments (some mojibake in `lreport.v`) — harmless.
5. **`um.v` leaves some counter inputs unconnected** (`.goe_pktin_cnt()` etc.) — legal; values are 0/z in sim (tie them off in your wrapper).
6. **`esw` congestion thresholds** are hard-coded (5'h0/1/2/3 free-buffer IDs) — parameterize if you extend buffer count.
7. **Backpressure polarity**: `*_alf` signals are *active-high almost-full*; `ready` is active-high. Watch the inversions (`~outtx_ready`, `~ptp2lcm_ready`) in `PTP.v` — they are pre-negated at instantiation.
8. **No `timescale` in some files** — add `` `timescale 1ns/1ps `` globally in your testbench compile.
9. **Xilinx FIFO read latency**: FWFT behavior assumed (data visible when `empty==0`); `ram_134_2048` read is **2 cycles** (`data_ctrl` WAIT0/WAIT1 states prove it).
10. **License**: no license file — README says learning use only. Cite OpenTSN/FAST and get author permission for anything beyond coursework.

---

## 10. Quick Reference — signal flow cheat-sheet (ring switch)

```
MAC/FPGA-OS ─pktin─► PTP.DMUX ─┬─(PTP frames)─► RX_PROC/CYC_SYNC/PTP_CTRL/TX_PROC ─► MUX ─┐
                                └─(others)────────────────────────────────────────────► MUX ─┤
                                                                                            ▼
                                                            LCM(lreport►lupdate) ◄── ptp2lcm_*
                                                                    │ time_slot_flag, regs
                                                                    ▼
                                                          ping_cnt ─► ESW(pke►pfw►pac)
                                                                    │              │
                                              tsn_md ───────────────┤              ├─► port2/port3 (local)
                                                                    ▼              ▼
                                                              IBM ────────► data_cache(RAM)
                                                                    │              ▲
                                                                    ▼ ID return    │
                                               EOS(qs►mb, gc, ts) ◄─┴── ID+md ─────┤
                                                    │ scheduled ID / discard        │
                                                    ▼                              │
                                                  EBM ── pops packet by ID ────────┘
                                                    │
                                                    ▼
                                                  GOE ─► pktout_0/1 ─► MAC TX
                                                    ▲
                                      pktout_usedw_0/1 (FIFO fill) ── backpressure to gc
```

---

*File generated for the openTSN-based TSN IP core & redundancy project. All module behavior
descriptions above were derived directly from the RTL sources; line counts are from the
ring-variant switch and the NIC.*
