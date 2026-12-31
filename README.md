# Is the blood-brain barrier expensive to hold shut?

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25801776.svg)](https://doi.org/10.5281/zenodo.25801776)

A barrier is work, or so I assumed. Brain endothelial cells keep tight junctions closed, run efflux pumps and move solutes against gradients. Water through aquaporins, the glymphatic side, is passive and should cost nothing. If mitochondrial investment follows function rather than lineage, those two should come apart cleanly. I wrote four questions down before looking, and the data answered a different question than the one I asked.

## What I predicted, and when

Two pre-specifications, both written into the notebook before the relevant data were loaded. The first covered the brain vascular atlas, the second was written after the first analysis and before either replication dataset was touched. Both are in the notebook with their decision rules intact, including the one that turned out to be badly designed.

## The barrier score behaves

Before anything else: the barrier score reads 7.90 in brain endothelium against 0.77 in mural cells and 0.55 in fibroblasts. Whatever else goes wrong below, the score is measuring the barrier.

## Q1, and the confound that did not save me

Across 1445 brain endothelial cells the mitochondrial score rises with the barrier score, r = 0.199, falling to 0.088 once sequencing depth is removed. Depth takes more than half of it, which is worth knowing. Against 1000 random gene sets of the same size, p = 0.007.

The obvious confound is zonation. Brain endothelium runs as a continuum from artery to vein and barrier genes are supposed to vary along it, so I built an arteriovenous score from the markers reported for this dataset and checked it was real before using it: arterial markers correlate 0.35 among themselves, venous 0.23, and the two groups correlate -0.05 across. Its spread is 2.91 where the best of 1000 random marker pairs reaches 1.81. The axis is there and it is well measured.

It explains nothing. AV against barrier is -0.016, against mitochondria 0.022, and Q1 survives at r = 0.088, p = 8e-4. **Confirmed by the rule I set.**

## Then I took the score apart

Dropping each barrier gene in turn leaves r between 0.086 and 0.115, with one exception. Drop Mfsd2a and r falls to 0.003. The six barrier genes barely correlate with each other, at most 0.24, so the composite was never a coherent module; it was a convenience, and my pre-specification had assumed otherwise.

Tested alone against 2000 random expressed genes, Mfsd2a gives r = 0.124, p = 0.0125, where the 95th percentile of the null is 0.058. The other five sit at zero: Cldn5 -0.029, Ocln 0.026, Tjp1 -0.053, Slc2a1 0.032, Abcb1a -0.018. The tight junction contributes nothing.

Which is not unreasonable. A junction is a structure, and holding a structure shut does not obviously burn ATP. Mfsd2a is the lipid transporter that suppresses transcytosis across the barrier, and transport does burn ATP. That reframing is post-hoc, so I wrote it down as a hypothesis and went looking for two more datasets.

![Mfsd2a carries the association, and only in brain](barrier_and_glymphatic.png)

## The second pre-specification, and how I wrote a bad rule

**Specificity.** Lung vascular cells from the same laboratory, 769 endothelial cells. Mfsd2a averages 6.09 in brain endothelium and 0.13 in lung. The correlation is absent, r = -0.124 with a 95% interval of [-0.197, -0.051], and against random lung genes p = 0.83. The prediction held, but cheaply: the gene is essentially switched off there, so I cannot separate "no barrier work" from "nothing to measure".

**Replication.** Zeisel cortex, 120 endothelial cells identified by markers, with Cldn5 at 10.13 against 0.72 elsewhere and Mfsd2a well expressed. The correlation is -0.068, p = 0.46. My rule required a positive sign, so by my own rule the hypothesis is **not supported**, and I am reporting that rather than rewriting the rule.

Then I did the power calculation I should have done first. At 120 cells, 80% power reaches down only to about r = 0.30. The brain effect is 0.124. The replication test could never have detected the effect it was built to replicate, and the two confidence intervals overlap, [0.073, 0.172] against [-0.248, 0.106]. The verdict stands as pre-specified; its evidential weight is close to nil. I had opened an issue about exactly this failure in another repository earlier the same day, and then repeated it.

## How much is noise?

Split-half reliability of the mitochondrial score is 0.34, giving 0.51 for the full score. Correcting the brain correlation for that alone lifts 0.124 to at least 0.174, and Mfsd2a is a single gene so the true figure is higher still. Pooling cells into groups does not produce a clean rise. So measurement noise hides part of the effect but not a large effect hiding underneath.

## Which part of the mitochondrion?

Post-hoc, across 87 pathways. Ketone metabolism leads at 0.172 and fatty acid oxidation follows at 0.145, while the respiratory chain sits lower, OXPHOS at 0.082 and its subunits at 0.080. Pleasing, given that Mfsd2a carries lipids. Fatty acid oxidation and the OXPHOS subunits share no genes at all and their scores correlate only 0.114, so the comparison is fair, but the difference is 0.065 with a two-sided interval of [-0.008, 0.136]. A direction worth testing, not a result.

## Q3, where the prediction failing was the point

I predicted that Aqp4-high astrocytes would not differ in mitochondrial score, since water moves passively. They differ, r = 0.402 across 300 astrocytes, p = 4e-13, and against random astrocyte genes p = 0.006.

Aqp4 is not special, though. Aldoc, a glycolytic enzyme, scores higher at 0.438, and Gfap reaches 0.349. Removing the first two principal components does not touch it; PC1 turns out to be depth, correlating 0.976 with it, and taking it out raises Aqp4 to 0.454 and Aldoc to 0.599. The tidy rule I reached for, active transport costs and passive does not, dies here too: Kcnj10 is a passive channel and gives 0.058, but Aqp4 is also a passive channel and gives 0.454.

I guessed endfoot identity, since Aqp4 concentrates at perivascular endfeet, and tested it on a branch. It failed: a five-gene endfoot score reached only 0.176, inside the random-gene null whose 95th percentile is 0.215, and removing it left Aqp4 at 0.445. My threshold of 0.2 had been set from a power calculation against zero rather than against the null, so that test was unwinnable before it began, which is the same mistake twice in one day.

The answer was a module. The fifty genes most correlated with Aqp4 across astrocytes, none of them transport genes, reach 0.604 against a null whose 95th percentile is 0.181, and removing them drops Aqp4 to 0.019. Run identifier, standing in for region and batch, moves it only from 0.454 to 0.389. Depth runs the other way and hides the effect rather than creating it: raw the association is 0.173, and removing depth lifts it to 0.604. So Aqp4 carries nothing of its own. It labels an astrocyte identity programme, and the sentence that survives is that astrocytes expressing that programme more strongly carry more mitochondrial investment. The full record is in [aqp4_module.md](aqp4_module.md).
## Q4, exploratory

Mitochondrial scores in Zeisel cortex: astrocytes 1.202, microglia 0.830, endothelium 0.639. Microglia sit between the vessel wall and the astrocytes, resembling neither.

## Limitations

Mouse throughout. Two of the three datasets come from the same laboratory and protocol, so they are not independent in the way the word usually implies. Endothelial and astrocyte identity in Zeisel was assigned by marker score rather than by the authors' own clustering, and a handful of cells appear in more than one selection. Effect sizes are small everywhere, and the reliability analysis says part of that is measurement.

## Code

The scoring, the nulls and the power calculations come from [mitoscore](https://github.com/melikec-eren/mitoscore), a small tested package pulled out of this work.

## Replication

The astrocyte identity module that carried the association in Zeisel was frozen as a fifty-gene list and tested, unchanged, in the Allen mouse cortex SMART-Seq dataset. The pre-specified test replicated: r = 0.351 after depth residualisation, against a random-set null whose ninety-fifth percentile is 0.288, with an empirical p of 0.0075. The secondary statistic the pre-specification also demanded did not replicate: with the two leading components of expression removed the correlation falls to -0.063 in Allen, while the identical procedure applied to Zeisel leaves it at 0.549. Both numbers, and what can and cannot be concluded from the pair, are written up in [aqp4_module.md](aqp4_module.md).

## Public data

- Mouse brain vasculature: GEO GSE98816
- Mouse lung vasculature: GEO GSE99235
- Mouse cortex: GEO GSE60361
- MitoCarta 3.0, mouse, Broad Institute

## Related

- [microglia-evolution](https://github.com/melikec-eren/microglia-evolution)
- [brain-cell-origin](https://github.com/melikec-eren/brain-cell-origin)
- [microglia-mitochondria](https://github.com/melikec-eren/microglia-mitochondria)
- [human-brain-mito-rhythms](https://github.com/melikec-eren/human-brain-mito-rhythms)

Open questions are tracked on a [public board](https://github.com/users/melikec-eren/projects/1).
