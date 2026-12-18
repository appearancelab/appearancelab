
---
title: Projects
nav:
  order: 3
---

{% include section.html %}

<style>
.project-row {
  display: flex;
  align-items: center;
  gap: 60px;
  margin: 70px 0;
}

.project-text,
.project-figure {
  flex: 1;
  min-width: 0;
}

.project-text h2 {
  margin-top: 0;
  margin-bottom: 18px;
}

.project-text p {
  line-height: 1.75;
  margin-bottom: 0;
}

.project-placeholder {
  width: 100%;
  aspect-ratio: 4 / 3;
  background: #f2f2f2;
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #888;
  font-size: 0.95rem;
}

.project-figure img {
  width: 100%;
  height: auto;
  display: block;
  border-radius: 8px;
}

/* Clickable project images */

.project-image-link {
  display: block;
  cursor: zoom-in;
  text-decoration: none;
}

.project-image-link img {
  transition: opacity 0.2s ease;
}

.project-image-link:hover img {
  opacity: 0.85;
}

/* Image lightbox */

#project-lightbox {
  position: fixed;
  inset: 0;
  margin: auto;
  width: fit-content;
  height: fit-content;
  max-width: 95vw;
  max-height: 95vh;
  padding: 0;
  border: none;
  background: transparent;
  overflow: visible;
  color: white;
}

#project-lightbox::backdrop {
  background: rgba(0, 0, 0, 0.92);
}

#project-lightbox[open] {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 15px;
}

#project-lightbox-image {
  display: block;
  width: auto;
  height: auto;
  max-width: 90vw;
  max-height: 82vh;
  object-fit: contain;
  border-radius: 4px;
  background: white;
}

#project-lightbox-close {
  position: fixed;
  top: 20px;
  right: 25px;
  width: 45px;
  height: 45px;
  padding: 0;
  border: none;
  background: transparent;
  color: white;
  font-size: 38px;
  line-height: 1;
  cursor: pointer;
}

#project-lightbox-original {
  color: white;
  font-size: 0.9rem;
  text-decoration: underline;
  opacity: 0.85;
}

#project-lightbox-original:hover {
  opacity: 1;
}

@media (max-width: 750px) {
  .project-row,
  .project-row.reverse {
    flex-direction: column;
    gap: 30px;
    margin: 50px 0;
  }

  .project-row.reverse .project-text {
    order: -1;
  }

  #project-lightbox-image {
    max-width: 95vw;
    max-height: 78vh;
  }

  #project-lightbox-close {
    top: 10px;
    right: 10px;
  }
}
</style>


<!-- PROJECT 1: FOVEAL REDUNDANCY MASKING -->

<div class="project-row">

  <div class="project-text">
    <h2>Foveal Redundancy Masking and Alternative Measures Beyond Enumeration</h2>

    <p>
    Redundancy masking refers to a compression of visual information in displays containing repetitive items. It has so far been well characterized in peripheral vision; however, it remains unclear whether it also occurs in foveal vision. More recently, we have aimed to develop alternative ways of measuring redundancy masking beyond explicit number reports. We explore appearance-based and perceptual measures that can reveal information loss.
    </p>
  </div>

  <div class="project-figure">
    <a class="project-image-link"
       href="{{ '/images/foveal_rm_clean.png' | relative_url }}">
      <img src="{{ '/images/foveal_rm_clean.png' | relative_url }}"
           alt="Foveal redundancy masking">
    </a>
  </div>

</div>


<!-- PROJECT 2: NUMEROSITY PERCEPTION -->

<div class="project-row reverse">

  <div class="project-figure">
    <a class="project-image-link"
       href="{{ '/images/numerosity.png' | relative_url }}">
      <img src="{{ '/images/numerosity.png' | relative_url }}"
           alt="Numerosity perception">
    </a>
  </div>

  <div class="project-text">
    <h2>Spatial Constraints on Numerosity Perception</h2>

    <p>
    Humans can rapidly estimate how many objects are present in a scene without explicitly counting. In this project, we ask how interactions between nearby objects shape the number of items that we consciously perceive. Across our studies, we found that arrangements that produced stronger visual interference make displays appear less numerous, from small sets of only a few objects to much larger sets. In particular, numerosity perception shows a radial-tangential anisotropy: objects arranged along the radial direction relative to fixation are perceived as less numerous than objects arranged tangentially.
    </p>

    <p>
      <strong>Relevant papers:</strong><br><br>

      L-Miao, L., Reynvoet, B., &amp; Sayim, B. (2022).
      <a href="https://doi.org/10.1016/j.visres.2022.108130" target="_blank" rel="noopener noreferrer">
      Anisotropic representations of visual space modulate visual numerosity estimation
      </a>.
      <i>Vision Research, 201</i>, 108130.
      <br><br>

      L-Miao, L., Reynvoet, B., &amp; Sayim, B. (2024).
      <a href="https://doi.org/10.1167/jov.24.7.15" target="_blank" rel="noopener noreferrer">
      The radial–tangential anisotropy of numerosity perception
      </a>.
      <i>Journal of Vision, 24</i>(7), 15.
    </p>
  </div>

</div>


<!-- PROJECT 3: POSITIVE AFTERIMAGES -->

<div class="project-row">

  <div class="project-text">
    <h2>Visual Characteristics and Appearance of Positive Afterimages in Human Vision</h2>

    <p>
    Positive afterimages are visual experiences that persist briefly after a bright stimulus has been removed. They can be induced by a high-intensity flash following dark adaptation, creating an achromatic representation of the visual scene that can last for several seconds. The appearance of positive afterimages may also be influenced by higher-order cognitive processes. In this project, we investigate the temporal dynamics and visual characteristics of rod-mediated positive afterimages, and how they are influenced by factors such as visual imagery, stimulus meaningfulness, perceptual grouping, semantic memory, and social context. Using both psychophysical and qualitative methods, we aim to capture and understand how positive afterimages are perceived and experienced, from retinal physiology to phenomenology.
    </p>
  </div>

  <div class="project-figure">
    <div class="project-placeholder">Figure coming soon</div>
  </div>

</div>


<!-- PROJECT 4: SUSTAINABILITY -->

<div class="project-row reverse">

  <div class="project-figure">
    <a class="project-image-link"
       href="{{ '/images/sustainability.png' | relative_url }}">
      <img src="{{ '/images/sustainability.png' | relative_url }}"
           alt="Sustainability">
    </a>
  </div>

  <div class="project-text">
    <h2>Sustainability: Knowledge, Perception, and Behavior</h2>

    <p>
    Sustainability means meeting our needs while causing as little harm to the environment as possible. People differ not only in what they know about sustainability, but also in how that knowledge can be accessed and used when making decisions. In this project, we investigate how people understand the environmental impact of everyday actions, and how these judgments relate to perceptual and cognitive processes. By combining methods from psychophysics with sustainability research, we aim to understand how knowledge about environmental impact is accessed and used to guide behavior.
    </p>
  </div>

</div>


<!-- PROJECT 5: OBJECT KNOWLEDGE -->

<div class="project-row">

  <div class="project-text">
    <h2>Object Knowledge Under Visual Crowding</h2>

    <p>
    Our visual environments are often complex and cluttered, which can challenge the perception of objects. In particular, when objects are seen in the visual periphery and are surrounded by other objects, we experience a phenomenon known as visual crowding, which impairs target identification. The processing of manipulable objects recruits different types of knowledge about their use and interaction. Such knowledge has been shown to influence cognitive processes involved in object perception, including object categorization, but only in relatively simple visual settings. It remains unclear whether these representations can also influence lower-level processes involved in object identification, and whether they may therefore help us identify objects in visually complex environments, particularly under visual crowding.
    </p>
  </div>

  <div class="project-figure">
    <div class="project-placeholder">Figure coming soon</div>
  </div>

</div>


<!-- IMAGE LIGHTBOX -->

<dialog id="project-lightbox" aria-label="Enlarged project image">

  <button id="project-lightbox-close"
          type="button"
          aria-label="Close image"
          autofocus>
    &times;
  </button>

  <img id="project-lightbox-image" alt="">

  <a id="project-lightbox-original"
     target="_blank"
     rel="noopener noreferrer">
    View full resolution
  </a>

</dialog>


<script>
(function () {
  const lightbox = document.getElementById("project-lightbox");
  const lightboxImage = document.getElementById("project-lightbox-image");
  const closeButton = document.getElementById("project-lightbox-close");
  const originalLink = document.getElementById("project-lightbox-original");

  document.querySelectorAll(".project-image-link").forEach(function (link) {
    link.addEventListener("click", function (event) {

      if (typeof lightbox.showModal !== "function") {
        return;
      }

      event.preventDefault();

      const image = link.querySelector("img");

      lightboxImage.src = link.href;
      lightboxImage.alt = image.alt;
      originalLink.href = link.href;

      lightbox.showModal();
    });
  });

  closeButton.addEventListener("click", function () {
    lightbox.close();
  });

  lightbox.addEventListener("click", function (event) {
    if (event.target === lightbox) {
      lightbox.close();
    }
  });

  lightbox.addEventListener("close", function () {
    lightboxImage.removeAttribute("src");
    originalLink.removeAttribute("href");
  });

})();
</script>
