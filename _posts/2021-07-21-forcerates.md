---
layout: post
title: Analysis of force loading rates of cell mechanosensing
date: 2021-07-21
tags: notes
authors:
  - name: Nimesh R. Chahare
    url: "https://nchahare.github.io"
    affiliations:
      name: Universitat Politècnica de Catalunya, Barcelona
---

Cells are constantly pushed and pulled, and they use those forces to decide what to do: whether to grow their adhesions, whether to send signals to the nucleus, whether to change shape. But what exactly is a cell measuring when it senses force? Is it the size of the force, the stiffness of what it is holding on to, or something else? In this study we looked at one candidate that is easy to overlook: the loading rate, or how fast the force builds up.

During my PhD in Barcelona, Victor Gonzalez and Ion Andreu, one of the two first authors, were doing these experiments. They knew I was good at coding and thought I could get through the data much faster than they could, so Victor wanted me to join him for the analysis. That is how I got involved and helped them finish the story.

We changed the loading rate in several ways. We stretched cells on soft gels cyclically at different rates, and looked at their adhesions and at how much YAP moved into the nucleus. At the scale of a single adhesion, we used optical tweezers to pull on small beads coated with fibronectin and attached to cells, moving them back and forth with triangular signals at different frequencies, from slow (0.25 Hz) to fast (4 Hz), while watching adhesion proteins gather at the bead. At the scale of the whole cell, we used atomic force microscopy (AFM) to pull cells, or beads attached to cells, away from a surface at different speeds. We also ventilated rat lungs at different frequencies, to see whether the same effects show up in living tissue.

<div class="row justify-content-sm-center">
{% include figure.html path="assets/img/afm11.jpg" alt="Optical tweezer setup pulling on a bead attached to a cell, with force and displacement traces at two frequencies" caption="(a) The optical tweezer setup. (b) Cells expressing GFP-paxillin while a bead is pulled with triangular signals at 0.25 and 4 Hz; the stimulated bead is circled in red and magnified on the right. (c) Example displacement and force traces at 4 and 0.25 Hz. (d–g) Bead speed, force loading rate, stiffness and paxillin recruitment over time at the two frequencies." %}
</div>

My part was the analysis. Both kinds of experiment produce long, noisy signals, and the physics we wanted was hidden inside them. For the optical tweezers, I wrote a MATLAB program that removed the drift from the displacement and force signals, split each one into the straight segments of every cycle, and fitted a line to each segment. The slopes gave the bead speed and the force loading rate, and comparing the force with the displacement gave the stiffness. For the AFM, the program read the raw data files from the instrument, pulled out the retraction curves, and corrected them by subtracting the baseline, the force left over once the cell had fully let go. The deepest point of each curve gave the maximum detachment force. To get the apparent stiffness of the cell, I fitted the part of the curve between the start of stretching and the moment the cell begins to detach with the Derjaguin–Muller–Toporov contact model, which describes a sphere pressed against a flat surface while accounting for both elastic deformation and the adhesion between the two.

<div class="row justify-content-sm-center">
{% include figure.html path="assets/img/afm22.jpg" alt="AFM retraction curves with contact-model fits, and stiffness as a function of retraction speed" caption="(a) The single-cell AFM setup. (b) Example retraction curves; the dashed lines in the blue boxes are the fits used to calculate apparent stiffness, between the start of cell stretching and the point where the cell begins to detach. (c) A magnified fit. (d) Cell stiffness against retraction speed, with a significant drop between 5 and 6 µm/s. (e–h) The same analysis for beads attached to cells, where retraction speed had no significant effect on stiffness." %}
</div>

What came out was a story with two sides. At moderate loading rates, faster loading made adhesions stronger: they reinforced and grew, in a way that depends on the protein talin, just as a molecular clutch model predicts. But when the loading was too fast, the cytoskeleton softened, and the cell's ability to sense force broke down. The AFM data showed this directly, as a drop in cell stiffness at higher retraction speeds. The softening most likely comes from actin filaments being disrupted, because jasplakinolide, a drug that stabilises them, prevented it. Put together, adhesion growth and the movement of the protein YAP into the nucleus both rise and then fall as the loading rate increases.

This gives a single way to think about how cells respond both to forces applied to them directly and to passive cues such as the stiffness of their surroundings or how densely their matrix is decorated with binding sites. Reinforcement and softening, which look like opposing ideas, turn out to work together, and which one wins depends on the loading rate. Since loading rates vary widely inside living tissues, this could matter well beyond adhesions and YAP.

For me, this project gave me a much greater appreciation of mechanosensing, and of the details of how cells actually respond to force. Because I was around the experiments, it was also where I got my exposure to optical tweezers, AFM, different gels and stretching devices. Most of the analysis was fairly straightforward, but a few things were not obvious at all, and we figured those out together along the way.

Thanks to Ion and Victor for bringing me in, and to Prof. Roca-Cusachs, in whose lab this work was done.

---

*Read the paper: [Andreu, I.+, Falcones, B.+, Hurst, S., Chahare, N., Quiroga, X., Le Roux, A. L., … & Roca-Cusachs, P. (2021). The force loading rate drives cell mechanosensing through both reinforcement and cytoskeletal softening. Nature Communications, 12(1), 4229.](https://www.nature.com/articles/s41467-021-24383-3)*
