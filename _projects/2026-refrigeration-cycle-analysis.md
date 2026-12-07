---
layout: analysis
title: Refrigeration Cycle Analysis
description: Class Project for Thermodynamics
technologies:
  - None
featured: true   # change to true to always show this project on your home page
image: /assets/images/radio-machine-cad.jpg
imagealt: Line-art CAD drawing of a vintage tabletop radio, with four vacuum tubes and a tuning coil mounted above the dial and speaker grilles
---

<a href="{{ '/' | relative_url }}"
   style="display: inline-block;
          margin: 20px 0;
          color: #555;
          font-size: 16px;
          text-decoration: none;">
  &larr; Back to Projects
</a>

<div style="text-align: center; margin: 40px auto; max-width: 750px;">
  <h1 style="font-size: 32px; margin-bottom: 12px;">
    Refrigeration Cycle Analysis
  </h1>
  <p style="font-size: 18px; color: #666;">
    Thermodynamic Evaluation of the Effects of Replacing
    the Refrigerant in a Simplified Refrigeration Cycle
  </p>
  <p style="font-size: 14px; color: #888;">
    Mechanical Engineering | Fall 2026
  </p>
  <hr>
</div>

<div id="pdf-container"></div>

<style>
#pdf-container {
  max-width: 850px;
  width: 100%;
  margin: 30px auto;
}

#pdf-container canvas {
  display: block;
  width: 100%;
  height: auto;
  margin: 0;
  padding: 0;
  border: none;
}
</style>

<script type="module">
import * as pdfjsLib from
'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/4.10.38/pdf.min.mjs';

pdfjsLib.GlobalWorkerOptions.workerSrc =
'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/4.10.38/pdf.worker.min.mjs';

const pdf = await pdfjsLib.getDocument(
  "{{ '/assets/ThermoPortfolioProject.pdf' | relative_url }}"
).promise;

const container =
  document.getElementById('pdf-container');

for (let i = 1; i <= pdf.numPages; i++) {
  const page = await pdf.getPage(i);
  const viewport = page.getViewport({scale: 2});

  const temp = document.createElement('canvas');
  temp.width = viewport.width;
  temp.height = viewport.height;

  const ctx = temp.getContext('2d');

  await page.render({
    canvasContext: ctx,
    viewport: viewport
  }).promise;

  const pixels = ctx.getImageData(
    0, 0, temp.width, temp.height
  ).data;

  let top = temp.height;
  let bottom = 0;

  for (let y = 0; y < temp.height; y++) {
    for (let x = 0; x < temp.width; x++) {
      const p = (y * temp.width + x) * 4;

      if (pixels[p] < 240 ||
          pixels[p+1] < 240 ||
          pixels[p+2] < 240) {
        top = Math.min(top, y);
        bottom = Math.max(bottom, y);
        break;
      }
    }
  }

  if (bottom < top) continue;

  const padding = 20;
  top = Math.max(0, top - padding);
  bottom = Math.min(temp.height - 1, bottom + padding);

  const canvas = document.createElement('canvas');
  canvas.width = temp.width;
  canvas.height = bottom - top + 1;

  canvas.getContext('2d').drawImage(
    temp, 0, top, temp.width, canvas.height,
    0, 0, canvas.width, canvas.height
  );

  container.appendChild(canvas);
}
</script>