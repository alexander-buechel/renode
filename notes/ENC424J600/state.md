# ENC424J600 Renode peripheral — working notes

## Goal

Implement a Renode peripheral for the Microchip ENC424J600/624J600 SPI Ethernet
controller, modeled after the existing `ENC28J60` peripheral, using the vendor
datasheet (`datasheets/ENC424J600/ENC424J600.pdf`, converted markdown under
`datasheets/markdown/ENC424J600/`) as the reference — in particular chapter 4
("Serial Peripheral Interface (SPI)") for the wire protocol.

File: `src/Infrastructure/src/Emulator/Peripherals/Peripherals/Network/ENC424J600.cs`

## Scope decisions

Agreed with the user before implementing:

- **Feature scope**: core SPI + TX/RX + interrupts + PHY stub only, matching
  the level of fidelity `ENC28J60.cs` has. Explicitly **out of scope**: DMA
  controller, cryptographic engines (AES / MD5-SHA-1 hashing / modular
  exponentiation), Parallel Slave Port interface, hash-table/pattern-match RX
  filters, flow-control pause-frame generation, real auto-negotiation timing.
  These are stubbed as inert storage registers (reads/writes accepted, no
  behavior) or, for DMA/FC single-byte opcodes, logged and ignored.
- **Test/platform integration**: peripheral class only for now — no `.repl`
  entry or robot test added yet.
- **Target driver**: Zephyr's `drivers/ethernet/eth_enc424j600.c`. Confirmed by
  fetching the actual driver source that it only uses:
  - Unbanked SFR opcodes (`RCRU`/`WCRU`/`BFSU`/`BFCU`) — never bank-select
    opcodes or banked `RCR`/`WCR`/`BFS`/`BFC`.
  - SRAM window opcodes `WGPDATA` (general-purpose write) and `RRXDATA`
    (receive read) only — not `RGPDATA`/`WRXDATA`/`RUDADATA`/`WUDADATA`.
  - Single-byte opcodes: `SETETHRST`, `SETTXRTS`, `SETPKTDEC`, `SETEIE`,
    `CLREIE`.
  - Registers: `ECON1`/`ECON2`, `ESTAT`, `EIR`/`EIE`, `ETXST`/`ETXLEN`,
    `ERXST`/`ERXTAIL`/`ERXRDPT`, `MAADR1-3`, `MACON2`, `MABBIPG`, `MAMXFL`,
    `MIREGADR`/`MICMD`/`MIWR`/`MIRD`/`MISTAT`, PHY regs `PHCON1`/`PHCON2`/
    `PHSTAT3`/`PHANA`/`PHANLPA`, `ERXFCON`, `EUDAST`/`EUDAND`.
  - **Verified separately (explicit ask from the user): the driver does not
    use any cryptographic or DMA features at all** — no AES/HASH/MODEX
    registers, no `EDMA*`/`DMAST` etc., no `CRYPTEN`. This confirms stubbing
    those subsystems out costs nothing for this target.

## Implementation approach

- Unlike `ENC28J60` (which needs per-bank `Dictionary<long, ByteRegister>`
  maps merged together), the ENC424J600 datasheet already defines a flat
  160-byte (`0x00`-`0x9F`) unbanked SFR address space (Table 3-1), so the
  peripheral uses a **single flat `ByteRegisterCollection`** covering that
  range. Banked opcodes (`RCR`/`WCR`/`BFS`/`BFC`) just translate
  `bank * 0x20 + (opcode & 0x1F)` into that same flat address space.
- Registers shared across all 4 banks per the datasheet (`EUDAST`, `EUDAND`,
  `ESTAT`, `EIR`, `ECON1`) are constructed once and inserted into the map at
  all four bank-relative offsets (`0x16..0x1F` + `0x20`/`0x40`/`0x60`).
- SPI protocol state machine (`Mode` enum) implements: banked/unbanked
  N-byte SFR ops (auto-incrementing, wrapping within-bank vs. across the
  whole 0x00-0x9F space respectively), the 6 three-byte pointer
  read/write shortcut opcodes, the 6 SRAM data-window opcodes, `RBSEL`
  (2-byte), and all documented single-byte opcodes.
- 24KB (`0x6000`) SRAM buffer with three independent indirect pointer/window
  pairs (general-purpose, receive, user-defined-area), each with its own
  datasheet-specified wraparound rule (Eq. 3-1/3-2/3-3 in the memory
  organization chapter).
- RX packets are framed as 2-byte next-packet-pointer + 6-byte Receive
  Status Vector + frame data, per chapter 9 (`TABLE 9-1`), not the ENC28J60
  format (2-byte next-ptr + 2-byte status + data).
- Interrupts: `EIE`/`EIR`/`ESTAT`/`ECON1`/`ECON2`, gated by the global
  `INTIE` (EIE bit 15), driving the `IRQ` GPIO (active-low). `SETEIE`/
  `CLREIE` toggle `INTIE` directly (matches chapter 13's interrupt-logic
  description, even though the SPI opcode table's own wording is a bit
  ambiguous about ESTAT vs. EIE).
- PHY registers are stubbed with a fixed "link established, 100 Mbps full
  duplex, auto-negotiation done" status (no real link-down modeling).
- `SETETHRST`/`ECON2.ETHRST` (System Reset) and the full Renode `Reset()`
  share a common `ResetRegisterState()` helper, since a System Reset resets
  all registers/pointers but must leave SRAM buffer contents untouched.

## Bugs found and fixed during implementation

- `TryReceivePacket`'s free-space calculation was initially garbled (used a
  nonexistent `Misc.NormalizeSigned32BitInt` helper); fixed to mirror
  ENC28J60's `bufSize - ((bufSize + head - tail) % bufSize)` formula with
  `ERXTAIL` as the boundary.
- Two fully redundant blocks duplicated the bank-aliasing assignments for
  `EUDAST`/`EUDAND`/`ESTAT`/`EIR`/`ECON1` at bank 2/3 offsets (already
  covered by the single loop over all 4 banks) — removed.
- `WithReservedBits(4, 1, value: true)` doesn't exist as an API (no `value`
  parameter) — was meant to model a stuck-at-1 reserved bit in `EIE` low
  byte; replaced with `WithFlag(FieldMode.Read, valueProviderCallback: _ =>
  true)`.
- `ECON1H.PKTDEC` was missing `FieldMode.Read`, so it would have latched
  the written bit instead of self-clearing like the datasheet requires;
  fixed.
- `EUDAST` reset value bug: initially defaulted to `0x5FA`, confusing it
  with the *different* `EGPRDPT`/`ERXRDPT`/`EUDARDPT` window-pointer reset
  value (which genuinely is `0x5FA`). Per Table 3-7, `EUDAST` itself resets
  to `0x0000`. Fixed.
- `SystemReset()` (triggered by the `SETETHRST` opcode) originally only
  reset a handful of fields, not the full pointer/length state that the
  public `Reset()` did — refactored both into a shared
  `ResetRegisterState()`.
- Compile errors from the first draft, both fixed:
  - `uint` → `byte` implicit-conversion errors on the two pointer-read
    `Transmit()` cases (`GetLowByteOf`/`GetHighByteOf` return `uint`) — added
    explicit `(byte)` casts.
  - `CS0192` (readonly field assigned via `out` outside the constructor) on
    10 fields, because register construction was factored into a
    `CreateRegisters()`/`CreatePhyRegisters()` helper rather than being
    inline in the constructor body (C# only allows `out`-assignment of
    `readonly` fields textually inside the constructor). Fixed by dropping
    `readonly` from those field declarations (`receiveEnabled`,
    `crcEnabled`, `globalInterruptEnabled`, `packetPendingInterruptEnabled`,
    `transmitDoneInterruptEnabled`, `linkChangeInterruptEnabled`,
    `transmitDoneInterrupt`, `linkChangeInterrupt`, `miiRegisterAddress`,
    `phyWriteLow`).

## Build status

`dotnet build src/Infrastructure/src/Infrastructure.csproj -c Release`
succeeds: 0 warnings, 0 errors.

## Not yet done

- No `.repl` platform entry (e.g. `ethernet: Network.ENC424J600 @ spi1`) has
  been added to any board file.
- No Robot Framework test.
- Not yet booted against a real Zephyr image inside Renode — verification so
  far is static (datasheet cross-referencing + reading the Zephyr driver
  source), not an end-to-end run. Recommended next step before trusting the
  model: build a Zephyr sample with `CONFIG_ETH_ENC424J600=y` and boot it
  against a board `.repl` that instantiates this peripheral, watching for
  unhandled-register warnings and confirming DHCP/ping works.

## End-to-end example plan (2026-07-23)

Goal: boot a real Zephyr image against this peripheral inside Renode, as a
minimal reusable example, before trusting the model further.

- **Board**: `nrf52840dk/nrf52840`, *not* the nRF54LM20 DK used by the rest of
  the `~/projects-opensource/nrf54-playground` work. Checked and confirmed:
  Renode currently has **no SPI peripheral model for the nRF54 series at
  all** — `nrf54-playground/app/renode/nrf54LM20_hello_world.repl` only has a
  `Tag` placeholder covering `spi20`-`spi24`, no `SPI.NRF54*_SPI` C# class
  exists in `src/Infrastructure`. Using nRF54LM20 here would mean building an
  nRF54 SPIM model first — a separate, bigger project. nrf52840dk already has
  a working `SPI.NRF52840_SPI` model (`platforms/cpus/nrf52840.repl`,
  `spi2 @ 0x40023000`), so it's the path of least resistance for validating
  ENC424J600 itself. (Discussed with the user, who confirmed this choice.)
- **Zephyr side needs no new code.** Zephyr already ships
  `boards/shields/link_board_eth` (Phytec's ENC424J600 Arduino shield),
  wiring `microchip,enc424j600` onto `&spi3` (`arduino_spi`) with
  `int-gpios` on Arduino header D9. The driver's Kconfig
  (`depends on DT_HAS_MICROCHIP_ENC424J600_ENABLED`) auto-enables once the
  shield is applied.
- **Sample apps**: `samples/net/sockets/echo_server` +
  `samples/net/sockets/echo_client`, built with
  `-b nrf52840dk/nrf52840 -- -DSHIELD=link_board_eth`. Chosen over a
  DHCP-based sample because **Renode's `NetworkServer`
  (`src/Renode/Network/NetworkServer/NetworkServer.cs`) has no DHCP
  support** — it only answers ARP requests and hosts an optional TFTP
  module — so a DHCP client would just hang forever. `echo_server`/
  `echo_client` instead ship with mirrored static IPv4 config out of the box
  (server `192.0.2.1` / peer `192.0.2.2`, client the reverse), and the
  client logs `"UDP: Exchanged %u packets"` on success — a clean pass/fail
  signal that needs no Renode-side scripting beyond a plain L2 switch.
- **Renode-side files to add**:
  - `platforms/boards/nrf52840dk_nrf52840-enc424j600.repl` — `using`s the
    stock `nrf52840dk_nrf52840.repl`, adds `spi3: SPI.NRF52840_SPI @ sysbus
    0x4002F000` (nRF52840's real SPI3/SPIM3 base address; not modeled in the
    stock repl, which only wires spi2) and `ethernet: Network.ENC424J600 @
    spi3` with `-> gpio1@11` (Arduino D9 per the board's arduino_header
    gpio-map, matching the shield's `int-gpios`). Modeled directly on the
    existing `platforms/boards/arduino_101-shield.repl` (ENC28J60) pattern —
    CS is handled by the SPI driver itself, no separate wiring needed.
  - `scripts/multi-node/nrf52840dk_enc424j600_echo.resc` — two-node script
    modeled directly on the existing `scripts/multi-node/sam_e70.resc`
    pattern (`emulation CreateSwitch`, load the platform twice for
    server/client, `connector Connect ethernet switch` each, `mach clear`
    between them).
- **Verification**: rebuild Renode (submodule already compiles per above;
  `output/bin/Release` exists from a prior build, just needs a rebuild to
  pick up `ENC424J600.cs`), run headless, watch the client's UART for the
  exchanged-packets log line, confirm no "unhandled register" warnings from
  ENC424J600 in the log.
- **Optional follow-up**: a Robot Framework test under `tests/` using
  `Wait For Line On Uart` on that log line, if this should become
  upstreamable later.
- Not yet implemented — this is the plan to execute next.


## Notes on alterntive approch
first run the renode example with the existing clent host with Yes!  ENC28J60 on "MikroElektronika ETH Click" shield.
