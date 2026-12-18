
---
title: Projects
permalink: /projects/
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

/* CSS-only lightbox */

.project-zoom {
  display: block;
  cursor: zoom-in;
}

.project-zoom img {
  cursor: zoom-in;
}

a.project-lightbox {
  display: none;
  position: fixed;
  inset: 0;
  z-index: 99999;
  background: rgba(0, 0, 0, 0.92);
  align-items: center;
  justify-content: center;
  padding: 30px;
  box-sizing: border-box;
  cursor: zoom-out;
  text-decoration: none;
}

a.project-lightbox:target {
  display: flex;
}

.project-lightbox img {
  display: block;
  width: auto;
  height: auto;
  max-width: 92vw;
  max-height: 90vh;
  object-fit: contain;
  background: white;
  border-radius: 4px;
}

.project-lightbox-close {
  position: absolute;
  top: 20px;
  right: 30px;
  color: white;
  font-size: 40px;
  line-height: 1;
}

@media (max-width: 750px) {
  .project-row,
  .project-row.reverse {
    flex-direction: column;
    gap: 30px;
    margin: 50px 0;
  }
}
</style>


<div class="project-row">

  <div class="project-text">
    <h2>Foveal Redundancy Masking and Alternative Measures Beyond Enumeration</h2>

    <p>
    Redundancy masking refers to a compression of visual information in displays containing repetitive items. It has so far been well characterized in peripheral vision; however, it remains unclear whether it also occurs in foveal vision. More recently, we have aimed to develop alternative ways of measuring redundancy masking beyond explicit number reports. We explore appearance-based and perceptual measures that can reveal information loss.
    </p>
  </div>

  <div class="project-figure">
    <a href="#zoom-rm" class="project-zoom" id="thumb-rm" aria-label="Enlarge foveal redundancy masking figure">
      <img src="{{ '/images/foveal_rm_clean.png' | relative_url }}" alt="Foveal redundancy masking">
    </a>
  </div>

</div>


<div class="project-row reverse">

  <div class="project-figure">
    <div class="project-placeholder">Figure coming soon</div>
  </div>

  <div class="project-text">
    <h2>Visual Characteristics and Appearance of Positive Afterimages in Human Vision</h2>

    <p>
    Positive afterimages are visual experiences that persist briefly after a bright stimulus has been removed. They can be induced by a high-intensity flash following dark adaptation, creating an achromatic representation of the visual scene that can last for several seconds. The appearance of positive afterimages may also be influenced by higher-order cognitive processes. In this project, we investigate the temporal dynamics and visual characteristics of rod-mediated positive afterimages, and how they are influenced by factors such as visual imagery, stimulus meaningfulness, perceptual grouping, semantic memory, and social context. Using both psychophysical and qualitative methods, we aim to capture and understand how positive afterimages are perceived and experienced, from retinal physiology to phenomenology.
    </p>
  </div>

</div>


<div class="project-row">

  <div class="project-text">
    <h2>Spatial Constraints on Numerosity Perception</h2>

    <p>
    Humans can rapidly estimate how many objects are present in a scene without explicitly counting. In this project, we ask how interactions between nearby objects shape the number of items that we consciously perceive. Across our studies, we found that arrangements that produced stronger visual interference make displays appear less numerous, from small sets of only a few objects to much larger sets. In particular, numerosity perception shows a radial-tangential anisotropy: objects arranged along the radial direction relative to fixation are perceived as less numerous than objects arranged tangentially.
    </p>

    <p>
      <strong>Relevant papers:</strong><br><br>

      L-Miao, L., Reynvoet, B., & Sayim, B. (2022).
      <a href="https://doi.org/10.1016/j.visres.2022.108130" target="_blank">
      Anisotropic representations of visual space modulate visual numerosity estimation
      </a>.
      <i>Vision Research, 201</i>, 108130.
      <br><br>

      L-Miao, L., Reynvoet, B., & Sayim, B. (2024).
      <a href="https://doi.org/10.1167/jov.24.7.15" target="_blank">
      The radial–tangential anisotropy of numerosity perception
      </a>.
      <i>Journal of Vision, 24</i>(7), 15.
    </p>
  </div>

  <div class="project-figure">
    <img src="{{ '/images/numerosity.png' | relative_url }}" alt="Numerosity perception">
  </div>

</div>


<div class="project-row reverse">

  <div class="project-figure">
    <img src="{{ '/images/sustainability.png' | relative_url }}" alt="Sustainability">
  </div>

  <div class="project-text">
    <h2>Sustainability: Knowledge, Perception, and Behavior</h2>

    <p>
    Sustainability means meeting our needs while causing as little harm to the environment as possible. People differ not only in what they know about sustainability, but also in how that knowledge can be accessed and used when making decisions. In this project, we investigate how people understand the environmental impact of everyday actions, and how these judgments relate to perceptual and cognitive processes. By combining methods from psychophysics with sustainability research, we aim to understand how knowledge about environmental impact is accessed and used to guide behavior.
    </p>
  </div>

</div>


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


<a href="#thumb-rm" class="project-lightbox" id="zoom-rm" aria-label="Close enlarged image">
  <span class="project-lightbox-close">&times;</span>
  <img src="{{ '/images/foveal_rm_clean.png' | relative_url }}" alt="Foveal redundancy masking">
</a>
