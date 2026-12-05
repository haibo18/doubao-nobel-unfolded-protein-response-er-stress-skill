# Unfolded Protein Response (UPR) and ER-stress signaling

- Date: 2026-12-05 23:09 (Asia/Shanghai)
- Field: Physiology or Medicine
- Status: Open — formal statement, NOT proved

## Background

In eukaryotic cells, about one third of proteins fold, assemble and mature in the endoplasmic reticulum (ER) before being secreted or delivered to the cell surface. When unfolded or misfolded proteins accumulate and the folding load exceeds the folding capacity, the cell activates a signaling program transmitted from the ER lumen to the nucleus: the unfolded protein response (UPR), which raises folding capacity, clears misfolded proteins, or leads to apoptosis when adaptation fails.

Milestones:

- In 1992, Kazutoshi Mori, then in the laboratories of Gething and Sambrook at UT Southwestern, identified a 22 bp promoter element (UPRE) of the yeast KAR2 (BiP) gene that is induced by unfolded proteins.
- In 1993, Mori and Peter Walter (University of California, San Francisco, UCSF) independently identified the ER transmembrane protein IRE1 (ERN1) in near-simultaneous work. It combines protein kinase and endoribonuclease activities and is the core sensor that detects unfolded proteins in the ER and transmits signals to the cytosol and nucleus. The two studies appeared back to back in Cell.
- In 1996, Mori and Walter identified Hac1p as the yeast UPR transcription factor. IRE1 activates HAC1 through non-conventional mRNA splicing, so that active Hac1p enters the nucleus and activates UPR target genes.
- In mammals, the UPR divides into three main branches: IRE1α splices XBP1 mRNA; PERK phosphorylates the translation initiation factor eIF2α and reprograms translation through ATF4; ATF6 is cleaved and translocates to the nucleus. Together they upregulate chaperones, folding enzymes, ER-associated degradation (ERAD) and membrane lipid synthesis to rebuild ER folding capacity; when stress cannot be relieved, the program shifts toward apoptosis.

Recognition and public acknowledgment:

- The 2014 Albert Lasker Basic Medical Research Award was given to Kazutoshi Mori (Kyoto University) and Peter Walter (UCSF) for discoveries concerning the intracellular quality-control system that detects harmful misfolded proteins in the endoplasmic reticulum and signals the nucleus to carry out corrective measures.
- The 2014 Shaw Prize in Life Science and Medicine was shared by Mori and Walter for their discovery of the unfolded protein response of the endoplasmic reticulum.
- Walter also received the 2018 Breakthrough Prize in Life Sciences, the 2015 Vilcek Prize in Biomedical Science, and the 2012 Paul Ehrlich and Ludwig Darmstaedter Prize; Mori received the 2005 Wiley Prize.
- Public search did not find this direction having been awarded the Nobel Prize in Physiology or Medicine. This repository only reviews a frontier candidate for future award cycles and does not predict any prize outcome.

## Proposition

This repository records the direction as an open conjecture; it does not yet provide a formally verified proof that compiles in Lean 4. The core statement is: when the unfolded-protein load in the ER lumen exceeds folding capacity, the three stress-sensor branches IRE1, PERK and ATF6 coordinately transmit load information from the ER lumen to the nucleus, first attempting to restore folding homeostasis, and triggering apoptosis if adaptation fails.

The formal stub is in Topic.lean: under namespace NobelDaily, candidateStatement : Prop := True records the placeholder, and theorem candidate ends with sorry, denoting an open goal rather than a completed proof.

## Expected Contribution

Understanding the UPR matters for basic cell biology and for disease treatment:

- It clarifies how organelle homeostasis is maintained through transmembrane sensors and transcriptional reprogramming, a central paradigm of eukaryotic quality control.
- It is linked to protein-folding diseases, diabetes, cancer, viral infection and neurodegeneration; targeting the IRE1, PERK-eIF2α or ATF6 branches is viewed as a potential intervention direction, and related small molecules (such as integrated stress response inhibitors) have entered clinical exploration.
- It has biopharmaceutical process relevance: the yield, folding and quality of secreted recombinant proteins and antibodies are constrained by the folding capacity of the host-cell ER; understanding the UPR helps optimize production cell lines and culture processes.

## Limits and Risks

- The UPR branches can act in both protective and pathological or pro-apoptotic ways across tissues and disease stages; their causal weights and therapeutic windows remain debated, and observations in one setting cannot be stated as settled conclusions.
- This repository does not predict whether any candidate will win a prize, and it does not represent original research results. The selection rests on public research visibility, impact and prior award recognition.
- The cloud runtime does not install a Lean toolchain or Mathlib cache, so lake build is not guaranteed to pass; sorry in Topic.lean is an open goal and does not mean the proof is complete.
- The translational part is still exploratory; efficacy and safety are subject to formal clinical trials and regulatory conclusions.

## References

- Lasker Foundation: Unfolded protein response (2014 Albert Lasker Basic Medical Research Award) — https://laskerfoundation.org/winners/unfolded-protein-response/
- PMC: Kazutoshi Mori and Peter Walter receive the 2014 Albert Lasker Basic Medical Research Award — https://pmc.ncbi.nlm.nih.gov/articles/PMC4191004/
- UCSF Profiles: Peter Walter — awards and honors — https://profiles.ucsf.edu/Peter.Walter
- HHMI: Peter Walter Awarded Shaw Prize (shared with Kazutoshi Mori, 2014) — https://www.hhmi.org/news/peter-walter-awarded-shaw-prize
- PMC: The unfolded protein response: the dawn of a new field (Kazutoshi Mori profile) — https://pmc.ncbi.nlm.nih.gov/articles/PMC4754504/
- Cell: Unpacking the Unfolded Protein Response (UPRE, IRE1, HAC1 milestones) — https://www.cell.com/fulltext/S0092-8674(14)01095-2

## Repository Structure

- README.md: Chinese summary (this companion document)
- README.en.md: English summary, aligned section by section with the Chinese version
- Topic.lean: Lean 4 open-conjecture stub (namespace NobelDaily)
- lakefile.toml: Lake project configuration; defaultTargets and lean_lib are named NobelDaily
- lean-toolchain: pinned toolchain leanprover/lean4:v4.37.0-rc1
- .gitignore: ignores build artifacts
- CHANGELOG.md: version history (bilingual Chinese and English)

## License

This repository is licensed under Apache-2.0. Factual sources and viewpoints remain with their original sources; the repository text serves research review and formalization placeholders only.
