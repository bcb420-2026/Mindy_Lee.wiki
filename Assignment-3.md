# BCB420 — Assignment 3 Journal
*March 2026 · Mindy Lee*
 
---
 
Looking back at this assignment, the thread running through every decision I made was the same problem I ran into at the end of Assignment 1: **zero genes passed FDR correction**. A minimum FDR of 0.51 across 19,558 genes means the signal isn't absent — it's just spread thin. That single result shaped the entire presentation, because the story I needed to tell wasn't "here are my differentially expressed genes" but rather "here's why we need a different approach entirely, and here's what that approach revealed."
 
Getting that framing right early was probably the most important thing I did for this presentation.
 
---

## Building the Narrative
 
The challenge with presenting a GSEA-based analysis is that the results are inherently less intuitive than a clean DEG list. With 454 significant gene sets, there's no obvious place to start. I spent a while thinking about which findings were genuinely worth the audience's attention versus which ones were just numerically significant. I landed on three themes — the olfactory/chemokine cluster, the keratinization signal, and the mRNA processing suppression — not because they were the top three by NES score, but because together they told a coherent biological story with varying levels of confidence, which felt more honest than just presenting the top hits.
 
The zero-DEG result also changed how I structured the introduction. I decided to put it front and centre rather than saving it for the results, because I thought it would be confusing and slightly misleading to open with a volcano plot and not immediately explain why the standard thresholded approach wasn't going to work here. Addressing it early also let me use the rest of the presentation to show what GSEA *could* recover that ORA couldn't — which I think is actually the more interesting scientific point.
 
---
 
## Decisions Around Slides & Figures
 
I deliberately kept text light on each slide. My instinct when presenting complex analyses is to over-explain in the slides themselves, which ends up making them hard to read and redundant with what I'm saying out loud. So most of the interpretive content lives in the verbal delivery, with the slides serving more as anchors — key numbers, figures, the comparison table.
 
For figures I used the annotated Cytoscape network rather than the raw enrichment map. The raw map with 854 nodes is visually striking but practically unreadable, and I think showing it without the AutoAnnotate clusters would have raised more questions than it answered. The annotated version made the main themes immediately visible, which felt more useful for a 5–7 minute presentation.
 
The GSEA vs ORA comparison table was a late addition — I originally planned to describe the comparison verbally, but I found during practice runs that having the table as a reference point made it much easier to be concise. It also made the shared GPCR/chemokine finding feel more meaningful when you can see side by side that both methods independently converged on it.
 
---

## What I Cut and Why
 
Practicing the presentation consistently put me at 9–10 minutes, so there was a real editing process. The things that got cut:
 
- Individual pathway deep-dives beyond the top three themes (too much detail for the time)
- The raw enrichment map figure (replaced by annotated version)
- Code and specific parameter justifications beyond the key values — I kept tool versions and critical thresholds but didn't go through every default setting
- A longer discussion of the keratinization finding, which I felt warranted caution rather than extended analysis given the contamination question
 
The things I kept even when I considered cutting them were the volcano plot and the GSEA running enrichment score plot. Both feel like overhead, but I think they do real work — the volcano plot immediately communicates *why* GSEA was necessary, and the running enrichment score plot gives the audience something concrete to look at when I describe what NES actually means.
 
---
 
## Biological Takeaways
 
The finding I felt most confident about was the chemokine signature — CXCL10, CCL8, CCL13, CCR8 upregulation is consistent with Prasse et al. 2018 and Luzina et al. 2013, so having the pipeline independently recover that was reassuring. The olfactory receptor enrichment was initially surprising to me, but after reading Flegel et al. 2013 on ectopic OR expression in immune cells it made more sense, and the leading edge composition (245/252 canonical OR-prefix genes) made me confident it wasn't a statistical artefact.
 
The mRNA splicing and translation suppression was the finding I found most novel and hardest to contextualize. A global downregulation of processing machinery in IPF macrophages points to metabolic reprogramming under chronic fibrotic stress, which connects to Bagnall 2022, but it's also the kind of broad result that's hard to act on without follow-up experiments. I flagged it as novel rather than conclusive, which felt like the right scientific posture.
 
Keratinization I left with an explicit caveat about possible BAL contamination. I think being upfront about the limitations of a finding is more credible than presenting everything at the same level of confidence.
 
---
 
*Overall this assignment made me think harder about scientific communication than any of the analysis steps did. The analysis is the easy part — deciding what to say, in what order, to whom, and for how long is where the real work is.*