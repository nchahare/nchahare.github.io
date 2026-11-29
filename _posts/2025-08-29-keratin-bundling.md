---
layout: post
title: Supracellular bundling and nuclear uncaging
date: 2025-08-29
tags: notes
authors:
  - name: Nimesh R. Chahare
    url: "https://nchahare.github.io"
    affiliations:
      name: Institute for Bioengineering of Catalonia, Barcelona
---

Epithelial tissues get stretched, sometimes a lot and for a long time. Intermediate filaments such as keratin are widely thought to protect cells from these large deformations: they can extend several times their length and stiffen sharply when pulled. In epithelial cells, keratin forms a rim along the cell cortex, linked to the neighbouring cells through desmosomes, and a cage around the nucleus, connected by short spokes. What happens to this network when a tissue is held stretched for hours, and how it actually protects the cell, was not known.

This project grew up alongside my own PhD project. I was developing a microfluidic device to inflate epithelial monolayers into domes with controlled pressure, and I already had the main idea of how it should work, but I was stuck on making it reliable. Then Tom Golde, the first author, joined, and we worked on it together. There was a lot of troubleshooting to do, and we did it side by side. We had two different lines of questioning. I was more interested in tissue folding and wrinkling, and Tom was more interested in keratin and intermediate filaments. His question needed much longer timescales and much higher-quality imaging, because we were following the cytoskeleton at the level of single cells.

In the device, two perpendicular channels are separated by a thin PDMS layer with 80 µm holes, covered by a porous polycarbonate membrane. We photopatterned the membrane so that fibronectin was high everywhere except on the circular footprints above the holes. Cells grow into a confluent monolayer on top, and when we raise the hydrostatic pressure underneath, the monolayer peels off only over those footprints and inflates into a dome of defined size, whose pressure we can hold or change over time. For Tom's experiments we had to push the device much further than before: to keep domes inflated at a constant 200 Pa for many hours, and to set up multi-position acquisition on a Zeiss LSM 880 in fast Airyscan mode, so that we could follow keratin and the nucleus in 3D, in many domes at once, for the whole experiment.

What we saw was that the keratin network does not respond to stretch straight away. Only after tens of minutes do keratin-depleted zones open up at tricellular junctions. These zones slowly grow, the filaments move towards the line bisecting each cell–cell junction, and the network ends up as a star: a dense central knot with thick bundles radiating to the cell edges, each bundle continuing into a matching bundle in the neighbouring cell. On average this took about seven hours, and once a cell had bundled it stayed bundled, even when the dome deflated and inflated again. The slowness comes from the link between keratin and actin. When we weakened that link with a dominant-negative form of the crosslinker plectin, bundling happened almost three times faster.

Tom did fantastic work, and found something we did not expect to see so clearly. A computational model developed by Marco Pensalfini, built with the simulation suite Cytosim, predicted that as stretching tightens the keratin fibres around the nucleus, they compress it rather than pull on it, until the nucleus escapes from the keratin cage altogether. Live imaging of keratin and DNA together showed exactly that: the nucleus is pushed out of its cage as the cell bundles, and how far it has moved tracks how bundled the cell is. At the scale of the tissue, bundling is collective. It starts in one cell and spreads to its neighbours, so clusters of bundled cells nucleate and grow rather than appearing at random, which a simple Monte Carlo model of the dome confirmed.

This changes how we think about keratin under stretch. The strain-stiffening that keratin provides happens within seconds to minutes, while the bundling transition takes hours, so bundling is not a safety belt against sudden deformation. It is a slow adaptation to sustained stretch, and its end point leaves the nucleus uncaged. Whether that exposes the nucleus or protects it by cutting it off from a highly stressed cytoskeleton is still an open question. Slow, sustained deformations are common in development, in inflating blastocysts and gastrulating embryos, and in organs like the bladder or the lactating mammary gland, so these transitions may well be happening there too.

For me, this was a great experience. It was very nice to see whether we could push the device to stay stable for long-term experiments, set up multi-position acquisition for a complicated story, and get the microscope to follow single cells in 3D with fast imaging while holding the pressure for so long.

---

*Preprint: [Golde, T., Pensalfini, M., Chahare, N., Roca-Cusachs, P., Wiche, G., Charras, G., Arroyo, M., & Trepat, X. (2025). A keratin bundling transition uncages the nucleus in stretched epithelia. bioRxiv.](https://doi.org/10.1101/2025.08.25.672104)*

*Now published: [Golde, T., Pensalfini, M., Chahare, N., Roca-Cusachs, P., Wiche, G., Charras, G., … & Trepat, X. (2026). Dynamics of supracellular keratin bundling and nuclear uncaging in stretched epithelia. Nature Physics.](https://doi.org/10.1038/s41567-026-03371-8)*
