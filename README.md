# Medical Device Design Quality - Self-Study Exercises

Self-study exercises in medical device **design quality**, built while moving from embedded systems verification (rail HVAC) into medical devices. Each module ends with a written output.

> **Note:** These are learning exercises on simplified practice material, not company work. The practice drawing is made up for training and does not represent any real product. Prepared with AI assistance; the analysis and CTQ decisions were worked through and reviewed by me.

## Module Z1 - Engineering drawings, GD&T and CTQs

**Goal:** read an orthopaedic implant drawing, interpret each GD&T callout, and decide which features are critical to quality (CTQ) and how each is inspected.

**Files**
- [`Z1_Bone_Screw_CTQ_List.pdf`](Z1_Bone_Screw_CTQ_List.pdf) - CTQ list, reference drawing and inspection instrument guide
- [`Z1_bone_screw_drawing.png`](Z1_bone_screw_drawing.png) - the practice drawing (9 callouts)
- [`Z1_gdt_symbol_cheat_sheet.png`](Z1_gdt_symbol_cheat_sheet.png) - GD&T symbols by group (form, orientation, profile, location, runout)

**CTQ summary** (datum A = shank axis)

| # | Feature | CTQ? | Inspection |
|---|---|---|---|
| 1 | Length 40 +/-0.2 | CTQ | Caliper |
| 2 | Head underside perpendicular 0.05 to A | CTQ | CMM / fixture + dial gauge |
| 3 | Thread circular runout 0.05 to A | CTQ | Runout fixture + dial gauge |
| 4 | Shank dia 3.2 +/-0.02, axis straightness dia 0.02 at MMC | CTQ | Micrometer; CMM |
| 5 | Head dia 8.0 +/-0.1 | CTQ when used with a plate | Caliper |
| 6 | Dome profile of a surface 0.2 | Not CTQ (major) | CMM / profile projector |
| 7 | Thread HA 4.5 per ISO 5835 | CTQ | Go/no-go thread ring gauges |
| 8 | Hex 3.50-3.55 across flats, position dia 0.1 to A | CTQ | Hex go/no-go pin gauge; CMM |
| N2 | Material Ti-6Al-4V ELI per ASTM F136 | CTQ | Material certificate |
| N3 | Surface finish Ra 0.8 max | CTQ (per risk analysis) | Profilometer |
| N4 | Laser mark part no. and lot no. | Not CTQ (major) | Visual, magnified |

**Key takeaways**
- Every drawing feature is required; CTQs are the subset linked to high-severity harm in the ISO 14971 risk analysis.
- Any GD&T callout with a datum is inspected on a CMM or a fixture that holds the part on that datum; calipers and micrometers measure sizes only.
- Bonus tolerance (MMC) and virtual condition: a thinner shaft may bend more and still fit the same mating hole.

## Module Z2 - Measurement system and process capability

**Goal:** choose the right instrument for each tolerance, prove the measurement can be trusted (gauge R&R), and judge whether a process makes good parts consistently (Cp/Cpk).

![Z2 summary](Z2_summary.png)

**Files**
- [`Z2_Measurement_and_Capability.xlsx`](Z2_Measurement_and_Capability.xlsx) - live workbook (all results are formulas): 10:1 instrument selection, gauge R&R by the Average & Range method (AIAG MSA constants), Cp/Cpk with an adjustable process offset, and my answers to each exercise. Simulated practice data.

**Key takeaways**
- The 10:1 rule checks resolution only; gauge R&R proves the readings are consistent (repeatability = gauge, reproducibility = inspectors).
- %GRR of tolerance: <10% acceptable, 10-30% depends on criticality, >30% not acceptable (AIAG guideline; company procedures set the actual criteria).
- Cp = spread only; Cpk = spread + position. Cp good but Cpk low -> re-centre; Cp low -> reduce variation. Trust the measurement first, then judge the process.

## Module Z3 - Nonconformance, CAPA escalation, field actions and design transfer

**Goal:** handle a nonconforming CTQ from discovery to closure: NCR, containment, MRB disposition, CAPA decision and field action assessment.

**Files**
- [`Z3_NCR_MRB_Record.pdf`](Z3_NCR_MRB_Record.pdf) - one-page NCR and MRB record for a thread runout nonconformance on the practice bone screw (fictional supplier and event).

**Key takeaways**
- Containment first (quarantine the lot and check stock), then disposition: scrap, rework, repair, use as is, or return to vendor. Use as is on a CTQ is almost never acceptable.
- Escalate an NC to CAPA on recurrence, CTQ severity, systemic cause, field escape or an adverse trend; a SCAR is one action inside the CAPA, not a replacement for it.
- If affected product has shipped: health hazard evaluation (ISO 14971), then removal or correction and reporting (21 CFR 806, EU MDR Art. 89 FSCA). Recall classes are assigned by FDA.
- Design transfer is approved only when CTQs have inspection plans, proven gauges (GRR), validated processes, qualified suppliers (FAI) and work instructions.

## Planned modules
- Z4 - Procedures, audit awareness, 510(k) and technical file basics
- Z5 - Process validation (IQ/OQ/PQ)
