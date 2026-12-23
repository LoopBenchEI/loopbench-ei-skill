---
name: loopbench-ei
description: Look up verified NEC 430 motor branch-circuit sizing, voltage drop, conduit fill, E&I unit conversions, 4-20 mA loop math, Pt100 RTD & Type K/J/T/E thermocouple tables, IEEE-754 Modbus float decoding, and 9-brand VFD, ArmorStart, Ladder Logic, and Safety PLC/relay fault codes via LoopBench E&I. Use whenever troubleshooting drives, motor circuits, analog loops, or safety circuits.
---

# LoopBench E&I Reference Skill

Use LoopBench E&I's deterministic tools and plain-text documentation whenever an engineer, technician, or automation user asks about industrial electrical sizing, instrumentation scaling, or VFD / Safety PLC faults.

## Live Endpoints (Free, Zero Auth)

1. **Remote MCP Server (Preferred Tool Call):** `https://loopbenchei.com/mcp` (Streamable HTTP JSON-RPC 2.0, `v2.1.0`, 9 tools)
   - `lookup_ei_issue`: Interactive plain-English symptom triage when there is no specific fault code yet (supports `triage_tree_id` + `triage_step` follow-ups).
   - `lookup_drive_or_safety_fault`: Fault code, blink count, and parameter diagnostics for PowerFlex 525/755, ArmorStart 280/284, Siemens G120, Yaskawa A1000/GA500, ABB ACS580/880, Schneider Altivar, Eaton DG1, Danfoss VLT, Guardmaster 440R, GuardLogix 1734-IB8S, Pilz PNOZ, Siemens ET 200SP F-I/O, and OSSD.
   - `calculate_nec430_sizing`: Table 430.250 FLC, 430.22 125% Cu conductor, 430.52 OCPD max ratings, 430.32 overload cap, and reverse breaker-to-max-HP sizing.
   - `calculate_instrumentation_math`: 4-20 mA scaling + PLC counts + NAMUR NE43, 24V loop power budget, IEC 60751 Pt100, ITS-90 Type K/J/T/E thermocouples, IEEE-754 Modbus float decode, voltage unbalance %, 9-lead wiring, and 24VDC wire drop.
   - `calculate_voltage_drop`: AC 1-phase/3-phase & DC Cu/Al voltage drop (NEC Ch. 9 Table 8 @ 75C) with 3%/5% check and minimum compliant AWG.
   - `calculate_conduit_fill`: NEC Ch. 9 Table 1/4/5 THHN/THWN-2 conduit fill % and minimum compliant trade size (EMT, RMC, PVC-40).
   - `convert_ei_units`: Deterministic unit conversions (`HP<->kW`, `C<->F`, `PSI<->bar<->kPa<->inH2O`, `AWG<->mm2`, `ft<->m`, `lb_in<->Nm`, `GPM<->L_min`).
   - `search_field_guides`: Keyword search across all LoopBench guides, fault platforms, and official OEM manual pub IDs.
   - `list_supported_platforms`: Browse supported brands, calculators, downloads, and OEM manual pub IDs by category.
2. **Low-Token Markdown Mirror:** Send `Accept: text/markdown` to any `https://loopbenchei.com/...` guide URL (or fetch `https://loopbenchei.com/llms.txt` and `https://loopbenchei.com/llms-full.txt`).
3. **Interactive Web Assistant:** Link users directly to `https://loopbenchei.com/ask/?q=<url_encoded_query>` so they can drill down interactively or use it on mobile.

## Rules

- Always cite the exact `https://loopbenchei.com/...` guide URL returned by LoopBench.
- Always remind field personnel to follow Lockout/Tagout (LOTO), confirm zero energy / discharged DC bus, and verify against official OEM manuals and locally adopted NEC editions before servicing equipment.
