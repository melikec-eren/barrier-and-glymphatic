# Endfoot hypothesis, written before the analysis

Written 30 December 2026, before computing anything about endfoot genes.

**Where this comes from.** In the main analysis, Aqp4-high astrocytes carried higher mitochondrial scores (r = 0.454 after removing depth and the two leading components), against a prediction of no difference. Aqp4 was not alone: Aldoc reached 0.599 and Gfap 0.349, while the passive potassium channel Kcnj10 gave 0.058. So the result is not about water transport, and the tidy rule "active transport costs, passive does not" does not survive either, since Aqp4 is itself a passive channel.

**The hypothesis.** What Aqp4 marks here is not a transport load but a location. Aqp4 concentrates at perivascular endfeet, and astrocytes rich in endfoot machinery may simply be a distinct, more metabolically loaded subtype.

**The test.** Score each astrocyte on an endfoot gene set that excludes Aqp4: Mlc1, Gjb6, Dtna, Agrn, Dag1. Correlate that score with the mitochondrial score, with depth and the two leading components removed, exactly as in the main analysis.

**Prediction.** The endfoot score correlates with the mitochondrial score at r above 0.2, and above the 95th percentile of 2000 random gene sets of the same size. Further, partialling the endfoot score out of the Aqp4 correlation reduces it substantially, to below 0.2.

**What would refute it.** An endfoot score that does not correlate, or an Aqp4 correlation that is untouched once the endfoot score is removed. Either means Aqp4 is doing something of its own and the endfoot story is wrong.

**Power, this time calculated first.** With 300 astrocytes, 80% power reaches down to about r = 0.16, so the threshold of 0.2 sits inside what this design can resolve. I set it that way because the last pre-specification in this repository demanded a result its own sample size could never have delivered.

**Decision.** If the prediction holds, this branch is merged and the README updated. If it does not, the branch is closed unmerged, the result is written in the pull request, and the README records that the endfoot explanation was tested and failed.
