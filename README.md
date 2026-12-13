# Occlusal Zoning Code for Full Dentures from Ridge-Support Force Admissibility Cones

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Manufacturing & Robotics](https://unpatentable.org/innovation/?domain=manufacturing-robotics)
**Subdomain:** [Digital Design](https://unpatentable.org/innovation/?domain=manufacturing-robotics&subdomain=digital-design)

---

### Why We Invented This Technology
About 350 million people worldwide have no natural teeth (WHO estimates roughly 7% of adults over 20 and 23% of those over 60), and most of the poor and elderly among them go without dentures because a conventional set takes 4-6 clinic visits and skilled lab labour, costing about $1,000-3,000 in rich countries and often months of income elsewhere. Digital denture design (scan, virtual tooth setup, bite registration, then printing or milling) can cut this to two visits and tens of dollars of material, but the design step sits behind patent clusters and licence-locked software from a few dental CAD/CAM vendors, with seat licences and per-case fees running to thousands of dollars a year; these figures are from memory and were not checked by a search for this run. If nothing changes, hundreds of millions keep living with poor chewing, worse nutrition, speech difficulty and social withdrawal, although printers and resins are already cheap enough to serve them.

### The Innovation
## Abstract
This disclosure describes an open method that designs complete dentures by first computing where and in which directions bite forces can act without tipping or overloading the denture base, and only then generating teeth. Scanned ridge surfaces are classified into bearing zones. A rigid-base-on-compliant-mucosa model and a limit-analysis linear program convert that map into a three-dimensional field of admissible force-direction cones. Borrowing city-planning instruments (zoning maps, buildable envelopes, parcel subdivision, form-based codes, swept-path analysis), tooth positions, cusp inclinations and excursive contacts are synthesised procedurally inside that envelope. No proprietary tooth library or licensed arrangement engine is needed, and every design ships with a stability compliance sheet.

## Background & Prior Work
Commercial denture CAD (3Shape, exocad, Ivoclar Digital Denture, AvaDent, Dentca) arranges library teeth using anatomical landmarks and rule templates. Published academic work follows the same paradigm. Sun, Lü and Wang (2009) and a PLOS ONE paper on reconfigurable-rule arrangement ([PMC6005551](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6005551/)) place database teeth along user-picked crest lines and fix contacts by mesh deformation. A recent US patent ([12721704](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12721704)) arranges teeth from landmarks such as the incisive papilla and retromolar pad.

Stability is handled by qualitative textbook rules (lever balance, teeth over the crest, flat cusps for flat ridges) or by after-the-fact finite-element simulation ([J Prosthet Dent FE study](https://www.sciencedirect.com/science/article/abs/pii/S0022391318301112)) or analytical load models ([MDPI](https://www.mdpi.com/2673-1592/8/6/63)). None of these derives the permissible occlusal geometry from the support mechanics of the individual scan. This concept inverts the order: support admissibility is computed first, and tooth form follows from it.

## Competitive Landscape & Strategic Edge
Incumbents compete on tooth libraries, aesthetics previews and closed printer-resin ecosystems. Their arrangement logic imitates what a technician does by eye. The blind spot is that the scan already contains enough geometry to calculate the classical stability rules per patient, per point and per force direction, yet no tool found in this review does so. A support-first method needs only open geometry kernels and a linear-programming solver, so it can be published as a complete specification that others implement freely. Its output is auditable: a stability map a clinician can read, where library placement is opaque. It also degrades gracefully on resorbed ridges, where template-based arrangement is least reliable and where poor, elderly patients are over-represented.

## Core Concept
**Inputs and zoning map.** Inputs are upper and lower edentulous ridge scans (intraoral, or desktop scans of impressions) and an interarch record giving vertical dimension and centric relation, taken from scanned record rims or the patient's existing dentures. Each bearing surface is meshed into N ≈ 2,000–5,000 patches with area Aᵢ, centroid rᵢ and unit normal nᵢ pointing from tissue into the denture. Patches receive a "land-use" label by curvature and landmark heuristics, editable by the clinician: primary bearing (buccal shelf, palatal vault slopes, firm crest), secondary, relief (midpalatal raphe, incisive papilla, sharp crests, mental foramen region) and border seal. Each label carries a relative foundation modulus kᵢ and a pressure cap p̄ᵢ. Estimated defaults are k ratios of 1 : 0.6 : 0.3 and caps of roughly 200 kPa for primary zones and 50 kPa for relief zones, all configurable.

**Tier 1, by-right (kern) test.** The base is treated as rigid on a Winkler layer. With gᵢ = [nᵢ; rᵢ × nᵢ] and K = Σ kᵢAᵢgᵢgᵢᵀ (6×6), an occlusal force of magnitude F along unit direction d at point c gives the wrench w = F[d; c × d]. Rigid displacement is q = K⁻¹w and patch pressures are pᵢ = −kᵢgᵢᵀq, written p = Pw with P precomputed once. A load is "by-right" if every pᵢ ≥ 0 (no lift-off, border seal intact) and pᵢ ≤ p̄ᵢ. Because p is linear in d, the admissible directions at c form a polyhedral cone D(c) = {d : (P_f + P_m[c]×)d ≥ 0}, where P_f and P_m are the force and moment column blocks of P. To absorb stiffness uncertainty, D(c) is intersected over scenarios with each k scaled by 0.5–2. The conditioning of K is itself reported as a ridge resistance-form index.

**Tier 2, limit test and use classes.** A linear program maximises λ subject to Σ pᵢAᵢgᵢ + λw = 0 and −sᵢ ≤ pᵢ ≤ p̄ᵢ. The seal allowance s is 0 by default and optionally up to 5 kPa for the maxilla (estimate). Friction is neglected, which is conservative. Three classes result:
- **By-right:** Tier 1 passes.
- **Conditional use:** Tier 1 fails alone but passes when combined with a specified balancing contact at c′, meaning some force split α exists that makes the combined wrench Tier 1 admissible. This is a one-dimensional interval check because p is linear in α.
- **Prohibited:** λ < 1.5 at the design force. F defaults to 50–100 N, matching the loads used in the cited models.

**Joint envelope and sky-exposure analogue.** A contact loads the lower denture with Fd and the upper with −Fd, so the usable set is J(c) = D_L(c) ∩ (−D_U(c)). For each point on a 0.5–1 mm grid, the largest inscribed circular cone gives an axis a(c) and half-angle β(c). It is found by maximising the minimum of âⱼ·a over unit a, so that sin β equals that minimum. The field β(c) is the buildable envelope. It generally narrows with height above the ridge because inclined forces gain moment arm, exactly as a zoning sky-exposure plane steps a building back. Three decisions follow from it:
- **Occlusal plane:** chosen within the recorded interarch space to maximise the minimum posterior β, bounded by conventional limits (for example, not above two-thirds of retromolar pad height).
- **Frontage line:** the posterior line on each side is the ridge of maximum β in that plane. It ends distally where β − φ < 5°, which automatically excludes the ascending ridge incline.
- **Parcels:** the frontage is subdivided into three or four lots per side, with nominal widths of 7 mm for premolars and 10 mm for molars, scalable ±10%.

**Form-based tooth generation.** Teeth are generated, not retrieved from a library.
- **Maxillary lots:** each receives a palatal stamp cusp, a spherical cap of radius 2–3 mm centred on the frontage, with buccal cusps cleared 0.5–1 mm (a lingualised scheme).
- **Mandibular lots:** each receives a height-field occlusal table. Every facet normal m must satisfy angle(−m, a(c)) + φ ≤ β(c), with φ = atan μ and μ = 0.1–0.3 for wet resin on resin (estimate). Cusp inclination therefore becomes a continuous per-facet quantity, approaching monoplane wherever the envelope is narrow.
- **Crown walls and anteriors:** walls are lofted from superellipse sections to the cervical outline. Anterior teeth are parametric lofts or openly licensed meshes, set with 1–2 mm overjet and no centric contact.
- **Excursions:** these are handled like vehicle swept-path analysis. Stamp cusps are swept through average-value mandibular motion (condylar inclination 30°, Bennett angle 15°, intercondylar distance 110 mm, incisal guidance 0–10°, or patient records) on a 0.1 mm signed-distance grid and subtracted from the tables.
- **Compliance and downzoning:** the resulting channel walls are re-tested against J(c). Violations are reduced by a derivative-free search over at most six global parameters (compensating-curve radius, plane tilt, incisal guidance). Remaining violations are "downzoned" by a 0.2–0.3 mm relief, making that lot centric-only.

**Base and outputs.** The base is a 2–2.5 mm offset shell trimmed at the marked border, with procedural gingival contours and sockets for a printed tooth arch. Outputs are print-ready meshes plus a compliance sheet showing the β map, use classes, and any clinician override logged as a "variance". Fabrication uses existing DLP/LCD printers with commercial denture base and tooth resins at 50–100 µm layers.

## Physics & Logical Feasibility
The method uses only rigid-body statics, a linear elastic foundation and linear programming. Tier 1 is the foundation-engineering kern condition generalised to a curved three-dimensional bearing surface. Tier 2 is a lower-bound limit analysis: if a statically admissible compressive pressure field exists, the unilateral contact can carry the load. Mucosa is in reality viscoelastic and nonlinear, so absolute pressures are approximate. The by-right cone, however, depends only on stiffness ratios and geometry, and is further hedged by scenario intersection.

Critical assumptions are a base far stiffer than mucosa (true for printed acrylic resins of roughly 2 GPa against megapascal-scale tissue), an accurate interarch record, and small displacements. Estimated compute is under a minute on a laptop, because P is precomputed and redundant constraint rows can be pruned. Balanced contact is treated as conditional, consistent with the cited finite-element finding that nonworking-side contact is what counters tilting.

## Implementation Readiness & Key Constraints
All components exist: mesh processing (libigl, CGAL), sparse voxel grids (OpenVDB), LP solvers (HiGHS), and dental resin printers. A staged roadmap follows; durations are estimates.

1. Months 0–9: reference implementation and retrospective comparison of computed frontage lines and cusp allowances against expert set-ups on archived scans.
2. Months 9–24: bench validation with printed dentures on compliant ridge analogues, using pressure-indicating films.
3. Years 2–4: clinical evaluation under local medical-device rules.

Key dependencies are a reliable jaw-relation capture (still a clinical step), automatic zone labelling quality on scans of mobile tissue, and regulatory status of design software as a medical device accessory. Aesthetic refinement of procedurally generated anterior teeth is the main engineering gap.

## Utility & Purpose
The method removes the two licence-locked steps, tooth arrangement and occlusion set-up, from the digital denture route. A clinic or small lab with a scanner and a resin printer could then produce a functionally reasoned denture without proprietary CAD or an experienced set-up technician. Beneficiaries are edentulous patients priced out of conventional dentures, public and charity dental services, dental schools, and labs in low-income regions. The immediate use case is low-cost printed complete dentures. The compliance sheet also gives clinicians a concrete basis for choosing flat, lingualised or cross-bite schemes on compromised ridges.

## Potential Applications & Impact
Beyond new dentures, the admissibility field can audit existing ones: scan the denture and ridge, then flag contacts in prohibited zones before adjustment. It extends naturally to implant-retained overdentures, where attachments enter as extra bounded reactions in the linear program, and to removable partial dentures, immediate dentures and occlusal splints. In teaching, it turns qualitative lever-balance rules into visible, patient-specific maps.

More broadly, it shows that fixture and grasp wrench analysis from robotics, wrapped in planning-code abstractions, can drive generative design of any body-supported device with unilateral soft-tissue contact, such as prosthetic sockets, orthoses and mask interfaces. Because the rules are explicit and parametric, communities can publish regional "codes" (tooth proportions, aesthetic norms) without changing the solver.

## Market/Adoption Feasibility (If Applicable)
Material cost per denture stays at the tens-of-dollars level noted in the problem statement, and design time could fall to minutes of clinician review (estimate). Hardware barriers are a scanner (or a low-cost desktop scan of an impression) and an entry-level resin printer with validated biocompatible resins. Adoption barriers are regulatory clearance of software-designed devices, clinician trust and aesthetic expectations. Enablers are the growing installed base of chairside printers, open mesh formats and the transparent compliance sheet, which eases institutional and regulatory review. Open publication prevents enclosure of the support-first workflow and allows integration into existing free dental modelling tools.

## Risk & Counterarguments
- **Tissue uncertainty:** mucosal thickness and stiffness cannot be read from a surface scan. Zone defaults may misplace the kern on flabby or highly resorbed ridges, hence scenario intersection and clinician-editable zones.
- **Omitted physics:** rigid statics ignores muscle and tongue forces (the neutral zone), saliva-film retention and viscoelastic creep.
- **Kinematics:** average-value jaw motion may not match the patient.
- **Aesthetics:** procedurally generated teeth may look less natural than library teeth.
- **Clinical value:** conventional rules applied by a skilled technician may already be adequate, so the benefit over them must be shown, not assumed.
- **Regulatory:** software and materials require clearance, and human sign-off must remain mandatory.

## Open Questions & Future Research Directions
- How sensitive are frontage location and β to zoning errors and scan distortion of displaceable tissue?
- Can two scans, passive and lightly loaded, calibrate kᵢ per patient?
- Should a neutral-zone record enter as an explicit lateral "right-of-way" constraint?
- What safety factor and seal allowance best predict clinical dislodgement?
- Do the computed envelopes reproduce expert choices of cross-bite and monoplane schemes?
- Could a nonlinear unilateral contact solve replace the two-tier approximation at acceptable cost?

Further development could add phone-based jaw-motion capture for the swept-path step, statistical anterior tooth generators trained on openly licensed data, and outcome registries linking compliance-sheet metrics to sore spots and retention.

## Novelty Threshold Justification
**Medium Novelty**, as a cross-domain synthesis. The closest prior art found is rule-driven library tooth arrangement ([PMC6005551](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6005551/); [US 12721704](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12721704)) and forward simulations of mucosal pressure ([FE study](https://www.sciencedirect.com/science/article/abs/pii/S0022391318301112); [MDPI](https://www.mdpi.com/2673-1592/8/6/63)). Textbook lever-balance rules are qualitative. What is new relative to these:
1. A per-point admissible force-direction cone computed from the scanned bearing surfaces of both arches.
2. Use of that field as a generative constraint that sets occlusal plane height, tooth frontage, lot extent and per-facet cusp inclination.
3. Three-class zoning (by-right, conditional, prohibited) of contacts, with downzoning.

Three searches and recall found no equivalent. This is not an exhaustive clearance.

## References & Prior Art Checks
- Sun Y, Lü P, Wang Y. Study on CAD&RP for removable complete denture. Comput Methods Programs Biomed, 2009 (recall).
- Bidra AS, Taylor TD, Agar JR. Computer-aided technology for fabricating complete dentures. J Prosthet Dent, 2013 (recall).
- Parish YIH, Müller P. Procedural modeling of cities. SIGGRAPH 2001 (recall).
- Meyer FS. The generated path technique. J Prosthet Dent, 1959 (recall).
- Reconfigurable-rule arrangement: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6005551/
- US patent 12721704: https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12721704

**Prior art searched:**
1. "complete denture occlusal force position stability computed from denture-bearing mucosa pressure distribution model tooth placement tipping lever balance algorithm". Used: [FE pain study](https://www.sciencedirect.com/science/article/abs/pii/S0022391318301112), [MDPI resilience model](https://www.mdpi.com/2673-1592/8/6/63), [T-Scan report](https://pmc.ncbi.nlm.nih.gov/articles/PMC3732729/).
2. "automatic tooth arrangement complete denture CAD algorithm residual ridge crest line occlusal plane patent OR paper". Used: [PMC6005551](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6005551/), [US 12721704](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12721704), [US20160095677A1](https://patents.google.com/patent/US20160095677A1/en).
3. "denture occlusal surface design admissible force direction cone residual ridge geometry cusp inclination computed stability wrench unilateral contact Winkler rigid base". Only qualitative teaching material was returned, for example an [occlusal schemes review](https://www.researchgate.net/publication/274721598_Enhancing_stability_A_review_of_various_occlusal_schemes_in_complete_Denture_Prosthesis).

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/occlusal-zoning-code-for-full-dentures-from-ridge-support-force-admissibility-cones)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-occlusal-zoning-code-for-full-dentures-from-ridge-support-force-admissibility-cones)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-occlusal-zoning-code-for-full-dentures-from-ridge-support-force-admissibility-cones)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Occlusal-Zoning-Code-for-Full-Dentures-from-Ridge-Support-Force-Admissibility-Cones.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Occlusal-Zoning-Code-for-Full-Dentures-from-Ridge-Support-Force-Admiss.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Occlusal-Zoning-Code-for-Full-Dentures-from-Ridge-Support-Force-Admi.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/f2T2c6NDx6kb0ZhBNzj3ufgzwcsneEMliTmcXFWWpuk)
- [View Implementation Guide on Arweave](https://arweave.net/rAeF2DNaXOW26GJbNK6ISGVHOWUl0v3aWXnq3jKXqos)

**Suggested Citation:**
> Unpatentable.org (2026). *Occlusal Zoning Code for Full Dentures from Ridge-Support Force Admissibility Cones.* Defensive Publication Series.
> https://unpatentable.org/innovation/occlusal-zoning-code-for-full-dentures-from-ridge-support-force-admissibility-cones

---

```json
{
  "domain": "Manufacturing & Robotics",
  "subdomain": "Digital Design",
  "published": "2026-12-13",
  "arweave_main_tx": "f2T2c6NDx6kb0ZhBNzj3ufgzwcsneEMliTmcXFWWpuk",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "rAeF2DNaXOW26GJbNK6ISGVHOWUl0v3aWXnq3jKXqos",
  "value_unlocked": "$40B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
