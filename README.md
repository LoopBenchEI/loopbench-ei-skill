# LoopBench E&I - Agent Skill & Remote MCP Server

Free, zero-auth, deterministic industrial Electrical & Instrumentation (E&I) calculations, NEC sizing, and fault diagnostics for field technicians, panel builders, and AI assistants.

- **Website & Interactive Assistant:** https://loopbenchei.com/ask/
- **Remote MCP Endpoint (Streamable HTTP, Zero Auth):** `https://loopbenchei.com/mcp`
- **Official MCP Registry ID:** `com.loopbenchei/field-reference` (`v2.1.0`)
- **Glama Connector (TDQS A · 4.7/5.0):** https://glama.ai/mcp/connectors/com.loopbenchei/field-reference
- **Free Offline Field Hub ZIP (HTML + 4 PDFs):** https://loopbenchei.com/downloads/LoopBench_EI_Field_Hub.zip
- **Machine-Readable Docs:** `https://loopbenchei.com/llms.txt` and `https://loopbenchei.com/llms-full.txt`
- **Markdown Negotiation:** Any guide URL returns clean Markdown when requested with `Accept: text/markdown`

## Install the Skill (`skills.sh`)

```bash
npx skills add LoopBenchEI/loopbench-ei-skill
```

The agent skill definition lives at [`skills/loopbench-ei/SKILL.md`](skills/loopbench-ei/SKILL.md).

## MCP Tools (`https://loopbenchei.com/mcp`, `v2.1.0`)

| Tool | Purpose |
| --- | --- |
| `lookup_ei_issue` | Interactive plain-English symptom triage when no specific fault code is known (returns `triage_tree_id` / `triage_step` follow-ups) |
| `lookup_drive_or_safety_fault` | Verified fault codes, blink counts, and parameter checks across 9 VFD/starter brands + Guardmaster 440R, GuardLogix 1734-IB8S, Pilz PNOZ, ET 200SP F-I/O, and OSSD |
| `calculate_nec430_sizing` | NEC Table 430.250 FLC, 430.22 125% Cu conductor sizing, 430.52 OCPD max ratings, 430.32 overload cap, and reverse breaker-to-HP lookup |
| `calculate_instrumentation_math` | 4-20 mA scaling + PLC counts + NAMUR NE43, 24V loop power budget, Pt100 RTD, ITS-90 Type K/J/T/E thermocouples, IEEE-754 Modbus float decoding, voltage unbalance %, 9-lead wiring, and 24VDC drop |
| `calculate_voltage_drop` | AC 1-phase / 3-phase & DC Cu/Al conductor voltage drop (NEC Ch. 9 Table 8 @ 75C) with 3%/5% check and smallest compliant AWG |
| `calculate_conduit_fill` | NEC Ch. 9 Table 1/4/5 THHN/THWN-2 conduit fill % and minimum compliant trade size for EMT, RMC, and PVC-40 |
| `convert_ei_units` | Industrial unit conversions: HP<->kW, C<->F, PSI<->bar<->kPa<->inH2O, AWG<->mm2, ft<->m, lb_in<->Nm, and GPM<->L_min |
| `search_field_guides` | Keyword search across all LoopBench guides, fault platforms, and official OEM manual pub IDs |
| `list_supported_platforms` | Browse catalog of supported VFD/starter/safety brands, calculators, downloads, and OEM manual pub IDs |

> **Safety Notice:** Reference data only. Always apply Lockout/Tagout (LOTO), verify zero energy and discharged DC bus capacitors, and confirm against official OEM manuals and the locally adopted NEC before servicing equipment.
