+++
title = "DASI: Diagnostic Aid for Skeletal Injuries"
description = "Three-week summer AI Camp computer vision project using YOLO object detection to assist in identifying bone fractures in X-rays."
weight = 4
+++

<a href="/projects/" style="float: right; font-size: 0.875rem; margin:0;">← Back to Projects</a>

![DASI X-Ray Fracture Detection Demo](/img/projects/dasi/thumbnail.png)

<small>AI Camp (Summer 2022)<br>Team Member — Data & Front-End Development<br>Summer 2022</small>

Built a computer vision web prototype over a three-week summer program using YOLO object detection to highlight potential bone fractures and metal rod implants on skeletal X-rays as a diagnostic aid. Contributed to dataset collection, bounding-box annotation and augmentation in Roboflow, and front-end web development.

• **Data Pipeline & Augmentation:** Sourced initial X-ray images and expanded a ~400-image set to ~1,200 images in Roboflow using bounding-box labeling and augmentations (flips, rotations, translations, blur, and noise) to handle noisy scans and limited training data.

• **Model Training & Web Deployment:** Trained a YOLO object detection model across multiple iterations to localize fractures and metal rod regions, then integrated it with an HTML/CSS/Bootstrap and Flask web interface.

• **Key Takeaway:** Small medical imaging datasets quickly cause false positives and false negatives—highlighting the importance of clean labeled data, non-fracture baseline examples, and human-in-the-loop verification.

<style>
.dasi-grid {
  display: grid;
  grid-template-columns: repeat(6, 1fr);
  grid-auto-rows: 150px;
  gap: 12px;
  margin: 1.25rem 0 2rem;
}

.dasi-grid button {
  min-width: 0;
  padding: 0;
  border: 0;
  border-radius: 0px;
  overflow: hidden;
  background: #111;
  cursor: zoom-in;
}

.dasi-grid button:nth-child(6n + 1) { grid-column: span 3; grid-row: span 2; }
.dasi-grid button:nth-child(6n + 2) { grid-column: span 3; }
.dasi-grid button:nth-child(6n + 3) { grid-column: span 3; }
.dasi-grid button:nth-child(6n + 4) { grid-column: span 2; }
.dasi-grid button:nth-child(6n + 5) { grid-column: span 2; }
.dasi-grid button:nth-child(6n)   { grid-column: span 2; }

.dasi-grid img {
  width: 100%;
  height: 100%;
  display: block;
  object-fit: cover;
  transition: transform 180ms ease;
}

.dasi-grid button:hover img { transform: scale(1.035); }

.dasi-lightbox {
  width: min(92vw, 1400px);
  max-height: 92vh;
  padding: 0;
  border: 0;
  border-radius: 12px;
  background: #111;
  overflow: hidden;
}

.dasi-lightbox::backdrop { background: rgba(0, 0, 0, 0.88); }

.dasi-lightbox img {
  width: 100%;
  max-height: 92vh;
  display: block;
  object-fit: contain;
}

.dasi-lightbox-close {
  position: fixed;
  top: 18px;
  right: 18px;
  width: 42px;
  height: 42px;
  border: 0;
  border-radius: 50%;
  background: rgba(0, 0, 0, 0.72);
  color: white;
  font-size: 28px;
  line-height: 42px;
  cursor: pointer;
}

@media (max-width: 640px) {
  .dasi-grid { grid-template-columns: repeat(2, 1fr); grid-auto-rows: 170px; }
  .dasi-grid button { grid-column: span 1 !important; grid-row: span 1 !important; }
  .dasi-grid button:nth-child(3n + 1) { grid-row: span 2 !important; }
}
</style>

<div class="dasi-grid" id="dasi-grid" aria-label="DASI project image gallery"></div>

<dialog class="dasi-lightbox" id="dasi-lightbox">
  <button class="dasi-lightbox-close" type="button" aria-label="Close enlarged image">×</button>
  <img id="dasi-lightbox-image" alt="Enlarged DASI project image">
</dialog>

<script>
(function () {
  const grid = document.getElementById('dasi-grid');
  const dialog = document.getElementById('dasi-lightbox');
  const enlarged = document.getElementById('dasi-lightbox-image');
  const closeButton = dialog.querySelector('.dasi-lightbox-close');

  function addImage(src, alt) {
    const button = document.createElement('button');
    button.type = 'button';
    button.setAttribute('aria-label', 'Expand ' + alt);

    const image = document.createElement('img');
    image.src = src;
    image.alt = alt;
    image.loading = 'lazy';

    button.appendChild(image);
    button.addEventListener('click', function () {
      enlarged.src = src;
      enlarged.alt = alt;
      dialog.showModal();
    });
    grid.appendChild(button);
  }

  function openLightboxFromHash() {
    if (location.hash.indexOf('#dasi-image-') === 0) {
      const item = grid.querySelector('[data-id="' + CSS.escape(location.hash.slice(12)) + '"]');
      if (item) item.click();
    }
  }

  const imageExtensions = /\.(avif|gif|jpe?g|png|webp)$/i;

  const images = [
    '/img/projects/dasi/grid/compound-fracture-2022-11-01-09-26-45-utc-scaled.jpg',
    '/img/projects/dasi/grid/fract1.jpg',
    '/img/projects/dasi/grid/fract4.jpg',
    '/img/projects/dasi/grid/FractureImg2.png',
    '/img/projects/dasi/grid/FractureImg3.png',
    '/img/projects/dasi/grid/images.jpg'
  ];

  images.forEach(function (src, index) {
    addImage(src, 'DASI project image ' + (index + 1));
  });
  openLightboxFromHash();

  closeButton.addEventListener('click', function () { dialog.close(); });
  dialog.addEventListener('click', function (event) {
    if (event.target === dialog) dialog.close();
  });
})();
</script>

## Links

[GitHub Repository↗](https://github.com/dhruvjwc24/SC22-BatchB-GoldenGorillas-DASI)
[Project Demo Video↗](http://www.youtube.com/watch?v=9HHTdjsNw5k)
