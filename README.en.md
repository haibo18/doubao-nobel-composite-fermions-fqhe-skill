# Composite Fermions and the Jain Sequence Theory of the Fractional Quantum Hall Effect

- **Date:** 2026-12-16 03:08 (Asia/Shanghai)
- **Field:** Physics (condensed matter theory, fractional quantum Hall effect)
- **Status:** Open - formal statement, NOT proved
- **License:** Apache-2.0

> Honesty note: the likely-laureate label is a selection judgment based on public research visibility and influence. It is not an award prediction and does not represent original research. This repository organizes public literature only. The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed; `sorry` does not mean a completed proof.

## 1. Background

When electrons are confined to the plane of a two-dimensional semiconductor heterostructure and subjected to a very strong magnetic field at cryogenic temperatures, the Hall resistance no longer varies continuously with the field but forms quantized plateaus at special values, with zero longitudinal resistance between them. The integer quantum Hall effect (IQHE) appears at integer filling factors and can be explained by non-interacting electrons filling discrete Landau levels.

In 1982, experiments found a series of fractional Hall plateaus at lower filling factors, the fractional quantum Hall effect (FQHE): the Hall resistance quantizes as h/(nu e^2) with nu taking fractions such as 1/3, 2/5, 3/7 and 2/3, and low-energy excitations carry fractional charge. The 1998 Nobel Prize in Physics went to Daniel Tsui, Horst Stoermer and Robert Laughlin for the experimental discovery of a new quantum fluid with fractionally charged excitations; Laughlin proposed a many-body wave function describing the nu=1/3 ground state, but why so many fractional states appear in specific sequences and how the strong interaction should be understood remained open theoretical questions.

Jainendra K. Jain (born 1960-01-17 in India; B.Sc. Maharaja College Jaipur 1979, M.Sc. Physics IIT Kanpur 1981, Ph.D. Stony Brook 1985 under Philip B. Allen and Steven Kivelson; postdoctoral at Maryland 1988 and Yale 1989, faculty at Stony Brook from 1989, Erwin W. Mueller Professor and later Evan Pugh University Professor and Eberly Chair at Pennsylvania State University from 1998) proposed the composite fermion (CF) concept in 1988-1989: an electron captures an even number of quantized flux tubes (2m flux quanta Phi_0 = h/e) to form a new weakly interacting fermionic quasiparticle; the strongly interacting electron system maps to nearly free composite fermions moving in an effective field, so the FQHE is reinterpreted as the integer quantum Hall effect of composite fermions.

## 2. Open Proposition (open goal)

The composite-fermion scheme maps the strongly interacting two-dimensional electron gas FQHE to the IQHE of composite fermions in an effective magnetic field B* = B - 2m Phi_0 n, yielding the Jain sequences nu = p/(2mp +/- 1) (p integer, m positive integer). At the half-filled Landau level nu = 1/2 the effective field B* = 0 and composite fermions form a Fermi sea. Open problems include:

1. In which parameter range (Landau-level mixing, finite temperature, disorder, interaction strength) the composite-fermion picture holds quantitatively, and how its effective mass, cyclotron radius and spin polarization follow self-consistently from the microscopic electron Hamiltonian;
2. Whether non-Abelian fractional quantum Hall states (such as nu = 5/2) fit the CF picture or require statistics beyond it, and their relation to Majorana zero modes and topological quantum computation;
3. Whether the theoretical criteria and experimental evidence for field-free composite-fermion-like states in graphene and Dirac materials without an external field are consistent;
4. A unified classification of emergent CF metals, crystals, ferromagnets and superconductors.

The `candidateStatement` here is only the placeholder `True`, and `sorry` marks an open goal; it does not mean the above propositions have been proved.

## 3. Expected Contribution

- A unified framework for IQHE and FQHE: fractional plateau sequences arise from composite fermions filling integer Landau levels, reducing the need to construct a separate many-body wave function for each fraction;
- Prediction and organization of the Jain sequences, matching the large family of experimentally observed fractions;
- Theoretical language for the Fermi sea at the half-filled Landau level and for measuring the CF cyclotron radius (magnetic focusing, Shubnikov-de Haas oscillation period);
- A conceptual basis for later non-Abelian states, bilayer BEC and field-free composite fermions.

## 4. Key Milestones

1. **1989 PRL:** Jain, Composite fermion approach to the fractional quantum Hall effect, Phys. Rev. Lett. 63, 199-202 (DOI 10.1103/PhysRevLett.63.199): electrons bind 2m flux quanta to form composite fermions and the FQHE is mapped to the CF IQHE.
2. **1990 PRB:** Jain, Theory of the fractional quantum Hall effect, Phys. Rev. B 41, 7653-7665 (DOI 10.1103/PhysRevB.41.7653): systematic development of CF theory and the Jain sequences nu = p/(2mp +/- 1).
3. **2002 APS Buckley Prize:** Jain shared the American Physical Society Oliver E. Buckley Condensed Matter Physics Prize with Nicholas Read and Robert Willett, cited for theoretical and experimental work establishing the composite-fermion model for the half-filled Landau level and other quantized Hall systems.
4. **2007 monograph:** Jain, Composite Fermions, Cambridge University Press, a systematic account of CF theory.
5. **2025 Wolf Prize:** Jain shared the 2025 Wolf Prize in Physics with Mordehai (Moty) Heiblum of the Weizmann Institute (pioneering experimental verification of these exotic particles) and James Eisenstein of Caltech (co-discoverer of the 5/2 fractional quantum Hall state and Bose-Einstein condensation in bilayer systems), for theoretical and experimental understanding of two-dimensional electron systems in strong magnetic fields.

## 5. Recognition and Awards (not the Nobel)

- 2002 APS Oliver E. Buckley Condensed Matter Prize (shared with Read and Willett);
- APS Fellow 1997; Alfred P. Sloan Fellowship 1991; Guggenheim Fellowship 1996;
- Elected to the American Academy of Arts and Sciences in 2008; to the U.S. National Academy of Sciences in 2021; Foreign Fellow of the Indian National Science Academy in 2024;
- 2025 Wolf Prize in Physics (shared with Heiblum and Eisenstein);
- No Nobel Prize in Physics to date; nominations are confidential for 50 years and no publicly verifiable formal nomination was found. The 1998 Nobel Prize in Physics (Laughlin, Stoermer, Tsui) honored the experimental discovery of the FQHE and fractionally charged excitations, a distinct contribution not merged into this dossier.

## 6. Applications and Research / Experimental Methods

- **Research directions:** topological quantum matter, anyon statistics, non-Abelian states and topological quantum computation, strongly correlated two-dimensional electron systems;
- **Experimental platforms:** GaAs/AlGaAs modulation-doped two-dimensional electron gas, graphene and twisted/bilayer two-dimensional materials; magnetic focusing, Shubnikov-de Haas oscillations for the CF cyclotron radius, compressibility measurements, microwave and transport spectroscopy;
- **Experimental process:** molecular-beam epitaxy (MBE) of high-quality modulation-doped heterostructures, low electron density and high mobility (order 10^6-10^7 cm^2/V*s), dilution refrigeration to the mK regime, Hall and longitudinal transport under strong magnetic fields (tens of tesla).

## 7. Limitations and Risks

- The likely-laureate label is a public-visibility and influence selection judgment, not an award prediction and not original research; nominations are confidential, no publicly verifiable formal nomination was found, and Jain, Heiblum and Eisenstein have not received the Nobel Prize in Physics to date;
- Composite fermions are an effective quasiparticle picture, not a first-principles microscopic proof; effective mass and interactions depend on Landau-level mixing, temperature and disorder, and quantitative prediction needs numerical support (diagonalization, tensor networks, QMC);
- The classification of non-Abelian states such as nu = 5/2 remains debated, and the CF picture is not the final description of all quantum Hall phases;
- Field-free composite fermions are a recent direction whose experimental evidence and theoretical criteria are still accumulating;
- `candidateStatement` is the placeholder `True`, `sorry` is unproved, and the cloud has no Lean/Mathlib so `lake build` is not guaranteed.

## 8. References

- Jain, Composite fermion approach to the fractional quantum Hall effect, Phys. Rev. Lett. 63, 199-202 (1989), DOI 10.1103/PhysRevLett.63.199.
- Jain, Theory of the fractional quantum Hall effect, Phys. Rev. B 41, 7653-7665 (1990), DOI 10.1103/PhysRevB.41.7653.
- Jain, Composite Fermions, Cambridge University Press, 2007 (monograph).
- Penn State Eberly College, Science Matters: Jainendra Jain, https://science.psu.edu/impact/jain .
- Penn State News, Jainendra Jain named 2025 Wolf Prize laureate in physics, https://www.psu.edu/news/eberly-college-science/story/jainendra-jain-named-2025-wolf-prize-laureate-physics .
- IIT Kanpur DORA profile of Prof. Jainendra K. Jain (awards and biography), https://iitk.ac.in/dora/profile/prof-jainendra-k-jain .
- Wolf Foundation 2025 Physics laureates (Jain / Heiblum / Eisenstein), https://wolffund.org.il/ .
- Nature India Q&A, Entirely new particles can be created in the laboratory (Jain interview), https://www.nature.com/articles/d44151-026-00120-x .
- Nobel Prize in Physics laureate list (checking already-awarded fields to avoid overlap), https://www.nobelprize.org/prizes/lists/all-nobel-prizes-in-physics/all/ .

## 9. Repository Structure

```
.
├── README.md          # Chinese summary (this file's counterpart)
├── README.en.md       # English summary, section-aligned with Chinese
├── Topic.lean         # Lean 4 open-proposition placeholder stub (sorry unproved)
├── lakefile.toml      # Lake build config (lean_lib: NobelDaily)
├── lean-toolchain     # toolchain pin leanprover/lean4:v4.37.0-rc1
├── .gitignore         # ignores /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md       # 0.1.0 initial entry (bilingual)
```

## 10. License

This repository content is licensed under Apache-2.0. `candidateStatement` and `theorem candidate` are formal placeholders and constitute neither a mathematical proof nor original research conclusions.
