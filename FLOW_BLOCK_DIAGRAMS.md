# OpenTSN RTL — Detailed Flow & Block Diagrams
### Companion to `RTL_ARCHITECTURE_GUIDE.md` (module reference) — this file is **diagram-only**

> New file — no existing sources were modified.
> Diagrams: Mermaid (renders on GitHub/GitLab) + ASCII fallbacks for plain editors.
> Variant shown: **TSN switch — ring (环形)**, the recommended base for the project;
> NIC diagrams in §7.

---

## Contents

1. [System context — where the RTL sits](#1-system-context)
2. [Switch top-level block diagram](#2-switch-top-level)
3. [Packet data flow (RX → TX) — detailed](#3-packet-data-flow)
4. [PTP / 802.1AS flow (message + control)](#4-ptp--8021as-flow)
5. [Scheduler flow — CQF + token bucket (Qch/Qbv)](#5-scheduler-flow)
6. [Buffer store-and-forward flow](#6-buffer-flow)
7. [Control & telemetry flow (cfg bus + beacons)](#7-control--telemetry-flow)
8. [TSN NIC flow](#8-tsn-nic-flow)
9. [State machines (all FSMs)](#9-state-machines)
10. [Timing reference](#10-timing-reference)

---

## 1. System context

```mermaid
flowchart LR
    subgraph Host["Host / CNC (Linux, TSNLight)"]
        CNC[tsn_CNC]
        IN[tsn_insight]
    end

    subgraph FPGA["FPGA (Zynq / OpenBox)"]
        OS["FPGA-OS<br/>(packet RX/TX, DMA, MAC glue)"]
        subgraph UM["User Module — this RTL"]
            SW["TSN Switch<br/>um.v"]
        end
        MAC0["Ethernet MAC port0"]
        MAC1["Ethernet MAC port1"]
    end

    CNC -->|"cfg / beacon frames"| OS
    OS <-->|"134-bit FAST stream"| SW
    SW <--> OS
    OS --> MAC0
    OS --> MAC1
    MAC0 <-->|"wire"| SW2["Network"]
    IN <-->|"telemetry socket"| OS
```

```
  Host (CNC/insight) ──cfg/beacon──► FPGA-OS ◄──134-bit stream──► um.v (THIS RTL)
                                          │
                                     MAC port0/port1 ──► wire
```

---

## 2. Switch top-level

```mermaid
flowchart TB
    IN[pktin stream<br/>from MAC/FPGA-OS] --> PTP
    CFG[cfg_* register bus<br/>CPU] --> PTP

    subgraph PTP["PTP block — 802.1AS"]
        direction LR
        DMUX --> RXP[RX_PROC]
        RXP --> CTRL[PTP_CTRL FSM]
        CTRL --> TXP[TX_PROC]
        CYC[CYC_SYNC<br/>time + offset servo] --- CTRL
        MC[Manage_CTRL<br/>cfg slave] --- CYC
        TXP --> MX[MUX]
        DMUX -->|"non-PTP / fwd"| MX
        MX -->|ptp2lcm| POUT
    end

    POUT --> LCM
    subgraph LCM["LCM — control & telemetry"]
        LRPT[lreport<br/>beacon generator] --> LUPT[lupdate<br/>register writer]
        SLOT["time_slot_flag<br/>CQF slot toggle"]
    end
    LCM -->|frames| PING[ping_cnt]
    LCM -->|slot flag + regs| EOS
    LCM ◄|"counters esw/eos/goe"| STATS

    PING --> ESW
    subgraph ESW["ESW — switch fabric"]
        direction LR
        PKE[pke<br/>parse] --> PFW[pfw<br/>forward] --> PAC[pac<br/>actuate]
    end

    ESW -->|data stream| IBM[ibm<br/>ID filter]
    ESW -->|tsn_md[23:0]| EOS
    ESW -->|local direct| P23[port2 / port3]

    IBM --> DC[data_cache<br/>addr_mgmt + data_ctrl<br/>RAM 134×2048]
    IBM -->|"md + buffer ID"| EOS

    subgraph EOS["EOS — scheduler (Qch + shaping)"]
        direction TB
        QS[qs<br/>queue select] --> MB[mb<br/>4 metadata FIFOs]
        MB --> GC[gc<br/>gate judge + token bucket]
        MB --> TS[ts<br/>priority arbiter]
        GC -->|schedule_valid| TS
    end

    EOS -->|scheduled ID + discard| EBM[ebm]
    DC -->|packet by ID| EBM
    EBM --> GOE[goe<br/>outport steer]
    GOE --> OUT0[pktout_0]
    GOE --> OUT1[pktout_1]
    OUT0 -.->|usedw| GC
    OUT1 -.->|usedw| GC
    EBM -->|ID return| DC
    ESW --> STATS[observability<br/>counters]
```

ASCII fallback:

```
 pktin ─► PTP(DMUX/RX/TX/CYC_SYNC/MUX) ─► LCM(lreport,lupdate,time_slot) ─► ping_cnt
            ▲ cfg_*                         │ regs + slot flag    ▲ counters │
                                            ▼                      │         ▼
                                          ESW  pke─►pfw─►pac ──────┴──┬──► port2/3
                                            │ tsn_md                   │
                                            ▼                          │
                                          IBM ─► data_cache(RAM) ─┐    │
                                            │ md+ID               │    ▼
                                            ▼                     │   EOS qs─►mb─►gc/ts
                                          (both meet) ────────────┴──► EBM ─► GOE ─► pktout_0/1
                                                                        ▲            │
                                                                    ID return   usedw (backpressure)
```

---

## 3. Packet data flow

### 3.1 Word-level stream format (every hop)

```mermaid
flowchart LR
    W1["word0: 133:132=01<br/>FAST metadata<br/>+ timestamp[47:0]"] --> W2["wordN: 133:132=11<br/>payload 128b<br/>DMAC|SMAC|EthType|..."] --> W3["last: 133:132=10<br/>payload<br/>+ valid pulse"]
```

```
 ┌───────┬──────┬──────────────────────── 134-bit word ────────────────────────┐
 │133:132│131:128│                        127:0                               │
 │ type  │vbyte │  FIRST word: FAST metadata (outport, len, IDs, timestamp)   │
 │01/11/10│     │  MIDDLE/LAST: {DMAC[47:0], SMAC[47:0], EtherType, payload}  │
 └───────┴──────┴─────────────────────────────────────────────────────────────┘
  type: 01=first  11=middle  10=last   valid pulse rides with LAST word
```

### 3.2 Ingress decision flow (inside DMUX)

```mermaid
flowchart TB
    A[pktin word] --> B{word0 type=01?}
    B -->|no| A
    B -->|yes| C{word2 EthType==0x88F7?}
    C -->|no| FWD[forward to MUX]
    C -->|yes| D{device_role[1]=1<br/>switch role?}
    D -->|yes| E{DMAC==me and<br/>msgType∈3,4?}
    E -->|unicast match| RX[→ RX_PROC local]
    E -->|DMAC=bcast and<br/>I'm slave| BOTH[→ RX_PROC + MUX fwd]
    E -->|no match| FWD
    D -->|master/slave| G{DMAC==me or bcast?}
    G -->|yes| RX
    G -->|no| DISC[discard frame]
```

### 3.3 Switch fabric flow (ESW) — classify → decide → actuate

```mermaid
flowchart LR
    subgraph PKE["pke — parse"]
        P1[word0: in_port=key[5:0]"] --> P2["word2: DMAC+SMAC=key[101:6]"]
        P2 --> P3{"EthType?"}
        P3 -->|0x88F7| T2["pkttype=2 PTP"]
        P3 -->|0x8100 & PCP| P4{"PCP"}
        P4 -->|3-5| T1["pkttype=1 reserved"]
        P4 -->|6-7| T3["pkttype=3 TSN"]
        P3 -->|else| T0["pkttype=0 BE"]
    end
    subgraph PFW["pfw — decide"]
        Q1{SMAC==direct_mac?} -->|yes & in_port=2| Q2[action: fwd to port2]
        Q1 -->|yes & else| Q3[action: fwd to direction]
        Q1 -->|no, in_port=2/3| Q4[action: DROP]
        Q1 -->|no| Q5{DMAC bcast?}
        Q5 -->|yes| Q6[action: outport=direction or ~LSB]
        Q5 -->|no| Q7[action: outport=direction / ~inport LSB]
    end
    subgraph PAC["pac — actuate"]
        R1["rewrite FAST_MD outport"] --> R2["build tsn_md<br/>{type,len,outport}"]
        R2 --> R3{"free buffer IDs?"}
        R3 -->|=0| R4[drop all]
        R3 -->|1-2| R5[drop BE+reserved]
        R3 -->|3| R6[drop BE only]
        R3 -->|≥4| R7[forward]
        R7 --> R8[port2 local / port3 mirror]
    end
    PKE --> PFW --> PAC
```

### 3.4 Scheduler decision flow (EOS) — one packet's metadata trip

```mermaid
flowchart TB
    MD["tsn_md {type[23:21], len[20:9], id[7:0]}"] --> QS{qs: type}
    QS -->|"3 TSN & slot=0"| Q0[Q0 even-slot FIFO]
    QS -->|"3 TSN & slot=1"| Q1[Q1 odd-slot FIFO]
    QS -->|"2 PTP"| Q2[Q2 resv FIFO len=0]
    QS -->|"1 reserved"| Q2
    QS -->|"0 BE"| Q3[Q3 BE FIFO]

    Q0 --> GC{gc: schedule?}
    Q1 --> GC
    Q2 --> GC
    Q3 --> GC
    GC -->|slot_flag=1 & !empty0 & outOK| SV0[schedule_valid0]
    GC -->|slot_flag=0 & !empty1 & outOK| SV1[schedule_valid1]
    GC -->|!empty2 & outOK & tokens| SV2[schedule_valid2]
    GC -->|!empty3 & outOK| SV3[schedule_valid3]

    TB["token bucket:<br/>RT+=rate/1000clk capped TB_size<br/>Q2 pop needs RT≥len else DISCARD"] --> GC
    OUTW["pktout_usedw ≤ 20"] --> GC

    SV0 & SV1 & SV2 & SV3 --> TS{ts priority<br/>Q0>Q1>Q2>Q3}
    TS -->|rden| POP["pop metadata → out_ts_md (ID)"]
    POP --> EBM[ebm: read RAM by ID<br/>apply bandwidth_discard]
```

### 3.5 Complete ingress→egress timing view (one frame)

```
clk:   1    2    3    4    …   k        k+1      k+2      …   m
       ┌──────────────────────────────────────────────────────────
pktin: │ w0   w1   w2   …   wLAST(valid)
       │      │    │
       │      │    └─ pke classifies (EthType in w2)
       │      └────── pfw decision (needs DMAC+SMAC from w2 → action latched)
       └───────────── word0 buffered (delay0/delay1 pipeline)
       └───────────── pac rewrites outport in real time, emits tsn_md
                             │
ibm:                          filter DstModuleID, attach buffer ID
data_cache:                   write RAM @ {ID,7'h0} … wLAST
eos/qs:                                              tsn_md → correct queue FIFO
gc/ts:                                               schedule in a slot → pop ID
ebm:                                                                     read RAM → stream
goe:                                                                     steer outport → pktout
```

---

## 4. PTP / 802.1AS flow

### 4.1 Two-step delay exchange (protocol sequence)

```mermaid
sequenceDiagram
    participant M as Master (role=1)
    participant S as Slave (role=0)
    M->>S: Sync (broadcast, msgType=1) @t1
    Note over S: t2 = local rx time
    S->>M: Delay_Req (msgType=3) @t3
    Note over M: t4 = local rx time
    M->>S: Delay_Resp (msgType=4) {t4}
    Note over S: offset = ((t2+t3)-(t1+t4))/2
    Note over S: apply offset → temp_cnt (timer load)
```

### 4.2 Slave state machine (PTP_CTRL)

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> RUN_MASTER: sync_start=1 & role[0]=1
    CLOSED --> WAIT_RECV_SYNC: sync_start=1 & role[0]=0
    RUN_MASTER: RUN_MASTER
    RUN_MASTER --> CLOSED: recv Delay_Req → send Delay_Resp
    WAIT_RECV_SYNC --> WAIT_SEND_DREQ: recv Sync → pulse send_dreq
    WAIT_SEND_DREQ --> WAIT_RECV_DRESQ: Delay_Req TX done
    WAIT_RECV_DRESQ --> CLOSED: recv Delay_Resp → status_ok=1
    WAIT_RECV_SYNC --> CLOSED: wrong msg → error=1
    WAIT_SEND_DREQ --> CLOSED: TX mismatch → error=1
    WAIT_RECV_DRESQ --> CLOSED: wrong msg → error=1
```

### 4.3 CYC_SYNC time & offset datapath

```mermaid
flowchart LR
    A["free timer<br/>ms_cnt×125000+cyc_cnt<br/>(8ns ticks)"] --> B[timer]
    B --> C["RX_PROC stamps t1,t2,t3,t4<br/>(with domain corrections)"]
    C --> D["offset = ((t2+t3)-(t1+t4))/2<br/>with 17-bit borrow handling"]
    D --> E["temp_cnt = timer ± offset +3"]
    E --> F["load timer (temp_cnt_valid)"]
    F --> B
    A --> G["send_sync pulse @1ms<br/>cyc_init pulse @125000"]
    G --> TXP[TX_PROC → Sync frame]
    B -->|precision_time| LCM[LCM slot generator]
```

### 4.4 TX_PROC frame build flow

```
 idle ─► (ready?) ─► pick request: sync FIFO > req FIFO > resq FIFO > test FIFO
                         │
                         ▼
        trans_meta1: word0 = FAST metadata {outport=key in_port, len=92, ts=timer}
                         │
                         ▼
        trans_fdata: word1 = {110000, DMAC, SMAC, 0x88F7, 0x0101/0x0301/0x0401}
                         │
        trans_sdata: word2 = PTP header bytes
        trans_tdata: word3 = zeros
                         │
                         ▼
        trans_edata: last word + ptp_send_type pulse + latch t1/t4, RTT calc
                         │
                         ▼ back to idle; MUX gives TX frames priority over forwarding
```

---

## 5. Scheduler flow (CQF + token bucket)

### 5.1 CQF even/odd slot timing (802.1Qch)

```
time_slot_flag ─┐ 0        1        0        1        0       …
                └────────┬────────┬────────┬────────┬────────
slot index:          even(S)   odd(R)   even(S)   odd(R)
Q0 (even TSN):    [store A]  [send A] [store C]  [send C]
Q1 (odd  TSN):       [send B]  [store B]  [send D]  [store D]
                     ▲
        one frame is stored in the inactive slot, forwarded in the active slot
        ⇒ worst-case TSN latency ≈ 2 × slot_period (default 2×1.024µs + service)

gc gating rule:
  schedule Q0 only when slot_flag=1 ;  schedule Q1 only when slot_flag=0
  (each queue's data moves exactly one slot after arrival)
```

### 5.2 Token bucket flow (gc — guaranteed bandwidth)

```mermaid
flowchart LR
    R["rate_limit (tokens/1000clk)"] --> ADD["every 1000 clk (8µs):<br/>RT ← min(RT+rate, TB_size)"]
    L["pkt_len from Q2 head"] --> CMP{RT ≥ len?}
    ADD --> RT[(RT)]
    CMP -->|yes| CON["RT -= len<br/>schedule_valid2=1"]
    CMP -->|no| DISC["bandwidth_discard=1<br/>→ ebm swallows frame"]
    DISC --> EBM
    CON --> TS
```

### 5.3 Priority & backpressure flow

```
 schedule_valid[3:0] from gc          usedw from MAC output FIFOs
        │                                    │
        ▼                                    ▼
 ts casex: 10xx→Q0  01xx→Q1  001x→Q2  0001→Q3     (strict priority)
        │
        ├─ rden → mb pops matching FIFO, out_mb_md = ID[7:0]
        └─ out_ts_md ─► ebm

 backpressure loop:  pktout_usedw>20 → gc blocks that port's queues
                     (prevents output FIFO overflow → bounded latency preserved)
```

---

## 6. Buffer flow (store-and-forward)

```mermaid
flowchart TB
    subgraph ALLOC["addr_mgmt — ID allocator"]
        F[("ID FIFO 0..15<br/>init: push 16 ids")]
        F -->|pop base ID| W["waddr = {ID[3:0],7'h0}"]
        F -->|push on read-done| R[recycle id]
    end
    subgraph RAM["data_ctrl — RAM engine"]
        WR["write FSM: waddr, waddr+1 …<br/>until word type=10"]
        RD["read FSM: raddr+1 each clk<br/>(+2 cycle RAM latency: WAIT0/WAIT1)<br/>until type=10"]
        MEM[("ram_134_2048<br/>true dual port")]
        WR --> MEM --> RD
    end
    IBM["ibm: DstModuleID filter<br/>+ attach ID to tsn_md"] --> W
    W --> WR
    EBM["ebm: on scheduled ID"] -->|out_ID| RD
    RD -->|stream| GOE
    RD -->|ID_wr| R
    R -->|ID_count| IBM
    IBM -->|bufm_ID_count| PAC["pac congestion gate"]
```

```
 free-ID low water marks → pac drop policy:
   IDs==0 → drop everything        IDs==1..2 → drop BE + reserved
   IDs==3 → drop BE only           IDs≥4 → accept all   (graceful degradation!)
```

---

## 7. Control & telemetry flow

### 7.1 CPU register access (cfg bus)

```mermaid
sequenceDiagram
    participant CPU
    participant SS as sync_sig (CDC)
    participant MC as Manage_CTRL FSM
    CPU->>SS: cfg_cs_n=0, rw, addr, wdata
    SS->>MC: synchronized cs_n
    MC->>MC: IDLE→WRITE/READ→ACK
    MC-->>CPU: cfg_rdata (read) / cfg_ack_n=0
    Note over MC: reg0 write: mac[7:0]==0→master else slave, sync_start=1
```

### 7.2 Beacon report / update loop (lreport ↔ lupdate ↔ CNC)

```mermaid
flowchart LR
    subgraph Switch
        C1[all counters<br/>esw/eos/goe/q0-q3] --> LRPT[lreport]
        LRPT -->|"beacon report frame<br/>{direction, tb_depth, tb_para, slot_period, counters}"| OUT2[to CNC]
        IN2["beacon update frame<br/>msgType=0xF"] --> LUPT[lupdate]
        LUPT -->|cycle5: latch regs| REGS[("runtime regs<br/>direction, token_bucket_para,<br/>token_bucket_depth, direct_mac,<br/>time_slot_period")]
        REGS -->|rate/depth| GC
        REGS -->|slot_period| SLOTGEN["lcm slot toggle"]
        REGS -->|direction, direct_mac| PFW
        LUPT -->|cycle11: commit toggle| LRPT
    end
    OUT2 --> CNC2[CNC / tsn_insight]
    CNC2 --> IN2
```

---

## 8. TSN NIC flow

### 8.1 TX generation flow (PGM)

```mermaid
flowchart LR
    CFGF["config frames"] --> PHU[PHU: write 8 headers] --> HDR[("PKT_HDR_RAM 128×64")]
    CFGF --> LAU[LAU: write GCL + lengths + TB params] --> GCL[("GCL_RAM 128×32")]
    GCL --> GCM["GCM: read entry @slot_ID<br/>gate open? ∧ req?"]
    TGR1["TGR×8 token buckets<br/>RT≥len → req"] --> GCM
    GCM -->|valid[8]| TSM[TSM priority pick]
    TSM -->|selected[8]| DRM[DRM: fetch header] --> PHE["PHE: add timestamp+slot<br/>TX counters"]
    TSM -->|selected| TGR1
    PHE --> TXS["134-bit stream → FPGA-OS → MAC"]
```

### 8.2 RX statistics & sampling flow

```mermaid
flowchart LR
    RX[pktin] --> F1["fsm_1..8:<br/>5-tuple rule/mask match<br/>→ per-stream pkt/byte counters"]
    RX --> ENC[ssm_encap: parse 5-tuple] --> SAMP["ssm_sample: 1-in-N<br/>stamp capture time"] --> OUTS[sampled frames → telemetry]
    F1 --> ARM[ARM: report frames]
    SAMP --> ARM
```

---

## 9. State machines

### 9.1 DMUX (ingress classify)

```mermaid
stateDiagram-v2
    [*] --> IDLE_S
    IDLE_S --> SWITCH_S: word0 (type=01) captured
    SWITCH_S --> SWITCH_S: capture word1
    SWITCH_S --> TRANRX_S: word2 = PTP & match → local
    SWITCH_S --> TRANMUX_S: not PTP → forward
    SWITCH_S --> TRANRXMUX_S: PTP bcast (slave) → both
    SWITCH_S --> DISCARD_S: PTP not for me
    TRANRX_S --> IDLE_S: on LAST word
    TRANRX_S --> SWITCH_S: next frame already queued
    TRANMUX_S --> IDLE_S: on LAST word
    TRANRXMUX_S --> IDLE_S: on LAST word
    DISCARD_S --> IDLE_S: on LAST word
```

### 9.2 pke / pfw / pac (shared 3-stage pipeline pattern)

```mermaid
stateDiagram-v2
    pke: IDLE_S → MD1 (word0) → PARS_S (word2 classify) → TRANS_S (stream + latched type/key)
    pfw: IDLE_S → S_COM_S (capture) → D_COM_S (decide action) → TRANS_S (stream) | DIC_S (drop)
    pac: IDLE_S (gate by free-ID) → TRANS_S (rewrite+stream) | DIC_S (drop, still emit port2)
```

### 9.3 data_ctrl RAM write/read

```mermaid
stateDiagram-v2
    direction LR
    W_IDLE_S --> FIRST_S: waddr_wr & data_wr
    FIRST_S --> WRITE_S: first word stored
    WRITE_S --> W_IDLE_S: word type=10
    R_IDLE_S --> WAIT0_S: raddr_wr
    WAIT0_S --> WAIT1_S: RAM latency +1
    WAIT1_S --> READ_S: RAM latency +2
    READ_S --> R_IDLE_S: last word seen
```

### 9.4 PTP TX_PROC

```mermaid
stateDiagram-v2
    idle_s --> trans_meta1: ready & a request pending
    trans_meta1 --> trans_fdata: word0 metadata
    trans_fdata --> trans_sdata: word1 (MAC/EthType/0x88F7)
    trans_sdata --> trans_tdata: word2 (PTP header)
    trans_tdata --> trans_edata: word3
    trans_edata --> idle_s: LAST + type pulse + RTT latch
```

### 9.5 lreport / lupdate / lcm

```mermaid
stateDiagram-v2
    lreport: IDLE_S ⇄ TRAN_S (transparent forward)
    lreport: IDLE_S → Set1_S → Set2_S → Set3_S → BTRAN_S (inject beacon)
    lreport: BTRAN_S → TRAN_S (5-cycle report words) → IDLE_S
    lupdate: IDLE_S → UPDATE_S (msgType=0xF to me) → commit @cnt11 → IDLE_S
    lupdate: IDLE_S → TRAN_S (pass) | DISC_S (drop spoofed local)
```

---

## 10. Timing reference

| Quantity | Value | Source |
|---|---|---|
| Clock | 125 MHz (8 ns) | platform |
| Timer tick | 1 × 8 ns | `cyc_cnt` |
| 1 ms boundary | 125 000 ticks | `ms_cnt` |
| CQF slot (default) | 2⁷ = 128 ticks = **1.024 µs** | `time_slot_period=7` |
| CQF slot range | 2⁷ … 2¹⁶ (1.024 µs … 524 µs) | period 7…16 |
| Token refill | every 1000 ticks = **8 µs** (`gc` negedge counter) | `TB_cnt≥999` |
| Sync frame period | `sync_cmp_cnt==0x1E848` ≈ 125 000 ticks = 1 ms | `CYC_SYNC` |
| Output FIFO almost-full | `usedw > 20` blocks scheduling | `gc` |
| RAM read latency | 2 clocks | `data_ctrl` WAIT0/WAIT1 |
| PTP msgTypes | 1=Sync, 3=Delay_Req, 4=Delay_Resp, 5=test | RX/TX_PROC |
| Worst-case TSN latency (CQF) | ≤ 2 slots + queue service (≈2.048 µs @defaults) | §5.1 |

---

*Diagram companion file — see `RTL_ARCHITECTURE_GUIDE.md` for module-by-module
functionality, register maps, and Work-1/Work-2 reuse guidance.*
