---
layout: post
title: Multiscale epithelial mechanics under stretch
date: 2025-03-25
tags: notes
authors:
  - name: Nimesh R. Chahare
    url: "https://nchahare.github.io"
    affiliations:
      name: Institute for Bioengineering of Catalonia, Barcelona
---

Epithelial monolayers are stretched all the time, over a huge range of magnitudes and rates, from the small, fast cycles of breathing lungs to the several-fold expansion of an embryo over hours. On timescales shorter than those needed for cells to rearrange and exchange neighbours, much of how they respond is controlled by the actomyosin cortex, a thin contractile layer under the membrane of each cell that is constantly being assembled and disassembled. The trouble is that the models we have tend to sit at one scale or the other: detailed active gel models of the cortex inside a single cell, or vertex models of whole tissues that describe each cell with a few effective tensions. What was missing was a way to go from the cortex to the tissue.

I was working with Adam Ouzeri on my own PhD project, and Adam was modelling the 3D epithelial shells I was seeing in my experiments with his active gel vertex model. As we worked through it together, I started approaching the tissue from a materials-testing angle and doing rheology experiments on it. Rheology was actually part of the original idea for my PhD, before I stumbled upon buckling, which became the other half of my work. Putting everything together in one story made little sense, and the model risked getting buried in the supplement. So we decided on a separate paper, focused on the theory of multiscale epithelial mechanics, and used my rheology data there.

Adam's framework deals only with the actin cytoskeleton, and it keeps the network of cell–cell junctions fixed, so it describes the tissue on timescales shorter than cell rearrangements, which take tens of minutes to hours. Within that window, every cell surface is an active gel: elastic on short timescales, relaxing its elastic stress as the network turns over, and actively contracting. These active gel surfaces are coupled together through Onsager's variational formalism to build the tissue, and the same theory can be coarse-grained into a hierarchy of models, from a detailed one that resolves the curved surface of each cell down to an idealised one with identical cells. At steady state the model reduces to a classical 3D vertex model, but away from it, tissue mechanics now comes from cytoskeletal dynamics. With a single set of ideas, it recapitulates stress relaxation after stretching and unstretching, transient buckling followed by active flattening, curling at the free edges of suspended monolayers, and even spontaneous pulsatile contractions that can drive collective locomotion.

The only original experiments in the paper were mine. I used MOLI, our microfluidic device, which applies hydrostatic pressure beneath a monolayer grown on a patterned porous membrane so that it inflates into domes of controlled size, with footprint radii of 40 to 80 µm. This makes it a very unusual mechanical test. It is neither strain controlled nor stress controlled: we control the luminal pressure, and the tension follows from the dome shape through Laplace's law.

That turned out to matter a lot. After a step to 200 Pa, the domes inflated over several minutes, and when we plotted tension against areal strain, the curves were non-monotonic: tension was high at small strains, reached a minimum near 100% strain, and increased again. All of these curves collapsed onto a single relation that depends only on the geometry of a spherical cap with a fixed footprint, which is smallest when the dome is a half sphere. So these curves are not creep or stress-relaxation curves, as one might first read them, but isobaric relaxation curves, and their shape is set by the measurement itself rather than by the tissue. To get the true steady-state constitutive relation, I started at 200 Pa and lowered the pressure in steps of 20 Pa every five minutes, collecting a steady-state tension for each strain. This gave a tension that rises with strain towards a plateau of a few mN/m, in agreement with earlier measurements.

I then drove the domes out of equilibrium with triangular cycles of pressure between 0 and 200 Pa, with periods of 20, 266 and 2000 seconds, shorter than, comparable to and longer than the relaxation time of the tissue. In the fastest cycles, strain built up from cycle to cycle until the dome settled into a limit cycle after about 30 cycles. At intermediate rates it took about four cycles. In the slowest cycles the tissue relaxed completely, flattened onto the substrate when the pressure was removed, and then needed a threshold pressure to lift off again. The active gel vertex model reproduced these responses with similar material parameters, and showed why: the resting area of each cell surface lags behind its actual area, so the tissue's rheology under cyclic pressure comes from the viscoelasticity of the actomyosin cortex.

This was also, funnily enough, the first paper to come out with MOLI in it. We had always thought that my main PhD paper would be the one to introduce the device, but this one got there first. Adam's paper models much more than my experiments cover, but my experiments became an extra proof that backed up the whole theory. What I find very interesting is that our data is not strain controlled or stress controlled but pressure controlled, and because of that we even found a peculiar isobaric feature of tissues.

---

*Preprint: [Ouzeri, A., Kale, S., Chahare, N., Torres-Sanchez, A., Santos, D., Trepat, X., & Arroyo, M. (2025). Theory of multiscale epithelial mechanics under stretch: from active gels to vertex models. bioRxiv.](https://doi.org/10.1101/2025.03.23.644792)*

*Now published: [Ouzeri, A., Kale, S., Chahare, N., Torres-Sanchez, A., Santos-Olivan, D., Trepat, X., & Arroyo, M. (2026). Theory of multiscale epithelial mechanics under stretch: from active gels to vertex models. PRX Life, 4(2), 023022.](https://doi.org/10.1103/4mx5-t5hx)*
