# nRF54L15 vs. nRF52840 — Peripherie-Analyse für Renode

Vergleich von `scratch/nrf54l15_application.svd` gegen `scratch/nrf52840.svd`, abgeglichen mit dem
bestehenden Bestand in `src/Infrastructure/src/Emulator/Peripherals/Peripherals/`.

## Grundlegender Unterschied

nRF54L15 ist ein Multi-Domain-SoC (Cortex-M33 + TrustZone, plus ein VPR/RISC-V-"FLPR"-Coprozessor)
mit einem neuen **DPPI/PPIB**-Interconnect (SUBSCRIBE/PUBLISH-Register) statt der starren PPI-Kanäle
von nRF52. Peripherienamen sind domänenpräfigiert (`GLOBAL_xx00/10/20/30_S/_NS`) und praktisch jedes
Peripheral hat zusätzliche `SUBSCRIBE_*`/`PUBLISH_*`-Register — aber die Kernregister
(TASKS/EVENTS/Konfiguration) sind zu großen Teilen **byte-kompatibel** mit nRF52.

Renode hat bereits WIP-Modelle speziell für nRF54, nicht nur für nRF52840:

```
Miscellaneous/NRF54L_CLOCK.cs      Timers/NRF54H20_GRTC.cs
Wireless/NRF54L_Radio.cs           UART/NRF54H20_UARTE.cs
Miscellaneous/NRF_Bellboard.cs     Miscellaneous/NRF_VPREventInterface.cs
```

`NRF54L_Radio.cs` enthält sogar den Kommentar *"Modeled after NRF52840_Radio, ... against the
nRF54L15 application-core SVD register map"* — es gibt also schon einen begonnenen
Portierungsansatz. Es existiert aber noch **kein** `platforms/boards/nrf54l15*.repl` bzw. `.resc`.

## 1. Bereits vorhanden / direkt nutzbar

| Peripheral | Renode-Klasse | Bemerkung |
|---|---|---|
| RADIO | `Wireless/NRF54L_Radio.cs` | schon 54L15-spezifisch gebaut (BLE-only) |
| CLOCK | `Miscellaneous/NRF54L_CLOCK.cs` | schon vorhanden |
| GRTC | `Timers/NRF54H20_GRTC.cs` | GRTC existiert 1:1 auch in 54L15 (`GLOBAL_GRTC_NS/S`, 0x400E2000) → vermutlich direkt wiederverwendbar |
| UARTE | `UART/NRF54H20_UARTE.cs` | Registerlayout sollte über die 54-Familie gleich sein → prüfen, dann wiederverwenden |
| Bellboard (Domain-Doorbell) | `Miscellaneous/NRF_Bellboard.cs` | generisch, für Cross-Domain-IRQ-Signalisierung nutzbar |
| VPR-Event-Interface (FLPR-Kern) | `Miscellaneous/NRF_VPREventInterface.cs` | für `VPR00` (RISC-V-Koprozessor) |

## 2. Von nRF52840 ableitbar (gleiche Kernregister + DPPI-Erweiterung nötig)

Registerkarten direkt verglichen (TIMER, RTC, EGU, WDT, GPIO) — TASKS/EVENTS/Config liegen auf
**identischen Offsets**, es kommen nur `SUBSCRIBE_*`/`PUBLISH_*`-Blöcke dazu:

| Peripheral | Basis-Klasse (nRF52840) | Aufwand |
|---|---|---|
| TIMER | `Timers/NRF52840_Timer.cs` | gering: SUBSCRIBE/PUBLISH ergänzen |
| RTC | `Timers/NRF52840_RTC.cs` | gering |
| EGU/SWI | `Miscellaneous/NRF52840_EGU.cs` | gering |
| GPIO (P0/P1/P2) | `GPIOPort/NRF52840_GPIO.cs` | **sehr gering** — Register (OUT, DIR, LATCH, PIN_CNF …) sind praktisch 1:1 identisch, nur Basisadresse ändert sich |
| GPIOTE | `GPIOPort/NRF52840_GPIOTasksEvents.cs` | gering–mittel (SUBSCRIBE/PUBLISH) |
| PWM | kein eigenständiges PWM-Modell gefunden, nur Task/Event-Pattern wie Timer | mittel |
| PDM | `Sound/NRF52840_PDM.cs` | gering–mittel |
| I2S | `Sound/NRF52840_I2S.cs` | gering–mittel |
| ECB/CCM/AAR (Legacy-AES) | `Miscellaneous/NRF52840_ECB.cs` | in 54L15 weiterhin vorhanden (`GLOBAL_ECB00/CCM00/AAR00`) neben CRACEN → wiederverwendbar |
| WDT | `Timers/NRF52840_Watchdog.cs` | mittel — neue Events `STOPPED`, `NMIEN*`, `TSEN` |
| SPI/TWI (gemeinsame "Serial Box") | `SPI/NRF52840_SPI.cs`, `I2C/NRF52840_I2C.cs` | Prinzip identisch: SPIM/SPIS/TWIM/TWIS/UARTE teilen sich eine Basisadresse, genau wie bei nRF52840 — Muster ist übertragbar |
| SAADC, QDEC, COMP/LPCOMP, NFCT, TEMP | keine dedizierten Modelle bisher gefunden | mittel, Registerlogik dürfte großteils übereinstimmen |

## 3. Komplett neu zu schreiben (keine nRF52-Entsprechung — neue IP-Blöcke)

| Peripheral | Zweck | Vorhanden in Renode? |
|---|---|---|
| **DPPIC** (00/10/20/30) | Programmierbarer Event-Router (ersetzt starre PPI) | Nein |
| **PPIB** (Bridge zwischen Domains) | Verbindet DPPI-Instanzen verschiedener Power-Domains | Nein |
| **SPU** (System Protection Unit) | Peripherie-/Speicher-Security-Domain-Isolation (TrustZone) | Nein |
| **MPC** (Memory Protection Controller) | Speicher-Security | Nein |
| **KMU** (Key Management Unit) | Schlüsselverwaltung/Provisioning | Nein |
| **CRACEN** (+ CRACENCORE) | Neuer Krypto-Beschleuniger, ersetzt CRYPTOCELL | Nein |
| **RRAMC** | RRAM-Controller (nRF54L15 nutzt RRAM statt NOR-Flash → ersetzt NVMC!) | Nein |
| **GLITCHDET**, **TAMPC** | Security: Glitch-/Tamper-Detection | Nein |
| **CTRLAP** | Control-Access-Port (Debug/Reset-Steuerung) | Nein |
| **TAD** | Trace & Debug | Nein |
| **MEMCONF** | RAM-Retention/-Power-Konfiguration | Nein |
| **OSCILLATORS / REGULATORS / RESET** | ersetzen Teile von CLOCK/POWER (jetzt separate Blöcke) | Nein (evtl. Teile in `NRF54L_CLOCK` abgedeckt — prüfen) |
| **ICACHE / ICACHEDATA / ICACHEINFO** | Instruction-Cache-Controller des App-Cores | Nein |
| **CPUC**, **ETM**, **TPIU** | CPU-Steuerung/Trace (meist nur nötig wenn Debug-Trace simuliert werden soll) | Nein, meist niedrige Priorität |

## 4. Entfällt (in nRF54L15 nicht vorhanden)

- **USBD**, **QSPI** — kommen im Peripherals-Verzeichnis der SVD nicht vor (nRF54L15 hat kein
  USB/QSPI) → `NRF_USBD.cs` wird hier nicht gebraucht.
- **Klassisches PPI** (`NRF52840_PPI.cs`) — wird komplett durch DPPIC/PPIB ersetzt, keine
  Wiederverwendung möglich.
- **CRYPTOCELL/CC_\*** — ersetzt durch CRACEN.
- **NVMC** — ersetzt durch RRAMC (anderes Programmiermodell: RRAM statt Flash-Page-Erase).
- **FICR/UICR/SICR** — in Renode i. d. R. nicht als eigene C#-Klasse modelliert, sondern nur per
  `Tag <addr,addr> "NAME"` in der `.repl`/`ApplySVD` gesetzt (siehe
  `platforms/cpus/nrf52840.repl`) — braucht wahrscheinlich auch für 54L15 keinen echten
  Peripheral-Code, nur Tags/ApplySVD.

## Fazit / Empfehlung

Der pragmatischste Weg wäre, das bereits begonnene Portierungsmuster (`NRF54L_*`, `NRF54H20_*`)
fortzuführen: die task/event-basierten Peripherals (TIMER, RTC, EGU, GPIO, GPIOTE, PDM, I2S,
ECB/CCM/AAR, WDT) von den `NRF52840_*`-Klassen ableiten/erweitern (SUBSCRIBE/PUBLISH ergänzen und
an DPPIC anbinden), während DPPIC/PPIB, SPU/MPC/KMU/CRACEN/RRAMC/GLITCHDET/TAMPC als komplett neue
Peripherals geschrieben werden müssen, da es dafür in Renode noch keinerlei Vorarbeit gibt.

**Nächste mögliche Schritte:**
- Grundgerüst `platforms/cpus/nrf54l15.repl` entwerfen (Domain-Mapping mit den wiederverwendbaren
  vs. neu zu schreibenden Peripherals)
- Eines der komplett neuen Peripherals (z. B. DPPIC/PPIB oder RRAMC) als C#-Modell umsetzen
