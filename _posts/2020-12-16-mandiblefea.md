---
layout: post
title: Cutting mechanics of wood by beetle larval mandibles
date: 2020-12-16
tags: notes
authors:
  - name: Nimesh R. Chahare
    url: "https://nchahare.github.io"
    affiliations:
      name: Indian Institute of Science, Bengaluru

---

The larva of the coffee wood stem borer (*Xylotrechus quadripes*) spends its life tunnelling through the stems of coffee plants. Inside the wood it is hidden from its natural enemies and has a food source almost to itself, which is why it is one of the most destructive pests of coffee plantations. All of that tunnelling is done with a pair of tiny mandibles. How does something so small cut through wood so well?

I was a master's student in Prof. Namrata Gundiah's lab at IISc while Lakshminath Kundanati was leading this study. We were characterising the larval mandible in detail: its shape with scanning electron microscopy and microtomography, its composition with X-ray microanalysis, its mechanical properties with nanoindentation, and the properties of the wood it cuts through.

To understand how the mandible actually holds up while cutting, we needed someone to do the finite element modelling. I was asked to take it on, and I was happy to say yes. I did all of the finite element work, and I was also there for the experiments as they were carried out, so I got to see the whole study come together.

We found that the mandible is a carefully built tool. Its cutting edge is highly curved, with a tip only about 0.5 micron sharp. Inside, there is a conical hollow that takes up roughly half of the mandible's volume, which makes it light. And the cutting edges contain zinc, which makes them harder.

<div class="row justify-content-sm-center">
{% include figure.html path="assets/img/fea11.jpg" alt="Scanning electron micrographs of the coffee wood stem borer larval mandible and its cutting edge" caption="Scanning electron micrographs of the mandible. A: the curved cutting parts at the tip. B: side view of the cutting edge. C: close-up of the edge, with a tip sharpness of about 0.5 micron." %}
</div>

My job was to turn those measurements into a mechanical model. I started from the microtomography data: at different heights from the base to the tip of the mandible, I traced its outline as splines, and joined them into a 3D geometry that kept the hollow inside. I then meshed this geometry, divided it into base, intermediate and tip regions, and gave it the material properties measured by nanoindentation.

A real mandible is held by muscles and turns about a hinge, and there is more than one reasonable way to represent that in a model. So I ran three versions. In the fully pinned case, the whole base of the mandible was held fixed. In the semi pinned case, only the surfaces where the adductor and abductor muscles attach were held fixed. In the pivot case, the mandible was free to rotate about its hinge axis, driven at the adductor muscle attachment. Comparing the three told us which results depend on how the mandible is held, and which do not.

<div class="row justify-content-sm-center">
{% include figure.html path="assets/img/fea1.jpg" alt="3D reconstruction, mesh and boundary conditions of the mandible finite element model" caption="From microtomography to model. A: splines traced from the microCT data at different heights. B: the reconstructed 3D geometry, with a solid section near the tip (plane 1) and a hollow section (plane 2). C: the meshed model, divided into tip (blue), intermediate (red) and base (green) regions. D–F: the pivot, semi pinned and fully pinned boundary conditions." %}
</div>

The simulations showed that the tip, which is the part that does the cutting, behaved almost the same in all three cases: its stresses barely changed with the boundary condition, and the highest stress, about 155 MPa, was on the back surface. The differences showed up at the base instead. Near the muscle attachments, the stresses depended strongly on how the mandible was held, and in the pivot case the stresses on the front surface near the base were about five times higher than in the other two.

The model also showed that the hollow sits in just the right place. It runs from about 165 μm behind the tip down to the base, and lines up with the regions where the stress on the front and back surfaces stays below about 90 MPa. Material is missing exactly where it is least needed, which keeps the mandible light without making it weak at the tip.

<div class="row justify-content-sm-center">
{% include figure.html path="assets/img/fea2.jpg" alt="von Mises stress maps on the mandible for the three boundary conditions" caption="von Mises stresses on the back, midsection, front and base surfaces of the mandible for the A) fully pinned, B) semi pinned and C) pivot boundary conditions." %}
</div>

Put together with the rest of the study, the picture is of a mandible that is sharp, hardened with zinc, and hollowed out where it can afford to be. Our scaling model of two indenters cutting through wood showed how the larva can also control the size of the chips it produces, by changing the distance between its two cutting edges, so that they are small enough to swallow.

Designs like this could inspire new boring and cutting tools. And because zinc matters so much to the cutting edge, zinc chelators might one day help control the pest itself.

For me, this project was a great opportunity. I had learned the finite element method in a course, and here was a chance to apply it to a real problem, on a structure shaped by nature rather than by an engineer. It was also my first exposure to 3D imaging, and turning microtomography data into a working model taught me a lot. And because I was around for the experiments, I got to see how a scanning electron microscope works, and how nanoindentation can measure the properties of something as small as the tip of a mandible.

Thanks to Lakshminath for trusting me with the finite element work, and to Prof. Gundiah, my master's thesis advisor, for having me in her lab.

---

*Read the paper: [Kundanati, L., Chahare, N. R., Jaddivada, S., Karkisaval, A. G., Sridhar, R., Pugno, N. M., & Gundiah, N. (2020). Cutting mechanics of wood by beetle larval mandibles. Journal of the Mechanical Behavior of Biomedical Materials, 112, 104027](https://www.sciencedirect.com/science/article/abs/pii/S1751616120305786?via%3Dihub).*
