# What does Aqp4 actually mark?

## Replication in an independent dataset

The module was frozen in Zeisel (GSE60361) as the fifty genes most strongly correlated with Aqp4 across astrocytes, with MitoCarta genes and Aqp4 itself excluded, and the gene list was printed and fixed before any replication data were loaded. The replication set is the Allen mouse cortex SMART-Seq collection (GSE115746), a different platform, a different laboratory and a different dissociation protocol, which makes it a second test rather than a second look at the same cells. Astrocytes were selected by the same marker z-score rule used in the discovery set, giving 300 cells with clean separation on Gja1 (11.24 against 0.25), Slc1a3 (12.22 against 0.50), Aqp4 (7.76 against 0.12) and Aldoc (13.17 against 3.22). The pre-specified rule required the depth-residualised correlation to exceed the ninety-fifth percentile of a null built from two thousand random fifty-gene sets, drawn from genes expressed in at least thirty astrocytes and scored with the same competitive formula, and to carry an empirical p below 0.05.

The module reached r = 0.351 against the mitochondrial score after sequencing depth was residualised out, with a parametric p of 3.97e-10. The random-set null had a mean of 0.152 and a ninety-fifth percentile of 0.288, so the observed value clears the threshold, and the empirical p is 0.0075. The pre-specified outcome is REPLICATED. The effect is smaller than the 0.604 seen in Zeisel, which is what one would expect when a module selected in one dataset is carried unchanged into another, and the power calculation run before the test showed that 300 cells could detect r of about 0.20 at eighty per cent, so the design was not underpowered for an effect of this size.

## What the replication does not support

The pre-specification also committed us to reporting the same correlation with the two leading components of expression removed, and that second number does not survive in Allen. Removing depth and the two leading components, computed from the same seven hundred and sixty gene pool that supplied the null and containing neither module nor MitoCarta genes, leaves r = -0.063 with p = 0.28. The same procedure applied to Zeisel for the first time here, so that the two datasets are compared through identical arithmetic rather than through numbers computed in different ways, leaves r = 0.549 with p = 4.94e-25, against 0.565 with depth alone removed. In Zeisel the association is therefore independent of the dominant axes of astrocyte variation, and in Allen it is not: there, everything the module carries is carried by those axes.

Two readings are available and the data here do not separate them. The association may be real in both datasets and merely confounded in Allen with layer, region or donor structure that the leading components absorb, since the Allen cells are drawn across cortical areas and donors in a way the Zeisel cells are not. Or the Zeisel result may be the one that owes something to the narrower sampling of that dataset. What can be said without choosing between them is that the primary pre-specified test replicated, that the stricter secondary test replicated in only one of the two datasets, and that both numbers are reported because the pre-specification asked for both.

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
