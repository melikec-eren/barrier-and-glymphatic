# What does Aqp4 actually mark?

## The pre-specification

Written 30 December 2026, before computing the module or looking at any region label.

Aqp4-high astrocytes carry higher mitochondrial scores (r = 0.454 after removing depth and the two leading components), against my original prediction of no difference. Two explanations had already failed. It is not a general astrocyte state axis, since removing the two leading components strengthens rather than weakens it. It is not endfoot identity: a five-gene endfoot score over Mlc1, Gjb6, Dtna, Agrn and Dag1 reached only 0.176, inside the random-gene null whose 95th percentile is 0.215, and removing it left Aqp4 at 0.445. That threshold of 0.2 had been set from a power calculation against zero rather than against the null, so the test was unwinnable before it began. Thresholds here are set against the random-gene null instead.

**Question A, module or lone gene?** Take the 50 genes most correlated with Aqp4 across astrocytes, excluding mitochondrial genes, and score each cell on them. Prediction: the module correlates above the 95th percentile of 2000 random 50-gene sets, and partialling it out drops Aqp4 below 0.2. If Aqp4 survives the module, a single gene is tracking mitochondrial content on its own, which would point to something technical.

**Question B, region?** Zeisel's cells come from more than one region. The GEO file carries no region label, so the run identifier in each cell name is used as a proxy for region and batch together, and declared as a proxy rather than as region. Prediction: the Aqp4 correlation falls by less than half.

## Results

**B, not region or batch.** Sixty-nine run identifiers entered as dummy variables on 300 astrocytes. Aqp4 fell from 0.454 to 0.389, a reduction of 14%. **Held.**

**A, a module, decisively.** The module reaches r = 0.604 with the mitochondrial score, against a null whose 95th percentile is 0.181, p = 0.002. Removing it drops Aqp4 to 0.019, p = 0.74. **Held.** Aqp4 contributes nothing of its own.

The module's leading members are Sparcl1, Id2, Serpinf1, Cpe, Fabp7, Slc1a2, Clu, Ntsr2, Gfap, Gstm1 and Aldoc. Not one of them is a transport gene. This is astrocyte identity, and Aqp4 is a label carried alongside it.

## Is the module just capture quality?

The obvious worry, and it turns out to run the other way. Depth correlates +0.604 with the mitochondrial score and -0.328 with the module score, pushing them apart. Raw, the two correlate only 0.173; removing depth lifts that to 0.604. Capture quality was hiding the association, not creating it. A cubic depth term leaves 0.582, and restricting to the middle half of cells by depth leaves 0.474 across 150 cells.

## What this changes

The glymphatic reading of the Q3 result is dead. The sentence that survives is simpler and was not what I set out to test: astrocytes expressing their identity programme more strongly carry more mitochondrial investment, and Aqp4 rides along with it.
