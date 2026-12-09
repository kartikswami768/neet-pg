---
title: Purine Metabolism
subject: Biochemistry
chapter: 59
batch: 6
tags:
- purines
- lesch-nyhan
- gout
- scid
- hgprt
- allopurinol
- medical-notes
- neet-pg
- ini-cet
- biochemistry
aliases: []
---

# 59. Purine Metabolism

Purines (**Adenine and Guanine**) consist of a fused bicyclic pyrimidine-imidazole ring system. Purine nucleotides serve as essential building blocks for DNA and RNA, cellular energy carriers ($ATP, GTP$), coenzymes ($NAD^+, FAD, CoA$), and second messengers ($cAMP, cGMP$).

---

## 1. De Novo Purine Biosynthesis

De novo purine synthesis occurs predominantly in the **liver cytosol**. Unlike pyrimidine synthesis, **the purine ring is assembled directly step-by-step onto a pre-existing ribose-5-phosphate scaffold**.

```mermaid
flowchart TD
  A[Ribose-5-phosphate] -->|PRPP synthetase| B[PRPP]
  B --> E{{Glutamine-PRPP amidotransferase}}
  E --> C[5-phosphoribosylamine]
  P[High PRPP] -. activates .-> E
  G[IMP, AMP, GMP] -. feedback inhibit .-> E
  C --> D[IMP]
  D --> H[AMP branch]
  D --> I[GMP branch]
```

> [!question]- What exactly is PRPP, and where does it come from?
> - **PRPP = 5-phosphoribosyl-1-pyrophosphate.**
> - Ribose-5-phosphate comes from the **pentose phosphate pathway**.
> - **PRPP synthetase** uses ATP to add a pyrophosphate group at carbon 1 of ribose.
> - Structure: one phosphate at carbon 5 + a **pyrophosphate** (two linked phosphates) at carbon 1. There are three phosphate groups in total.
> - **No purine base is attached yet.** PRPP is an activated ribose scaffold.
> - The pyrophosphate at carbon 1 is the leaving group: it is displaced when a purine base is attached during salvage, or when glutamine supplies the first nitrogen during de novo synthesis.
> - PRPP is also used in pyrimidine synthesis; it is not exclusive to purines.

> [!question]- How is the purine ring actually built?
> 1. **PRPP + glutamine** → 5-phosphoribosylamine. This is the first committed and major regulatory/rate-limiting step; glutamine supplies **N9**.
> 2. **Glycine** is added, contributing C4, C5 and N7.
> 3. **N¹⁰-formyl-THF** contributes C8.
> 4. A second glutamine contributes N3. The **five-membered imidazole ring closes first**.
> 5. Bicarbonate/CO₂ contributes C6; aspartate contributes N1; another N¹⁰-formyl-THF contributes C2.
> 6. The **six-membered ring closes**, completing the purine ring and forming **IMP**.
>
> The ring is built directly on ribose; the five-membered ring forms before the six-membered ring.

### Origin of Ring Atoms in Purines

| Donor molecule | Chemical contribution | Purine ring atoms |
| :--- | :--- | :--- |
| **Glycine** | Entire molecule: 2 carbons + 1 nitrogen | **C4, C5, N7** |
| **N¹⁰-formyl-THF** | One-carbon units; used twice | **C2 and C8** |
| **Glutamine** | Side-chain amide nitrogen; used twice | **N3 and N9** |
| **Aspartate** | Amino nitrogen only | **N1** |
| **CO₂ / bicarbonate** | One carbon | **C6** |

> [!question]- How can I associate the atom origins instead of memorising nine unrelated positions?
> - **Glycine:** It is a tiny amino acid with 2 carbons and 1 nitrogen. The whole connected three-atom unit enters the ring as C4–C5–N7. C4 and C5 form the **shared edge of the fused rings**; N7 belongs to the five-membered ring.
> - **Folate:** N¹⁰-formyl-THF carries one carbon at a time. It donates two separate one-carbon units: C8 early and C2 later — one to each ring.
> - **Glutamine:** Its side-chain amide group donates nitrogen. It is used twice: N9 early (the nitrogen that attaches the purine to ribose) and N3 later.
> - **Aspartate:** For purines, only its amino nitrogen is retained — N1.
> - **CO₂:** Supplies the remaining carbon, C6.
> - **Useful comparison with pyrimidines:** Aspartate supplies N1 and glutamine supplies N3 in **both** pathways. In pyrimidine synthesis, however, aspartate also supplies C4, C5 and C6, while CO₂ supplies C2.

> [!question]- Why is purine synthesis different from pyrimidine synthesis?
> - **Purines:** Start with PRPP; construct the ring directly on its ribose scaffold.
> - **Pyrimidines:** Construct the ring first as orotate; attach it to PRPP later to form OMP.
> - Memory anchor: **purine = sugar first; pyrimidine = ring first.**

### Key Enzymatic Steps & Regulation

1. **PRPP Formation:** Ribose-5-phosphate (from the pentose phosphate pathway) is converted to PRPP by **PRPP synthetase**.
2. **First committed step:** **Glutamine-PRPP amidotransferase** replaces the pyrophosphate at carbon 1 of PRPP with the amide nitrogen of glutamine, forming 5-phosphoribosylamine.
   * *Inhibition:* Feedback-inhibited by **IMP, AMP and GMP**.
   * *Activation:* Activated by high concentrations of **PRPP**.
3. **Branch point at IMP:**
   * **IMP → AMP:** Requires **aspartate and GTP**. Adenylosuccinate synthetase forms adenylosuccinate; adenylosuccinate lyase then releases fumarate to form AMP.
   * **IMP → GMP:** IMP dehydrogenase first converts IMP to **XMP** (using NAD⁺); **GMP synthetase** then converts XMP to GMP using glutamine and ATP. **Mycophenolate mofetil inhibits IMP dehydrogenase.**
   * **Energy crossover:** AMP synthesis uses GTP; GMP synthesis uses ATP.

> [!question]- Why is IMP important, and which enzyme makes GMP?
> - **IMP (inosine monophosphate)** is the first complete purine nucleotide and the common starting point for both AMP and GMP.
> - Do not mix up the two GMP steps: **IMP dehydrogenase makes XMP; GMP synthetase makes GMP from XMP.**
> - AMP branch uses GTP; GMP branch uses ATP.

---

## 2. Purine Salvage Pathway

The salvage pathway recycles free purine bases released during nucleic-acid breakdown. It is especially important in the **brain**, which has limited capacity for de novo purine synthesis. Bone marrow also has a high nucleotide demand because its cells divide rapidly.

$$\text{Free purine base} + \text{PRPP} \rightarrow \text{Purine nucleotide} + PP_i$$

| Enzyme | Reaction catalyzed | Clinical significance |
| :--- | :--- | :--- |
| **HGPRT** (Hypoxanthine-Guanine Phosphoribosyltransferase) | Hypoxanthine + PRPP → **IMP** + PPᵢ; Guanine + PRPP → **GMP** + PPᵢ | Defect causes **Lesch-Nyhan syndrome** (severe deficiency) or **Kelley-Seegmiller syndrome** (partial deficiency) |
| **APRT** (Adenine Phosphoribosyltransferase) | Adenine + PRPP → **AMP** + PPᵢ | Defect causes **2,8-dihydroxyadenine (DHA) urolithiasis/crystal nephropathy** |

> [!question]- What is the difference between a purine base, nucleoside and nucleotide?
> - **Base:** The nitrogen-containing ring alone — adenine, guanine, hypoxanthine or xanthine.
> - **Nucleoside:** Base + ribose — adenosine, guanosine, inosine or xanthosine.
> - **Nucleotide:** Nucleoside + phosphate — AMP, GMP, IMP or XMP.
> - Therefore, **inosine = hypoxanthine + ribose**, while **IMP = inosine + phosphate**. Adenosine similarly consists of adenine + ribose.

> [!question]- Why does salvage release pyrophosphate?
> - The purine base replaces the **pyrophosphate at carbon 1** of PRPP.
> - The two linked phosphates leave together as PPᵢ; the phosphate at carbon 5 remains.
> - Thus, hypoxanthine + PRPP gives IMP + PPᵢ, and guanine + PRPP gives GMP + PPᵢ.

> [!question]- Does APRT deficiency cause a disease too?
> - Yes. When adenine cannot be salvaged to AMP, it is diverted into oxidation by xanthine oxidoreductase (via 8-hydroxyadenine), producing **2,8-dihydroxyadenine (DHA)**.
> - DHA is poorly soluble, so it forms urinary crystals and stones and can cause crystal-induced kidney injury.
> - **Allopurinol or febuxostat** reduces DHA production by inhibiting xanthine oxidoreductase.

---

## 3. Degradation of Purines to Uric Acid

Purine nucleotides are degraded to the end-product **uric acid** in humans. Humans lack functional uricase because of evolutionary gene inactivation, so uric acid cannot be converted into the more soluble allantoin.

### Adenine-derived pathway

$$\text{AMP} \xrightarrow{\text{5′-nucleotidase}} \text{Adenosine} \xrightarrow{\text{ADA}} \text{Inosine} \xrightarrow{\text{PNP}} \text{Hypoxanthine}$$

An alternative route is **AMP → IMP** (AMP deaminase), followed by **IMP → inosine** (5′-nucleotidase). Both routes reach inosine and then hypoxanthine.

### Guanine-derived pathway

$$\text{GMP} \xrightarrow{\text{5′-nucleotidase}} \text{Guanosine} \xrightarrow{\text{PNP}} \text{Guanine} \xrightarrow{\text{Guanine deaminase}} \text{Xanthine}$$

### Common final pathway

$$\text{Hypoxanthine} \xrightarrow{\text{Xanthine oxidase}} \text{Xanthine} \xrightarrow{\text{Xanthine oxidase}} \mathbf{\text{Uric acid}}$$

```mermaid
flowchart TD
  A[AMP] -->|5'-nucleotidase| B[Adenosine]
  B -->|Adenosine deaminase| C[Inosine]
  A -->|AMP deaminase| D[IMP]
  D -->|5'-nucleotidase| C
  C -->|Purine nucleoside phosphorylase| E[Hypoxanthine]
  F[GMP] -->|5'-nucleotidase| G[Guanosine]
  G -->|Purine nucleoside phosphorylase| H[Guanine]
  H -->|Guanine deaminase| I[Xanthine]
  E -->|Xanthine oxidase| I
  I -->|Xanthine oxidase| J[Uric acid]
  K[Allopurinol / Febuxostat] -. inhibit both oxidation steps .-> I
```

> [!question]- What exactly does ADA convert?
> - **Adenosine deaminase (ADA) converts adenosine → inosine.**
> - It also converts **deoxyadenosine → deoxyinosine**.
> - ADA acts on the **nucleoside**, not on free adenine. Inosine is then cleaved by purine nucleoside phosphorylase (PNP) to release hypoxanthine.

> [!question]- Where do hypoxanthine and xanthine come from? Why do we need xanthine?
> - **Inosine → hypoxanthine:** PNP removes the ribose group from inosine.
> - **Hypoxanthine → xanthine:** Oxidation by xanthine oxidase.
> - **Guanine → xanthine:** Deamination by guanine deaminase. The guanine pathway does not pass through inosine or hypoxanthine.
> - **Xanthine is the meeting point** of the adenine- and guanine-derived degradation pathways. It is an intermediate, not the final product.
> - Xanthine oxidase then converts xanthine into uric acid.

> [!question]- How are xanthine and uric acid structurally related?
> - **Xanthine = 2,6-dioxopurine** (two oxygen-containing carbonyl groups).
> - **Uric acid = 2,6,8-trioxopurine** (an additional oxygen-containing carbonyl group at C8).
> - Xanthine oxidase directly oxidizes xanthine to uric acid at C8.
> - The same enzyme catalyzes both **hypoxanthine → xanthine** and **xanthine → uric acid**; allopurinol and febuxostat inhibit both reactions.

---

## 4. Inborn Errors and Clinical Correlations

### A. Lesch-Nyhan Syndrome (X-Linked Recessive)

* **Enzyme defect:** Severe or complete deficiency of **HGPRT**.
* **Pathophysiology:**
  1. Hypoxanthine and guanine cannot be efficiently salvaged to IMP and GMP.
  2. PRPP is consumed less by HGPRT, so **PRPP accumulates**.
  3. Less IMP and GMP are produced through salvage, reducing feedback inhibition of de novo synthesis.
  4. Excess PRPP stimulates glutamine-PRPP amidotransferase, increasing de novo purine synthesis.
  5. Excess purines, along with the bases that were not salvaged, are degraded to uric acid → **hyperuricemia**.
* **Clinical manifestations:**
  1. **Hyperuricemia:** Gout, tophi and uric-acid nephrolithiasis.
  2. **Neurological:** Dystonia, choreoathetosis, spasticity and developmental/intellectual disability.
  3. **Behavioural:** Compulsive self-injury, classically biting of the lips and fingers.
  4. **Urine:** Orange, sand-like urate crystals may be seen in diapers.
  5. **Haematological:** Macrocytosis, sometimes with mild anemia.

> [!question]- If PRPP can be used in de novo synthesis, why does it accumulate in HGPRT deficiency?
> - PRPP is used in **both** salvage and de novo synthesis.
> - When HGPRT is missing, one major route that consumes PRPP (salvage of hypoxanthine and guanine) is blocked.
> - The unused PRPP accumulates and stimulates de novo synthesis. Reduced IMP/GMP feedback adds to this stimulation.
> - Think: **less PRPP consumption + more de novo stimulation = excess purine production → excess uric acid.**

> [!question]- Why are there neurological and behavioural symptoms? Is uric acid responsible?
> - **No. The neurological symptoms are not caused by uric acid.**
> - HGPRT deficiency is associated with abnormal dopamine function in the **basal ganglia**, which help regulate movement and behaviour.
> - This contributes to dystonia, choreoathetosis, cognitive difficulties and self-injurious behaviour.
> - The exact mechanism linking HGPRT deficiency to dopamine dysfunction and self-injury is not fully understood.
> - **Allopurinol lowers uric acid but does not correct the neurological features.**

> [!question]- What happens in the bone marrow?
> - **Macrocytosis** (large red blood cells) is a common finding in Lesch-Nyhan syndrome; mild anemia may accompany it.
> - It does not usually represent global bone-marrow failure; white-cell and platelet counts are generally preserved.
> - The precise mechanism is not established. Reduced purine availability has been proposed, but it has **not** been proven to explain the macrocytosis.

> [!important]- Kelley-Seegmiller syndrome
> - **Partial HGPRT deficiency** causes hyperuricemia and gout.
> - The severe neurological and self-injurious features of classic Lesch-Nyhan syndrome are usually absent or much milder.

### B. Adenosine Deaminase (ADA) Deficiency (Autosomal Recessive)

* **Pathway:** ADA participates in purine degradation.
* **Normal reactions:**
  * Adenosine → inosine.
  * Deoxyadenosine → deoxyinosine.
* **Pathophysiology:**
  1. ADA deficiency causes accumulation of adenosine and, importantly, **deoxyadenosine**.
  2. Deoxyadenosine is phosphorylated to **dATP**.
  3. Excess dATP allosterically inhibits **ribonucleotide reductase**.
  4. Ribonucleotide reductase normally converts ribonucleotides into deoxyribonucleotides needed for DNA synthesis. Its inhibition disrupts the supply/balance of DNA building blocks.
  5. Developing lymphocytes are especially sensitive → severe combined immunodeficiency.
* **Clinical manifestation:** ADA deficiency accounts for approximately **15–20% of SCID** in some estimates. The classic phenotype has profound T-, B- and NK-cell lymphopenia (**T⁻B⁻NK⁻**), recurrent severe infections and failure to thrive.

> [!question]- Why does ADA deficiency cause immunodeficiency?
> - The key toxic molecule is **dATP**, formed from accumulated deoxyadenosine. AMP accumulation is not the main explanation.
> - High dATP binds the allosteric activity-regulatory site of ribonucleotide reductase and switches the enzyme off.
> - This is **feedback/allosteric inhibition**: dATP is neither a substrate nor a product of ribonucleotide reductase.
> - Without adequate deoxyribonucleotides, lymphocytes cannot synthesise DNA and develop normally.

### C. Gout (Hyperuricemia)

Defined by serum urate above its approximate saturation threshold of **6.8 mg/dL**. Deposition of **monosodium urate (MSU) crystals** in joints triggers acute inflammatory arthritis.

* **Arthrocentesis:** **Needle-shaped crystals** exhibiting **strong negative birefringence** under polarized light (yellow when parallel to the red compensator axis).
* **Etiology:**
  * *Underexcretion (~90% of cases):* Renal impairment, thiazide diuretics, lead nephropathy ("saturnine gout").
  * *Overproduction (~10% of cases):* Tumor lysis syndrome, psoriasis, Lesch-Nyhan syndrome, PRPP synthetase superactivity.
* **Pharmacotherapy:**
  * *Acute gout:* NSAIDs (e.g., indomethacin), colchicine (inhibits neutrophil microtubule polymerisation), glucocorticoids.
  * *Chronic urate-lowering therapy:* **Allopurinol** (converted to oxypurinol, a long-acting inhibitor) and **febuxostat** (both xanthine oxidoreductase inhibitors); **probenecid** (uricosuric agent that inhibits URAT1-mediated urate reabsorption); **pegloticase** (recombinant uricase converting uric acid to more soluble allantoin).

---

## Selected References

* [Nucleotide Metabolism — review of purine synthesis, salvage and degradation](https://pmc.ncbi.nlm.nih.gov/articles/PMC8247561/)
* [HPRT1 Disorders — GeneReviews](https://www.ncbi.nlm.nih.gov/books/NBK1149/)
* [Adenosine Deaminase Deficiency — GeneReviews](https://www.ncbi.nlm.nih.gov/books/NBK1483/)
* [Adenine Phosphoribosyltransferase Deficiency — GeneReviews](https://www.ncbi.nlm.nih.gov/books/NBK100238/)
* [Macrocytic Anemia in Lesch-Nyhan Disease and its Variants](https://pmc.ncbi.nlm.nih.gov/articles/PMC6281870/)

## Related Notes

* 58 Pyrimidine Metabolism
* 60 Structure of DNA
* 72 Diagnostic Clinical Biochemistry
