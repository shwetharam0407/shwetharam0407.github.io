---
layout: about
permalink: /
title: <strong>Shwetha</strong> Ram
description: 

profile:
  align: left
  image: profile_pic.jpg
  image_full: profile_pic_fullres.jpg
  role: Senior Applied Scientist · Adobe
  tagline: Multimodal foundation models · Agentic reasoning · Generative AI
  address: >

news: false  # News is placed manually below the bio
social: true
---

Hi! I’m a research scientist and engineer focused on multimodal foundation models, with experience spanning large-scale model training, post-training, and agentic reasoning across multimodal understanding and generation. I’m passionate about advancing AI to scale human potential and unlock new possibilities.

I’m currently a Senior Applied Scientist at Adobe, where I lead research and development in agentic reasoning for enterprise media intelligence. Previously, I was an Applied Scientist at Amazon, where I worked across foundation model development, spanning multimodal data, mid-training, post-training, and evaluation for [Rufus](https://www.aboutamazon.com/news/retail/amazon-rufus), Amazon’s conversational shopping assistant, as well as [M5 foundation models](https://www.youtube.com/watch?v=jrFvOYG6T_s) for video understanding and image generation. I also contributed to perception for [Scout](https://www.aboutamazon.com/news/transportation/meet-scout), Amazon’s autonomous sidewalk delivery robot, and developed synthetic data pipelines at Amazon Lab126. Before Amazon, I was part of the Image Technology Incubation team at [Dolby Laboratories](https://www.dolby.com/us/en/index.html), where I explored emerging opportunities for Dolby in AR, VR, and immersive media technologies.

I completed my graduate studies at the [Four Eyes Lab](https://ilab.cs.ucsb.edu) at UC Santa Barbara, advised by [Matthew Turk](https://sites.cs.ucsb.edu/~mturk/), and my bachelor’s degree at the [National Institute of Technology Karnataka (NITK), Surathkal, India](https://www.nitk.ac.in).

I’m a Carnatic vocalist, a disciple of [Dr. T S Sathyavathi](https://www.tssathyavathi.com) and an [IndianRaga](https://indianraga.com/) Fellow. You can find some of my music on my [YouTube channel](https://www.youtube.com/channel/UCuuV_zFg_JzugBpUzIW7RPg). I also do some amateur astronomy with [SJAA](https://www.sjaa.net).

{% include news.html %}

## Selected Industry Work
{: #industry}

<div class="tiles">
  <figure class="tile">
    <div class="tile-media">
      <img src="{{ '/assets/img/teasers/amazon-rufus-full.jpg' | prepend: site.baseurl }}" alt="The Amazon app's navigation bar with the Rufus button and an Ask Rufus search box" loading="lazy">
    </div>
    <figcaption><span>Rufus: Amazon Conversational Shopping Assistant (now Alexa)</span></figcaption>
  </figure>
  <figure class="tile">
    <div class="tile-media">
      <video autoplay muted loop playsinline preload="auto" poster="{{ '/assets/img/teasers/amazon-lifestyle-poster.jpg' | prepend: site.baseurl }}" aria-label="Catalog images of a coffee table, then generated lifestyle images of the same table in living rooms">
        <source src="{{ '/assets/img/teasers/amazon-lifestyle.mp4' | prepend: site.baseurl }}" type="video/mp4">
      </video>
    </div>
    <figcaption><span>Non-Lifestyle to Lifestyle Images for Amazon Products</span></figcaption>
  </figure>
  <figure class="tile">
    <div class="tile-media">
      <img src="{{ '/assets/img/teasers/amazon-scout.jpg' | prepend: site.baseurl }}" alt="Shwetha with Amazon Scout, a blue Prime-branded six-wheeled delivery robot" loading="lazy">
    </div>
    <figcaption><span>Scout: Autonomous Delivery Robot</span></figcaption>
  </figure>
  <figure class="tile">
    <div class="tile-media">
      <video autoplay muted loop playsinline preload="auto" poster="{{ '/assets/img/teasers/amazon-video-previews-poster.jpg' | prepend: site.baseurl }}" aria-label="Video previews playing in Amazon search results">
        <source src="{{ '/assets/img/teasers/amazon-video-previews.mp4' | prepend: site.baseurl }}" type="video/mp4">
      </video>
    </div>
    <figcaption><span>Video Previews in Amazon Search</span></figcaption>
  </figure>
  <figure class="tile">
    <div class="tile-media">
      <video autoplay muted loop playsinline preload="auto" poster="{{ '/assets/img/teasers/amazon-face-augmentations-poster.jpg' | prepend: site.baseurl }}" aria-label="Original and synthetically augmented faces side by side: forehead occlusion, glasses, beard and makeup">
        <source src="{{ '/assets/img/teasers/amazon-face-augmentations.mp4' | prepend: site.baseurl }}" type="video/mp4">
      </video>
    </div>
    <figcaption><span>Generative Image Synthesis to Train Robust Face Recognition</span></figcaption>
  </figure>
  <figure class="tile">
    <div class="tile-media tile-media-dark">
      <video autoplay muted loop playsinline preload="auto" poster="{{ '/assets/img/teasers/novel-view-synthesis-poster.jpg' | prepend: site.baseurl }}" aria-label="Real-time novel view synthesis of a classroom scene as the viewpoint moves">
        <source src="{{ '/assets/img/teasers/novel-view-synthesis.mp4' | prepend: site.baseurl }}" type="video/mp4">
      </video>
    </div>
    <figcaption><span>Novel View Synthesis</span></figcaption>
  </figure>
</div>

<style>
  .tiles { display: flex; flex-wrap: wrap; justify-content: center; gap: 24px 20px; margin: 1rem 0 2.5rem; }
  .tile { margin: 0; width: calc((100% - 40px) / 3); }
  .tile-media { aspect-ratio: 1 / 1; border: 1px solid var(--border); border-radius: 8px; overflow: hidden; background: #fff; }
  .tile-media img, .tile-media video { width: 100%; height: 100%; object-fit: contain; display: block; }
  .tile-media-dark { background: #000; }
  .tile figcaption { margin-top: 8px; font-size: 0.9em; font-weight: 600; line-height: 1.35; }
  @media (max-width: 600px) { .tile { width: 100%; } }
</style>

## Research
{: #research}

### Selected Publications
{: #publications}

{% include paper_cards.html %}

### Patents
{: #patents}

- **Systems for Incorporating Objects into Background Images**  
  D. Qi, **S. Ram**, H. Ding, R. Meng, C. Chen, T. Neiman  
  [US 12,602,851 B1](https://patents.google.com/patent/US12602851B1), 2026

- **Multi-Resolution Multi-View Video Rendering**  
  H. Lakshman, W. Jia, J. Chao, **S. Ram**, D. Baricevic, A. Ninan  
  [US 11,375,178 B2](https://patents.google.com/patent/US11375178B2), 2022 · [US 11,849,104 B2](https://patents.google.com/patent/US11849104B2), 2023

- **Representing Volumetric Video in Saliency Video Streams**  
  A. Ninan, **S. Ram**, G. J. Ward, D. Baricevic, V. Kamarshi  
  [WO 2021/257690 A1](https://patents.google.com/patent/WO2021257690A1), 2021 · [EP 4165877 A1](https://patents.google.com/patent/EP4165877A1), 2023 · [US 2023/0215129 A1](https://patents.google.com/patent/US20230215129A1), 2023

- **Subject-Specific Contextualization Using Text-to-Image Diffusion Models and Iterative Image Refinements**  
  **S. Ram**, Q. Feng, T. Neiman, S. Tran  
  US Patent Application 18/609,906

## Other Fun Projects
{: #fun-projects}

<div class="papers">
  <div class="paper">
    <a class="fun-media fun-media-reel" href="https://www.instagram.com/p/DPSneJvEb-n/" target="_blank" rel="noopener" title="Watch the full reel on Instagram">
      <video autoplay muted loop playsinline preload="auto" poster="{{ '/assets/img/teasers/mahishasura-poster.jpg' | prepend: site.baseurl }}" aria-label="Mahishasura Mardini reel preview">
        <source src="{{ '/assets/img/teasers/mahishasura-clip.mp4' | prepend: site.baseurl }}" type="video/mp4">
      </video>
    </a>
    <div class="paper-body">
      <div class="paper-title">Mahishasura Mardini</div>
      <div class="paper-authors"><i class="fas fa-eye" aria-hidden="true"></i> 11k+ views</div>
      <div class="paper-links"><a href="https://www.instagram.com/p/DPSneJvEb-n/" target="_blank" rel="noopener">Watch the reel on Instagram</a></div>
      <div class="paper-authors fun-desc">A music video with generative AI visuals, set to a Carnatic track I sang. Built with an ensemble workflow: Nano Banana for posed images and character consistency, GPT Image for text, Kling AI for video from start and end frames, and an old-school video editor to assemble everything and sync it to the music. A fun way to explore the boundaries of creative AI.</div>
    </div>
  </div>

  <div class="paper">
    <div class="fun-media fun-media-reel fun-media-light">
      <video autoplay muted loop playsinline preload="auto" poster="{{ '/assets/img/teasers/eye2eye.jpg' | prepend: site.baseurl }}" aria-label="Eye2Eye poster panels: problem, solution and approach">
        <source src="{{ '/assets/img/teasers/eye2eye.mp4' | prepend: site.baseurl }}" type="video/mp4">
      </video>
    </div>
    <div class="paper-body">
      <div class="paper-title">Correct Perspective Video Conferencing <small class="title-small">to help you see</small> Eye2Eye</div>
      <div class="paper-links fun-award">Led the team that won Innovation Leadership Award and Field of Dreams Peer Award at Dolby IdeaQuest 2018</div>
      <div class="paper-authors fun-desc">Your eye on the other participant's screen is your camera. Virtual camera views are synthesized from the reference camera views on the edges of the screen, so participants can make eye contact.</div>
    </div>
  </div>

  <div class="paper">
    <div class="fun-media video-embed"><iframe src="https://www.youtube.com/embed/W5N8NN2mEcg?autoplay=1&mute=1&loop=1&playlist=W5N8NN2mEcg&controls=0&modestbranding=1&playsinline=1&rel=0" title="Virtual Percussion for Bharatanatyam" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen loading="lazy"></iframe></div>
    <div class="paper-body">
      <div class="paper-title">Virtual Percussion for Bharatanatyam</div>
      <div class="paper-links"><a href="https://www.youtube.com/watch?v=W5N8NN2mEcg" target="_blank" rel="noopener">YouTube</a></div>
      <div class="paper-authors fun-desc">A system that tracks the footwork of a Bharatanatyam dancer using a Kinect and plays back matching Mridangam sounds. A fun project from my sophomore-year internship at the Computer Vision and Artificial Intelligence Lab, Indian Institute of Science.</div>
    </div>
  </div>

  <div class="paper">
    <div class="fun-media video-embed"><iframe src="https://www.youtube.com/embed/dLbjyZXyC9M?autoplay=1&mute=1&loop=1&playlist=dLbjyZXyC9M&controls=0&modestbranding=1&playsinline=1&rel=0" title="Projector-Camera Display System" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen loading="lazy"></iframe></div>
    <div class="paper-body">
      <div class="paper-title">Projector-Camera Display System</div>
      <div class="paper-links"><a href="https://www.youtube.com/watch?v=dLbjyZXyC9M" target="_blank" rel="noopener">YouTube</a></div>
      <div class="paper-authors fun-desc">A projector-camera system that uses Kinect depth sensing to track multiple displays in real time and dynamically project appropriate content onto each display. Developed during my Indian Academy of Sciences Summer Research Fellowship.</div>
    </div>
  </div>
</div>

<style>
  .fun-media { width: 300px; border-radius: 8px; overflow: hidden; border: 1px solid var(--border); background: #000; }
  .video-embed { position: relative; aspect-ratio: 16 / 9; }
  .video-embed iframe { position: absolute; inset: 0; width: 100%; height: 100%; }
  .fun-desc { margin-top: 10px; }
  .fun-media-light { background: #fff; }
  .fun-media-img { display: block; height: 200px; background: #fff; }
  .fun-media-img img { width: 100%; height: 100%; object-fit: contain; display: block; }
  .fun-media-tall { height: 300px; }
  .fun-media-light video { object-fit: contain; }
  .fun-award { color: var(--accent); }
  .title-small { font-size: 0.72em; font-weight: normal; }
  .fun-media-reel { display: block; height: 400px; }
  .fun-media-reel video { width: 100%; height: 100%; object-fit: cover; display: block; }
  @media (max-width: 600px) { .fun-media { width: 100%; } }
</style>

<script>
  // Play teaser videos only while on screen (and retry if autoplay was blocked); respect reduced-motion.
  (function () {
    var vids = document.querySelectorAll('.papers video, .tiles video');
    var still = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches;
    vids.forEach(function (v) { v.muted = true; if (still) { v.removeAttribute('autoplay'); v.pause(); } });
    if (still || !('IntersectionObserver' in window)) return;
    var io = new IntersectionObserver(function (entries) {
      entries.forEach(function (e) {
        if (e.isIntersecting) { var p = e.target.play(); if (p && p.catch) p.catch(function () {}); }
        else { e.target.pause(); }
      });
    }, { threshold: 0.25 });
    vids.forEach(function (v) { io.observe(v); });
  })();
</script>
