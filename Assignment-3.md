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