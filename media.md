---
layout: default
title: media
description: Representative images from my life
permalink: /media/
images:
  - src: /assets/img/meinlab2024.JPG
    caption: In the lab
  - src: /assets/img/h5-bx-sm-sx.gif
    caption: Agent-based simulation
  - src: /assets/img/meatpintofscience.jpg
    caption: Pint of Science talk
  - src: /assets/img/meme2024.jpg
    caption: In the chicken lab
  - src: /assets/img/failuremonument.jpg
    caption: Monument to failure
  - src: /assets/img/organicorigami.jpg
    caption: Organic Origami
  - src: /assets/img/bcc1.jpg
    caption: Biennal round table
  - src: /assets/img/meinmicroscope.gif
    caption: Me, 50 µm
  - src: /assets/img/phddefense.jpg
    caption: PhD defence
  - src: /assets/img/thesiscover.jpg
    caption: Thesis cover
  - src: /assets/img/1702570033758.jpg
    caption: A=A, B=B
  - src: /assets/img/GBFPAUbX0AAyBXM.jpg
    caption: On loan to A=A, B=B
  - src: /assets/img/pfm1.jpg
    caption: Folding the monument
  - src: /assets/img/pfm2.jpg
    caption: People's Friendship Monument
  - src: /assets/img/image1117_dresden.jpg
    caption: DPG, Dresden
  - src: /assets/img/misti.jpg
    caption: Microfluidics
  - src: /assets/img/firenze.jpg
    caption: Florence
  - src: /assets/img/v1h64o.jpg
    caption: Origami cat
  - src: /assets/img/catcat.jpg
    caption: SCB talk, Barcelona
  - src: /assets/img/mewithme.jpg
    caption: Me, me, me
  - src: /assets/img/IMG_20230110_202613.jpg
    caption: Origami dog
  - src: /assets/img/IMG_20230221_185347.jpg
    caption: Paper blastocyst
  - src: /assets/img/birdsandboats.jpg
    caption: Cranes and boats
  - src: /assets/img/epimechfc.png
    caption: EpiMechFC
  - src: /assets/img/meatmuseum.jpg
    caption: Crumplings
  - src: /assets/img/roseinapot.jpg
    caption: Rose in a pot
  - src: /assets/img/pear.jpg
    caption: Eat the pear
  - src: /assets/img/rosalind.jpg
    caption: Rosalind Franklin
  - src: /assets/img/ricardo.jpg
    caption: Richard Feynman
  - src: /assets/img/lizard.jpg
    caption: Lizard bite force
  - src: /assets/img/smallelephant.jpg
    caption: Little elephant
  - src: /assets/img/lions.jpg
    caption: Lion in a box
  - src: /assets/img/btechmachine.jpg
    caption: B.Tech machine
---
<div class="gallery">
  {% for image in page.images %}
    <div class="gallery-item">
      <a href="{{ site.baseurl }}{{ image.src }}">
        <img src="{{ site.baseurl }}{{ image.src }}" alt="{{ image.caption }}" loading="lazy" />
      </a>
    </div>
  {% endfor %}
</div>

<dialog id="viewer">
  <button class="viewer-close" aria-label="Close">✕</button>
  <img src="" alt="" />
  <p class="viewer-caption"></p>
</dialog>

<script>
  // Open a gallery image full size in a dialog; Esc, ✕ or a click outside closes it.
  const viewer = document.getElementById('viewer');
  const viewerImg = viewer.querySelector('img');
  const viewerCaption = viewer.querySelector('.viewer-caption');

  document.querySelectorAll('.gallery-item a').forEach(link => {
    link.addEventListener('click', event => {
      event.preventDefault();
      const caption = link.querySelector('img').alt;
      viewerImg.src = link.href;
      viewerImg.alt = caption;
      viewerCaption.textContent = caption;
      viewer.showModal();
    });
  });

  viewer.querySelector('.viewer-close').addEventListener('click', () => viewer.close());
  viewer.addEventListener('click', event => {
    if (event.target === viewer) viewer.close();
  });
</script>

<style>
  .gallery {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 10px;
  }

  .gallery-item {
    margin: 0;
  }

  .gallery-item a {
    display: block;
    overflow: hidden;
  }

  .gallery-item img {
    display: block;
    width: 100%;
    height: auto;
    aspect-ratio: 1/1;
    object-fit: cover;
    transition: transform 0.5s ease-in-out;
  }

  .gallery-item:hover img {
    transform: scale(1.1);
  }

  #viewer {
    max-width: 90vw;
    max-height: 90vh;
    padding: 0;
    border: none;
    background: none;
    overflow: visible;
  }

  #viewer img {
    display: block;
    max-width: 90vw;
    max-height: 80vh;
    margin: 0 auto;
    opacity: 1; /* simple.css dims images in dark mode; not needed on the dark backdrop */
  }

  #viewer::backdrop {
    background: rgba(0, 0, 0, 0.85);
    opacity: 1;
  }

  .viewer-caption {
    margin: 0.5rem 0 0;
    text-align: center;
    color: #ddd;
  }

  .viewer-close {
    position: absolute;
    top: -2.2rem;
    right: 0;
    margin: 0;
    padding: 0.2rem 0.5rem;
    background: none;
    border: none;
    color: #ddd;
    font-size: 1.3rem;
    cursor: pointer;
  }
</style>
