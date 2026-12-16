# OpenTSN architecture — verified block diagrams and flowcharts

**Revision audited:** `54524b224093008ca91e9476d12467e48ab18e5e` · **16 December 2026**

This file diagrams the **supplied source**, not an idealized IEEE-compliant TSN switch. Read with [the file-by-file audit](OPENTSN_01_REPOSITORY_AUDIT.md) and [reuse/gap analysis](OPENTSN_03_REUSE_AND_GAPS.md). Source prefixes `R/`, `S/`, `N/`, `T/`, `G/`, `U/` and `OS/` are expanded in report 1, §1.3.

**Diagram syntax:** all 15 Mermaid graphs across reports 2–3 were parsed with Mermaid 11.12.2; this checks diagram syntax, not RTL behavior or visual layout.

**Legend:** solid arrows are packet/payload paths unless labeled otherwise; dashed arrows carry control, descriptors, status or timing. A FIFO/RAM shown as external/IP means its **implementation is missing from the loose RTL**. FPGA OS internals shown below are documented services behind a black box, not recovered portable source. Mermaid diagrams have adjacent text/ASCII equivalents so the architecture remains readable without a Mermaid renderer.

## 1. Three different designs, not one interchangeable core

| Design/source set | Ingress boundary | Outputs | Scheduling |
|---|---|---|---|
| Ring `R/um.v` | One aggregate 134-bit FAST stream | Buffered/scheduled ring ports 0/1; direct endpoint port 2; early mirror port 3 | One EOS, four descriptor queues: two TS ping-pong, one RC/control, one BE |
| Star `S/um.v` | One aggregate 134-bit FAST stream | Four independently buffered/scheduled channels | Four EOS instances, each with its own four descriptor queues and token state |
| NIC/tester `N/UM.v` | Four individual port streams plus CPU channel | Port 0 reports; port 1 generated test frames; port 3 sampled receive frames; CPU loopback | Eight token requests ANDed with eight gate bits, then one template selected; no eight arbitrary-payload TX queues |
| Generic archived `U/um.v` | One aggregate stream plus DMA/control and external match interface | One FAST stream | Generic parse/key/match-interface/action/output pipeline, **no TSN EOS** |

Compile each source set independently. Ring/star/generic modules with the same names cannot coexist in one library without renaming or disciplined file-set separation. NIC `UM`/`LCM` are uppercase, unlike switch `um`/`lcm`.

## 2. Whole experimental network and the platform boundary

### 2.1 Network context from the operation manual

The original demo uses six OpenBox switch nodes in a ring, a PC CNC, a mirrored-state analyzer/Insight, endpoints and a separate tester. This is a **deployment example**, not a topology hard-coded as six nodes in every RTL module.

```mermaid
flowchart LR
    CNC["PC CNC\nmanual/static configuration"] -. "proprietary update frames" .-> SW0["Switch 0"]
    SW0 --- SW1["Switch 1"]
    SW1 --- SW2["Switch 2"]
    SW2 --- SW3["Switch 3"]
    SW3 --- SW4["Switch 4"]
    SW4 --- SW5["Switch 5"]
    SW5 --- SW0
    SW0 -->|"port 3 early mirror"| NA["OpenBox state analyzer / NA"]
    NA -. "JSON / custom TCP" .-> GUI["PC Insight Qt UI"]
    SW3 --- CAM["Camera / ordinary Ethernet endpoint"]
    SW5 --- VID["Video receiver"]
    TEST["Separate test instrument"] --- SW1
    TEST --- SW4
```

ASCII equivalent:

```text
                        CNC PC (port 2 of SW0)
                                  |
                 SW0 ----- SW1 ----- SW2
                  |         |         |
                 SW5 ----- SW4 ----- SW3
                  |         |         |
             receiver    tester     camera
                  SW0 port3 -> NA/state analyzer -> TCP -> Insight
```

The diagram is logical; the manual's exact ring links are `SW0.p1→SW1.p0`, `SW1.p1→SW2.p0`, …, `SW5.p1→SW0.p0`, with the return direction on the same Ethernet links. All local endpoint/CNC links use switch port 2. Evidence: `doc/操作手册/OpenTSN组网操作手册.pdf`, pp.8–11.

**Version distinction:** that manual's older ANT bundle uses instrument ports 2/3 in its example. The later `N/UM.v`/NIC manual uses generated output **port 1** and receive input **port 2**. They are not established as identical firmware/source builds. Do not wire the NIC from the older ANT illustration.

### 2.2 Where the portable-RTL boundary actually ends

```mermaid
flowchart LR
    PHY["Ethernet PHYs / GMII pins"] <--> OS["FPGA OS\nopaque vendor netlist\nMAC-facing / metadata / DMA / output buffering services"]
    CPU["Zynq CPU + FAST driver / SDK"] <--> OS
    OS -->|"FAST ingress\n134 bits + beat/completion flags"| UM["Chosen user module\nring, star OR NIC"]
    UM -->|"FAST egress streams"| OS
    OS -. "ready / output FIFO occupancy" .-> UM
    UM -. "cyc_init + temp_cnt\nswitch designs only" .-> OS
    CPU -. "local-bus device ID / PTP control\nthrough platform" .-> UM
```

```text
PHY/MAC/platform [opaque FPGA OS] <--- FAST contract ---> inspectable UM RTL
                          ^                                    |
                   CPU/driver/SDK               missing RAM/FIFO definitions
```

Two metadata beats (32 bytes) precede the Ethernet bytes. `[133:132]` marks first/middle/final; `[131:128]` counts invalid tail bytes; `[127:0]` holds payload. `data_wr` qualifies a beat; `valid`/`valid_wr` convey **packet-completion validity**, not AXI per-beat handshake. Correct conversion requires packet framing, error handling, metadata construction and whole-frame buffering/admission, not just width conversion.

- `OS/1in_4out/OPEN_TSN.v:350–392` explicitly wires the ring UM and correction signals.
- `OS/1in_1out/OPENBOX_V2.v:229–403` wires the generic UM, including an external lookup path into the opaque OS. It has a concrete version mismatch (`.ctrl_valid()` is absent from `U/um.v`, lookup index width differs).
- The three 5in/5out stubs expose separate per-port and CPU channels, whereas **both** switch UMs consume aggregate ingress. A compatible star board top/aggregator is not included.
- `N/UM.v` has no external synchronization-counter correction ports. The NIC-specific FPGA-OS manual describes departure timestamp modification; that logic is not inspectable in `N/`.

## 3. Ring switch — actual data and control connections

### 3.1 Packet path, bypasses and descriptor path

```mermaid
flowchart LR
    IN["Aggregate FAST ingress"] --> PTP["PTP wrapper\nDMUX / custom sync / MUX"]
    PTP --> LR["lreport\nforward or inject beacon"]
    LR --> LU["lupdate\nconsume local update / forward"]
    LU --> PING["ping_cnt\ndebug marking"]
    PING --> PKE["pke\nclass + 102-bit key"]
    PKE --> PFW["pfw\nring forwarding action"]
    PFW --> PAC["pac\nadmit / rewrite / replicate"]
    PAC -->|"buffered ring packet"| IBM["ibm\npayload + ID association"]
    IBM -->|"packet write"| CACHE["data_cache\naddr_mgmt + data_ctrl + RAM"]
    CACHE -->|"selected packet read"| EBM["ebm\nforward or suppress policed packet"]
    EBM --> GOE["goe\nnumeric output 0/1 demux"]
    GOE --> P0["port 0"]
    GOE --> P1["port 1"]
    PAC -->|"local / broadcast copy\nNO EOS"| P2["port 2 endpoint"]
    PAC -->|"early forwarded copy\nNO EOS"| P3["port 3 mirror"]
    PAC -. "class / length / output TS metadata" .-> IBM
    CACHE -. "allocated ID + free count" .-> IBM
    IBM -. "free count" .-> PAC
    IBM -. "24-bit descriptor with ID" .-> EOS["eos\nqs / mb / gc / ts"]
    EOS -. "8-bit buffer ID" .-> EBM
    EOS -. "bandwidth_discard" .-> EBM
    EBM -. "ID request" .-> CACHE
    EBM -. "packet completion" .-> EOS
    PTP -. "device_id" .-> LU
    PTP -. "precision_time / device_id" .-> LR
    LU -. "direct MAC / direction" .-> PFW
    LU -. "token depth / rate" .-> EOS
    SLOT["lcm slot-parity logic"] -. "slot flag" .-> EOS
    PTP -. "precision_time" .-> SLOT
    OCC["FPGA-OS port0/1 occupancy"] -. "usedw" .-> EOS
```

ASCII equivalent (the most important architectural distinction):

```text
OS ingress -> PTP -> lcm[lreport -> lupdate] -> ping_cnt -> esw[pke -> pfw -> pac]
                                                                            |
                   +--------------------------------------------------------+
                   |                                 |                  |
                   v                                 v                  v
             IBM -> packet RAM                  port 2 direct      port 3 early tap
              |          |                        [no EOS]           [no EOS]
      descriptor+ID      +----read----> EBM -> GOE -> ports 0 / 1
              v                         ^
          EOS: QS -> MB <---TS----------+    (selected ID)
                    ^       ^            |
                    |       +---GC       +-> packet-completion feedback to GC
                    |            ^
              queue-empty/heads  slot flag + usedw + token parameters
```

Source wiring: `R/um.v:125–364`; ESW composition `R/esw.v:66–162`; bypass output generation `R/pac.v:117–280`; ring GOE `R/goe.v:90–164`. The ring top's GOE instance is malformed at `R/um.v:342`. Its intended connections are explicit enough to diagram, but this figure **does not imply an unmodified successful build**.

### 3.2 What happens to an ordinary packet

1. The platform has already supplied FAST headers, input port, length and timestamp. DMUX determines whether custom synchronization consumes or also forwards it; MUX emits one complete packet.
2. `lreport` passes it with destination module ID 1; it can instead hold ingress between packets and insert a telemetry beacon. `lupdate` consumes locally addressed update frames and drops local-source recirculation, otherwise forwards.
3. `ping_cnt` optionally marks fixed-offset ping/debug traffic. `pke` extracts class, source/destination MACs and input port. `pfw` decides local, ring direction, replication or discard.
4. `pac` checks buffer availability **for the buffered path**, rewrites output metadata and produces a descriptor. Local packets and a broadcast local copy go to port 2; early mirrored traffic goes to port 3 without the EOS queue.
5. IBM and the cache associate a packet ID with its descriptor. Packet bytes are written once into one fixed 128-beat block; only the small descriptor enters EOS.
6. EOS selects a descriptor. EBM requests its buffer ID, reads the packet, optionally suppresses it if token-deficient, then GOE routes surviving packets to numeric output 0 or 1.
7. Completion lets GC start another scheduling round. Freeing/reusing the packet block is managed by `addr_mgmt`; output data entering an FPGA-OS queue is **not yet a measured wire departure**.

### 3.3 Ring forwarding/admission decision flow

```mermaid
flowchart TD
    START["pke extracts fixed class / MACs / ingress"] --> CHECK["pfw ring source/destination policy"]
    CHECK -->|"reject / recirculation"| DROP["discard packet"]
    CHECK -->|"destination is direct local endpoint"| LOCAL["PAC -> port 2\nunscheduled local delivery"]
    CHECK -->|"ring forward or broadcast"| FREE{"free packet IDs?"}
    FREE -->|"0"| DROP
    FREE -->|"1 or 2"| TSONLY{"TS/control class?"}
    TSONLY -->|"no"| DROP
    TSONLY -->|"yes"| STORE["PAC -> IBM -> cache\nTS descriptor -> EOS"]
    FREE -->|"3"| NONBE{"not best effort?"}
    NONBE -->|"no"| DROP
    NONBE -->|"yes"| STORE
    FREE -->|"4 or more"| STORE
    STORE --> NEXT["EOS waits/selects next descriptor"]
    LOCAL -. "early mirror policy" .-> MIRROR["port 3 copy"]
    STORE -. "early mirror policy" .-> MIRROR
    CHECK -. "broadcast also makes local copy" .-> LOCAL
```

This is a **class-based buffer protection policy**, not a per-stream bandwidth contract. The graph simplifies detailed source-MAC/input-port cases; the actual ring policy is `R/pfw.v:110–234`. Thresholds are `R/pac.v:132–153`. The mirror is generated at PAC, so do not interpret it as a post-shaper lossless tap.

## 4. Star/non-ring switch — four independent egress chains

```mermaid
flowchart LR
    I["Aggregate FAST ingress"] --> P["PTP"] --> L["lcm\nlreport -> lupdate"] --> K["pke\nclass + DMAC/ingress key"] --> F["pfw\n12-entry table / broadcast / multicast"] --> A["pac\nport bitmap replication + admission"]
    A -->|"packet + TS_MD 0"| I0["IBM0"]
    A -->|"packet + TS_MD 1"| I1["IBM1"]
    A -->|"packet + TS_MD 2"| I2["IBM2"]
    A -->|"packet + TS_MD 3"| I3["IBM3"]
    I0 --> C0["cache0"]
    I1 --> C1["cache1"]
    I2 --> C2["cache2"]
    I3 --> C3["cache3"]
    I0 -. "descriptor + ID" .-> E0["EOS0"]
    I1 -. "descriptor + ID" .-> E1["EOS1"]
    I2 -. "descriptor + ID" .-> E2["EOS2"]
    I3 -. "descriptor + ID" .-> E3["EOS3"]
    E0 -. "ID / discard" .-> B0["EBM0"]
    E1 -. "ID / discard" .-> B1["EBM1"]
    E2 -. "ID / discard" .-> B2["EBM2"]
    E3 -. "ID / discard" .-> B3["EBM3"]
    C0 -->|"packet read"| B0
    C1 -->|"packet read"| B1
    C2 -->|"packet read"| B2
    C3 -->|"packet read"| B3
    B0 -. "ID request" .-> C0
    B1 -. "ID request" .-> C1
    B2 -. "ID request" .-> C2
    B3 -. "ID request" .-> C3
    B0 --> GO["goe\nfour independent wire-through channels"]
    B1 --> GO
    B2 --> GO
    B3 --> GO
    GO --> O0["port 0"]
    GO --> O1["port 1"]
    GO --> O2["port 2"]
    GO --> O3["port 3 / optional TAP"]
    L -. "table + TAP configuration" .-> F
    L -. "TAP" .-> A
    L -. "slot flag / rate / depth" .-> E0
    L -. "same config values" .-> E1
    L -. "same config values" .-> E2
    L -. "same config values" .-> E3
```

The four chains above have independent ownership/queues. Free-ID and completion feedback are summarized below rather than drawn four more times:

```text
PAC_i payload --> IBM_i --> cache_i write
PAC_i TS_MD  --> IBM_i + allocated ID --> EOS_i --> EBM_i ID/discard
cache_i read -------------------------------> EBM_i --> GOE channel i --> port i
EBM_i ID request --> cache_i; EBM_i completion --> EOS_i
cache_i free count --> IBM_i's registered report --> PAC_i
FPGA-OS usedw_i --> EOS_i GC
```

Evidence: `S/um.v:246–893`, `S/esw.v:110–253`, `S/pac.v:194–708`, `S/goe.v:77–95`.

Important distinctions from the ring:

- PKE key is **54 bits** `{input port, destination MAC}`, not the ring's 102-bit source/destination key.
- PFW has 12 configured destination entries and 16-bit per-entry output fields, ultimately used as physical-port bitmaps. It does not learn source addresses, run spanning tree, or implement a general multicast membership protocol.
- Broadcast excludes ingress (generated-control handling is special); IPv4 multicast prefix `01:00:5E` is recognized and table matching determines the action. Unknown unicast/table misses are discarded, not treated as a fully learning bridge.
- Every output, including port 2 and the optional port-3 tap, traverses its **own** IBM/cache/EOS/EBM. There is no ring-style direct-local bypass. TAP mode also rejects ingress on port 3.
- Packet replication creates **separate stored copies** with separate descriptors/IDs. It is not an IEEE 802.1CB sequence recovery/elimination implementation.
- Slot phase/configuration values are shared, but the four token balances, metadata FIFOs and payload RAMs are independent. GOE performs no cross-port arbitration.
- Star `addr_mgmt` allocates at packet start and returns an ID to the free FIFO at read-request start; ring allocation/free timing differs. This matters for ownership proofs.

## 5. EOS and packet storage — common mechanisms in detail

### 5.1 Descriptor scheduler, not a full-packet queue array

```mermaid
flowchart LR
    MD["24-bit TS descriptor\nclass / FAST length / ring output / ID"] --> QS["qs\nclass + arrival phase"]
    QS --> Q0["Q0: 9-bit x16\nTS received in phase 0"]
    QS --> Q1["Q1: 9-bit x16\nTS received in phase 1"]
    QS --> Q2["Q2: 20-bit x16\nRC length+ID / control zero-charge"]
    QS --> Q3["Q3: 9-bit x16\nBE"]
    Q0 -. "empty + head output" .-> GC["gc\nphase / occupancy eligibility\naggregate token accounting"]
    Q1 -. "empty + head output" .-> GC
    Q2 -. "empty + length + output" .-> GC
    Q3 -. "empty + head output" .-> GC
    GC -. "4 eligibility bits" .-> TS["ts\nstrict priority"]
    TS -. "one dequeue" .-> MB["mb\nselected descriptor / ID mux"]
    Q0 --> MB
    Q1 --> MB
    Q2 --> MB
    Q3 --> MB
    MB -. "buffer ID, through TS register" .-> EBM["ebm"]
    GC -. "bandwidth_discard for selected Q2" .-> EBM
    TS -. "Q2 dequeue/charge event" .-> GC
    EBM -. "internal end-of-read completion" .-> GC
    TIME["slot phase + port usedw"] -.-> GC
```

`Q0…Q3` FIFOs are instantiated **inside MB**; the separate MB box above emphasizes its selected-ID mux rather than an additional set of queues. `R/eos.v:122–215`, `R/mb.v:67–160`, `R/qs.v:73–95`, `R/gc.v:70–177`, `R/ts.v:57–98` are the direct source evidence. Star changes only the output-occupancy/head-port plumbing here.

| Slot flag | Enqueue incoming TS into | Eligible TS drain queue | Lower-priority eligibility |
|---:|---|---|---|
| 0 | Q0 | Q1 | Q2 then Q3, if nonempty and downstream occupancy allows |
| 1 | Q1 | Q0 | Q2 then Q3, if nonempty and downstream occupancy allows |

The expected packet residence is **at least until the next slot**, not an unconditional fixed latency guarantee. Queue overflow, traffic exceeding one cycle's capacity, timestamp/phase error, output backlogs and nonpreemptive blocking must be bounded separately.

```text
Decision round:
  wait for init or previous EBM completion
  -> evaluate opposite-phase TS head, then RC/control head, then BE head
  -> choose by strict priority subject to usedw
  -> read descriptor and packet ID
  -> if Q2: enough tokens? charge length : mark discard
  -> EBM reads the packet regardless; suppress marked output, release storage
  -> internal completion starts next round
```

The FIFO occupancy checks are fixed thresholds (20 switch, 5 NIC generator), **not remaining-wire-time checks**. A packet can already be queued downstream when a gate/phase changes. Completion at the UM is not a MAC TX timestamp.

### 5.2 Storage and ownership

```mermaid
flowchart LR
    PKT["IBM packet data"] --> DC["data_ctrl\nwrite/read FSMs"]
    DC <--> RAM["ram_134_2048\nmissing implementation\n16 blocks x128 beats"]
    AM["addr_mgmt"] -. "write/read base addresses" .-> DC
    FREE["fifo_8_16\nIDs 0..15"] <--> AM
    AM -. "ID + free count" .-> IBM["IBM descriptor assembly / PAC admission"]
    ID["EBM-selected 8-bit ID"] -.-> AM
    DC --> OUT["selected packet back to EBM"]
    DC -. "read completion" .-> AM
```

```text
physical RAM address = {packet_ID[3:0], beat_offset[6:0]}
                      = 4 + 7 = 11 bits
capacity = 2048 x134 bits, of which 2048 x128 bits are packet/metadata bytes
per packet = at most128 beats =2048 FAST bytes =2016 Ethernet bytes
```

The 128-beat block bound is an addressing capacity, **not a parser-enforced maximum**. Missing tails/oversize packets can cross blocks. Four star caches multiply the memory use by four. Depth-16 descriptor FIFOs reference these blocks; they do not each contain 16 complete Ethernet frames.

**Ownership difference:** ring returns ID after the RAM read finishes (`R/addr_mgmt.v:180–198`); star returns it when the read request starts (`S/addr_mgmt.v:184–201`). The latter allows an ID to become available while its old data is still being read; safe simultaneous read/write behavior has not been demonstrated. A replacement allocator should have explicit reserve/commit/abort/read-done transactions.

### 5.3 Wire-time example: why the phase bit is insufficient

At 125 MHz a 16-byte UM beat takes 8 ns, but a 1-Gbit/s link takes 128 ns for the same 16 bytes, before considering framing overhead. A full-size 1,518-byte Ethernet frame occupies about **12.304 µs including 8 bytes preamble/SFD and 12 bytes IFG**, assuming the 1,518 bytes include FCS. This is a basic serialization calculation, not a measured repository result.

A switch exponent `n` corresponds nominally to `2^n ×8 ns`, because LCM operates on 8-ns tick counts. For `n=7`, that is **1.024 µs**, much shorter than a maximum frame's wire occupancy. Consequently, “gate closes at the slot edge” cannot be inferred from the code: a wire-time guard/admission rule, bounded downstream buffering and/or preemption-aware MAC support is needed for a TSN timing contract.

## 6. Custom synchronization and management

### 6.1 PTP wrapper and internal control

```mermaid
flowchart LR
    IN["FAST packet input"] --> D["DMUX\nuntagged EtherType / DMAC / role"]
    D -->|"PTP-path packet"| RX["RX_PROC\nFIFO + fixed-field timestamp/key parse"]
    D -->|"bypass / optional duplicate"| BP["MUX bypass FIFOs"]
    RX -. "received type event" .-> CTRL["PTP_CTRL\nfixed master/slave exchange"]
    RX -. "t1 / t4 / t2-record" .-> CY["CYC_SYNC\nlocal mixed-radix timer / offset correction"]
    CTRL -. "status_ok / role" .-> CY
    CTRL -. "delay request / response triggers" .-> TX["TX_PROC\nqueued custom frame formatter"]
    RX -. "source/input key + response timestamp" .-> TX
    CY -. "timer / sync trigger" .-> TX
    TX -. "t3" .-> CY
    TX --> TP["MUX TX FIFOs"]
    BP --> M["MUX\npacket-atomic merge, TX preferred"]
    TP --> M
    M --> LCM["LCM packet input"]
    MC["Manage_CTRL + sync_sig\nlocal-bus registers"] -. "role / MAC / start" .-> CTRL
    MC -. "MAC / role" .-> D
    MC -. "source MAC" .-> TX
    CY -. "precision_time" .-> TIME["LCM slot logic / reporting"]
    CY -. "cyc_init + temp_cnt" .-> OS["external FPGA-OS counters"]
```

ASCII:

```text
                       Manage_CTRL --role/MAC/start--+
                                                    |
ingress -> DMUX -> RX_PROC -> PTP_CTRL -> TX_PROC -> MUX -> LCM
             \       \          |          ^         ^
              \       +timestamps/key------+         |
               +--------------bypass-----------------+
                      CYC_SYNC <--- t1/t2/t3/t4
                         | timer, sync trigger, clock correction
                         +-> LCM precision_time, FPGA-OS cyc_init/temp_cnt
```

Evidence: `R/PTP.v:91–171`, `R/PTP_1588.v:66–203`; the same structural hierarchy exists in star. `PTP_1588` encloses RX_PROC/PTP_CTRL/CYC_SYNC/TX_PROC/Manage_CTRL; MUX and DMUX are siblings in the outer `PTP`.

**Custom behavior, not a compliance label:** master selection follows configured device ID (0 master, others slave); the timestamp format is `{31-bit milliseconds,17-bit 8-ns tick remainder}`; TX uses fixed all-ones synchronization destination and custom `0x0101/0x0301/0x0401` fields. There is no source-established complete gPTP peer-delay, best-master selection or profile-conformance path. External residence/departure timestamp handling is platform-specific. `sync_cnt` is a register input but the timer uses hard-coded cycle constants.

### 6.2 In-band local management flow

```mermaid
flowchart LR
    CNC["CNC libnet / FAST sender"] --> UPDATE["custom 0x88F7 message F\nlocal destination MAC"]
    UPDATE --> PTP["PTP bypass routing"] --> LR["lreport"] --> LU["lupdate"]
    LU -. "live config registers" .-> CFG["direct MAC / direction\nrate / depth / slot exponent\nstar: 12 entries + TAP"]
    LU -. "update response toggle" .-> LR
    CNT["module counters / occupancies"] -.-> LR
    TIME["precision_time trigger"] -.-> LR
    LR --> REPORT["insert message E/F beacon"]
    REPORT --> LU
    LU --> ESW["ESW and normal forwarding path"]
    ESW --> NA["CNC / NA report receiver"]
    NA -. "custom TCP + JSON" .-> QT["Insight"]
```

The cycle in this graph is intentional **composition/data flow**, not a combinational loop: reports are generated by `lreport`, pass through downstream `lupdate` and then leave via ESW. Updates consumed by LU change registers and a response toggle; there is no packet re-injection from ESW back into the same LCM instance.

No secured/standard management transport or atomic all-register configuration commit is present. Ring's GOE report counters are left open in the top level; star expands telemetry to all four egress schedulers and route entries. Counters describe events at those module boundaries, not necessarily delivered frames on a wire.

## 7. NIC/tester — generated traffic, receive statistics and samples

### 7.1 Physical channels and top-level RAMs

```mermaid
flowchart LR
    C0["port 0 input\n0xFF01 control"] --> L["LCM\nPHU / LAU / ARM\nlocal timestamp + slots"]
    L --> O0["port 0 output\nconfiguration/counter reports"]
    L -. "32 x128 gate words" .-> GR["ram_128_32\nGCL RAM, missing implementation"]
    L -. "2 banks x8 x4 header words" .-> HR["ram_128_64\ntemplate RAM, missing implementation"]
    L -. "length/rate/depth/slot/test control" .-> P["PGM\n8 TGR + GCM + TSM + DRM + PHE"]
    GR -. "gate data" .-> P
    HR -->|"four template words"| P
    P --> O1["port 1 output\ngenerated test traffic"]
    P -. "8 TX counts" .-> L
    P2["port 2 input\nreturned test traffic"] --> FSM["8 parallel fsm instances\nmasked five-tuple statistics"]
    P2 --> SSM["ssm_encap -> ssm_sample"]
    FSM -. "8 matched packet counts" .-> L
    SSM -. "total observed packet count" .-> L
    L -. "rules / masks / statistics reset" .-> FSM
    L -. "sample frequency / timestamp" .-> SSM
    SSM --> O3["port 3 output\nsampled encapsulated traffic"]
    CPU["CPU input"] --> LOOP["direct wire loopback"] --> CPUO["CPU output"]
```

Precise configuration connections: rules/masks and statistics reset go to `fsm`; timestamp/sample frequency go to SSM. `N/UM.v:97–110,207–538` is the authoritative wiring. `fsm_byte_num` outputs are left unconnected. No PTP block is instantiated.

```text
port 0 RX -> LCM -> port 0 TX reports
                |-> GCL RAM --------> PGM GCM
                |-> Header RAM -----> PGM DRM -> PHE -> port 1 TX
                |-> all rates/lengths/rules/slots
port 2 RX -> [fsm1 .. fsm8] -> LCM packet counters
          -> ssm_encap -> ssm_sample -> port 3 TX
CPU RX -------------------------------------------> CPU TX
port 2 TX = zeros; port 1 RX and port 3 RX are not processed
```

### 7.2 Packet Generation Module detail

```mermaid
flowchart LR
    R["8 configured rates / depths / lengths"] -.-> T["TGR 1..8\nper-template token requests"]
    SLOT["LCM slot transition"] -.-> T
    T -. "8 requests" .-> G["GCM\nrequests AND current 8-bit gate mask"]
    RAM["GCL RAM\n32 words, 16 slot masks/word"] -.-> G
    IDX["slot_shift_cnt 0..15 / prefetch"] -.-> G
    G -. "eligible request vector" .-> S["TSM\nfixed priority 1 > ... > 8\nFIFO occupancy <=5"]
    S -. "selected one-hot / charge" .-> T
    S -. "template selection" .-> D["DRM\nbase=bank +4*template\n4-word RAM read"]
    H["Header RAM"] --> D
    D --> P["PHE\nFAST metadata + template\ntimestamp/sequence + zero fill"]
    S -. "length/counter selection" .-> P
    TS["local timestamp / slot ID"] -.-> P
    P --> OUT["port 1 FAST output"]
    P -. "end of generated packet" .-> S
    P -. "TX counters" .-> L["LCM / ARM"]
```

Gate-word mapping (`N/GCM.v:130–160`): slot 0 uses RAM data `[7:0]`, slot 1 uses `[15:8]`, …, slot 15 uses `[127:120]`. The five-bit word address wraps across 32 words, giving **512 equal-duration slots**. Within a mask, bit 0 gates template 1, bit 7 gates template 8. TSM favors bit 0.

This source supports studying gate-mask sequencing, but not a claim that the switch contains full Qbv TAS: the switch uses EOS ping-pong queues, while NIC gates **generation requests** and has no standard admin/oper GCL/base-time activation. A selected packet completes even if a mask changes while PHE/FPGA OS is sending it. Rates replenish once per local slot, so changing slot duration changes byte-rate interpretation.

### 7.3 NIC control lifecycle

```mermaid
flowchart TD
    RESET["reset / stopped"] --> PHU["PHU receives subtype 1\nwrites inactive template bank"]
    RESET --> LAU["LAU receives subtype 2\nwrites GCL + fixed parameter array"]
    PHU --> READY{"both updates complete\nand stop released?"}
    LAU --> READY
    READY -->|"yes"| RUN["LCM starts local slot timing\nTGR/GCM requests -> PGM"]
    READY -->|"no"| RESET
    RUN --> STATS["parallel RX statistics and samples\nperiodic ARM reports"]
    STATS --> STOP{"test_stop received?"}
    STOP -->|"no"| RUN
    STOP -->|"yes"| FINAL["stop generation / report final counters\nthen statistics reset"]
    FINAL --> RESET
```

PHU's two-bank headers can be updated while a test runs, but there is no proven packet-boundary-safe bank switch transaction with DRM. LAU writes the active GCL address space in place. The lifecycle diagram shows intended initialization/control, not proof against truncated commands or concurrent reconfiguration.

## 8. The generic FAST archive and software control path

### 8.1 Generic pipeline is a separate architecture

```mermaid
flowchart LR
    IN["FAST ingress"] --> GPP["gpp\nparse / split packet, MD, PHV"]
    GPP --> CACHE["data_cache\npayload FIFO + validity"]
    GPP -. "256-bit MD +1024-bit PHV" .-> GKE["gke\n512-bit key extraction"]
    GKE -. "MD / PHV / key" .-> GME["gme\nmatch-interface association"]
    GME -. "key" .-> MATCH["external matcher\nnot source in UM ZIP"]
    MATCH -. "16-bit index" .-> GME
    GME -. "MD + PHV with index" .-> GAC["gac\naction RAM / metadata rewrite"]
    CACHE --> GAC
    GAC --> GOE["goe\ndiscard/filter + FIFO\nper-flow packet/byte counters"]
    GOE --> OUT["single FAST output"]
    CFG["UM local-bus decoder"] -.-> GPP
    CFG -.-> CACHE
    CFG -.-> GKE
    CFG -.-> GME
    CFG -.-> GAC
    CFG -.-> GOE
```

```text
payload:      GPP -> cache -------------------> GAC -> GOE
side vectors: GPP -> GKE -> GME(index from matcher) -> GAC
control:      DMA/control stream passes through GPP -> GKE -> GME -> GAC -> GOE
registers:    UM decodes local bus to each stage
```

Direct source: `U/um.v:430–692`. The `um`/`goe`/`data_cache` names collide with switch names but have different interfaces and purposes. Generic match/action features cannot be credited to the TSN switch unless deliberately integrated and verified.

### 8.2 TSNLight/Insight and their relationship to RTL

```mermaid
flowchart LR
    TOPO["topology_info"] --> TOP["topology_mgr"]
    FLOW["flow_info"] --> RESV["reserve_mgr"]
    RI["resource_info"] --> RES["resource_mgr"]
    TOP -.-> SCHED["global_sched\npath_compute / reorder / flow_sched"]
    RESV -.-> SCHED
    RES -.-> SCHED
    SCHED -.-> CF["flow_config\nTS function stub\nRC token update attempt"]
    CLI["CNC manual command line"] --> SOUTH["south_io_cnc: libnet\nor south_io: FAST UA"]
    CF -. "incomplete automatic programming" .-> SOUTH
    SOUTH --> SW["switch lupdate / registers"]
    SW -->|"beacon reports"| STATE["south callbacks -> state_mgr"]
    STATE -. "relative timing / counters / status" .-> NORTH["north_io custom TCP + JSON"]
    RES -. "resource JSON" .-> NORTH
    TOP -. "topology JSON" .-> NORTH
    NORTH --> QT["Qt_recv -> shared data\nMainWindow / QCustomPlot"]
```

`T/src/main.c`, `T/lib/libsched/flow_config.c:28–54`, and `T/lib/libsched/flow_sched.c:28–112` establish why static provisioning/reporting is more complete than automatic TS-flow deployment. In the NA main path the scheduling invocation is commented; the operation manual p.22 says flow descriptions are currently used for display, not configuration. TCP/JSON telemetry is not a standard CNC/UNI implementation merely because the application is called CNC.

## 9. Complete source hierarchy summary

`[IP]` means a referenced but missing standalone RAM/FIFO implementation. Multipliers denote repeated instances, not extra source files. This hierarchy includes all 74 loose files; archive files are shown separately. Leaf modules without children still appear.

```text
R/um                                      S/um
├─ PTP (see shared subtree below)          ├─ PTP (same structural subtree)
├─ lcm                                    ├─ lcm
│  ├─ lreport                             │  ├─ lreport (expanded)
│  └─ lupdate                             │  └─ lupdate (table/TAP)
├─ ping_cnt                               ├─ esw
├─ esw                                    │  ├─ pke (54-bit key)
│  ├─ pke (102-bit key)                   │  ├─ pfw (12-entry table)
│  ├─ pfw (ring policy)                   │  └─ pac (four-way replication)
│  └─ pac (ring/local/mirror)              ├─ ibm x4
├─ ibm                                    ├─ data_cache x4 (see cache subtree)
├─ data_cache (see cache subtree)          ├─ eos x4 (see EOS subtree)
├─ eos (see EOS subtree)                  ├─ ebm x4
├─ ebm                                    └─ goe (four wire-through channels)
└─ goe (intended, unnamed instance)

PTP                                  data_cache (one per buffered egress path)
├─ DMUX                              ├─ addr_mgmt
├─ PTP_1588                          │  └─ fifo_8_16 [IP]
│  ├─ Manage_CTRL                    └─ data_ctrl
│  │  └─ sync_sig                      └─ ram_134_2048 [IP]
│  ├─ PTP_CTRL
│  ├─ CYC_SYNC                       eos
│  ├─ RX_PROC                        ├─ qs
│  │  ├─ mux_fifo_w134_d256 [IP]      ├─ mb
│  │  └─ mux_fifo_w1_d64 [IP]         │  ├─ q0fifo_9_16 [IP]
│  └─ TX_PROC                        │  ├─ q1fifo_9_16 [IP]
│     ├─ fifo_w48_d64 [IP]            │  ├─ q2fifo_20_16 [IP]
│     ├─ fifo_w54_d64 [IP]            │  └─ q3fifo_9_16 [IP]
│     └─ mux_fifo_w1_d64 x4 [IP]      ├─ gc
└─ MUX                               └─ ts
   ├─ mux_fifo_w134_d256 x2 [IP]
   └─ mux_fifo_w1_d64 x2 [IP]

N/UM
├─ LCM
│  ├─ PHU
│  ├─ LAU
│  └─ ARM
├─ PGM
│  ├─ TGR x8
│  ├─ GCM
│  ├─ TSM
│  ├─ DRM
│  └─ PHE
├─ fsm x8
├─ ssm
│  ├─ ssm_encap
│  └─ ssm_sample
├─ ram_128_32 [IP]
└─ ram_128_64 [IP]

U/um (generic archive, separate build)
├─ sync_sig
├─ gpp ── sync_sig
├─ data_cache ── sync_sig; packet data/valid FIFOs [IP]
├─ gke ── sync_sig
├─ gme ── sync_sig; RAM + MD/PHV/index/control FIFOs [IP]
├─ gac ── sync_sig; action RAM + MD/PHV/payload/valid FIFOs [IP]
└─ goe ── sync_sig; counter RAM + output data/valid FIFOs [IP]

OS/1in_1out/OPENBOX_V2                OS/1in_4out/OPEN_TSN
├─ FPGA_OS_wrapper [black box]        ├─ FPGA_OS_wrapper [black box]
└─ um [generic-version mismatch]      └─ um [ring interface]

OS/5in_5out/FPGA_OS_wrapper           [standalone black-box declaration]
OS/5in_5out_mac/hw/FPGA_OS_wrapper    [standalone black-box declaration]
OS/5in_5out_tsnnic/FPGA_OS_wrapper    [standalone black-box declaration]
```

The five platform wrapper declarations and two archived board tops account for seven more Verilog files; the generic archive accounts for eight. Together with the 74 loose files, this is the **89-file** HDL coverage total in report 1. Missing memory definitions and opaque platform internals are explicitly outside that hierarchy's inspectable implementation.

## 10. Architectural conclusions for a reusable IP

1. **Preserve the useful split:** packets in a store, descriptors in scheduling queues. Make ownership, frame errors and memory latency explicit rather than preserving incidental FSM delays.
2. **Do not splice the NIC GCM into the switch unchanged.** It gates generation requests on local equal slots; a reusable TAS must gate actual egress queues against a synchronized timebase and account for MAC departure latency.
3. **Separate the MAC adapter, time service, classifier, buffer manager, scheduler, management and telemetry.** The present FAST metadata and fixed board services couple them tightly.
4. **Do not infer end-to-end latency from the arrows.** It depends on admitted traffic, queue depths, link serialization, downstream buffering, topology and clock-error bounds. Report 3 provides a proposed architecture and acceptance tests, distinct from the implemented diagrams here.
