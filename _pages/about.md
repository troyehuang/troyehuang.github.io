---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

I am a Founding Researcher at an embodied AI startup. I received my Master’s degree in Computer Science from [ETH Zurich](https://ethz.ch/en.html), where I was supervised by [Prof. Marc Pollefeys](https://people.inf.ethz.ch/pomarc/) within the [Computer Vision and Geometry Group](https://cvg.ethz.ch/) at ETH Zurich, and by [Prof. Daniel Ahmed](https://www.artorg.unibe.ch/research/arsl/group_members/persons/prof_dr_ahmed_daniel/index_eng.html#pane1752106) at the [Acoustic Robotics Systems Lab](https://www.artorg.unibe.ch/research/arsl/index_eng.html) at the University of Bern. My research interests span computer vision and robotics, with a focus on bridging the real-to-sim-to-real gap to create meaningful real-world applications.

Prior to moving to Switzerland, I completed my Bachelor’s degree in Computer Science with High Distinction at the [University of New South Wales (UNSW Sydney)](https://www.unsw.edu.au) in Australia, under the supervision of [Prof. Maurice Pagnucco](https://cgi.cse.unsw.edu.au/~morri/).

Outside of research, I enjoy skiing, not bad for someone who grew up in Shenzhen, where it never snows.

If you are interested in scene understanding and embodied AI, feel free to reach out. I am always happy to chat or collaborate.

<!-- I have published more than 100 papers at the top international AI conferences with total <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'>google scholar citations <strong><span id='total_cit'>260000+</span></strong></a> (You can also use google scholar badge <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>). -->


# 🔥 News
- *2026.12*: &nbsp;🎉🎉 One paper has been accepted by *ICLR 2027*!
- *2026.07*: &nbsp;🎉🎉 One paper has been accepted by *Developments in the Built Environment (DIBE)*!
- *2026.07*: &nbsp;🎓🎓 I graduated from ETH Zurich, entitled with a *Master of Science ETH in Computer Science*!
- *2026.06*: &nbsp;🎉🎉 Our paper **CoMind** has been accepted by *ECCV 2026*! See you in Malmö, Sweden!
- *2026.06*: &nbsp;🎉🎉 Our paper **REACT3D** will be presented at *IROS 2026*. See you in Pittsburgh!
- *2026.05*: &nbsp;🎉🎉 Our paper **REACT3D** got accepted as a <span style="color:red;">**spotlight presentation**</span> at the [ICRA Real2Sim2Real Workshop](https://awesomedigitaltwin.github.io/2026_ICRA.html)! See you in Vienna!
- *2026.02*: &nbsp;🎉🎉 My first publication has been accepted by IEEE Robotics and Automation Letters (RA-L). My research journey begins here! 

# 📝 Publications 

<span style="font-size: 0.75em; color: gray;">\* denotes equal contribution</span>

<div class='paper-box' style='border-bottom: none;'><div class='paper-box-image'><div><div class="badge">DIBE 2026</div><img src='images/EBPIA_framework.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

<div class="pub-title" markdown="1">
[**Enhancing building product inventory automation through a hybrid spatial-semantic modeling framework**](https://doi.org/10.1016/j.dibe.2026.100992)
</div>

<div class="pub-authors" markdown="1">
Shuting Mi, Xiaofei Wu, Shunchang Liu, **Zhao Huang**, Catherine De Wolf, Mennatallah El-Assady, Pei-Yu Wu
</div>

<i class="pub-venue">Developments in the Built Environment (DIBE), 2026</i>

<div class="pub-links" markdown="1">
[**paper**](https://doi.org/10.1016/j.dibe.2026.100992)
</div>

</div>
</div>

<div class='paper-box' style='border-bottom: none;'><div class='paper-box-image'><div><div class="badge">ECCV 2026</div><img src='images/comind.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

<div class="pub-title" markdown="1">
[**CoMind**: Understanding Collaborative Human Activity from Multiple Minds and Views](https://arxiv.org/abs/2607.06691)
</div>

<div class="pub-authors" markdown="1">
Alexey Gavryushin\*, Dingxi Zhang\*, **Zhao Huang**\*, Alexandros Delitzas, Jiaqi Chen, Ben Ellis, Cedric Zöllner, Manthan Patel, Manuel Kaufmann, Marc Pollefeys, Xi Wang
</div>

<div class="pub-authors" markdown="1" style="font-size: 0.8em; color: #888;">
\* listed in alphabetical order.
</div>

<i class="pub-venue">European Conference on Computer Vision (ECCV), 2026</i>

<div class="pub-links" markdown="1">
[**paper**](https://arxiv.org/pdf/2607.06691) / [**project page**](https://comind.ethz.ch/)
</div>

</div>
</div>

<div class='paper-box' style='border-bottom: none;'><div class='paper-box-image'><div><div class="badge">RA-L 2026</div><img src='images/react3d_demo_speed.gif' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

<div class="pub-title" markdown="1">
[**REACT3D**: Recovering Articulations for Interactive Physical 3D Scenes](https://arxiv.org/abs/2510.11340)
</div>

<div class="pub-authors" markdown="1">
**Zhao Huang**, Boyang Sun, Alexandros Delitzas, Jiaqi Chen, Marc Pollefeys
</div>

<i class="pub-venue">IEEE Robotics and Automation Letters (RA-L), 2026</i>

<i class="pub-venue">ICRA Real2Sim2Real Workshop, <span style="color:red;">Spotlight</span>, 2026</i>

<div class="pub-links" markdown="1">
[**paper**](https://arxiv.org/pdf/2510.11340) / [**project page**](https://react3d.github.io/) / [**code**](https://github.com/troyehuang/REACT3D)
</div>

<!-- <span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong> -->

</div>
</div>

<!-- - [Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet](https://github.com), A, B, C, **CVPR 2020** -->

# 🎖 Honors and Awards
- *2022.06* [Dean’s Honours List for 2022 (Highly Commended)](https://www.unsw.edu.au/engineering/student-life/prizes-awards/deans-honours-list-deans-award-recipients-archive), School of Computer Science Engineering, UNSW Sydney.
- *2021.06* [Dean’s Honours List for 2021 (Highly Commended)](https://www.unsw.edu.au/engineering/student-life/prizes-awards/deans-honours-list-deans-award-recipients-archive), School of Computer Science Engineering, UNSW Sydney.

# 📖 Educations
<style>
  html[data-theme='dark'] .logo-light { display: none !important; }
  html:not([data-theme='dark']) .logo-dark { display: none !important; }
</style>

<div style="display: flex; align-items: center; margin-bottom: 20px; margin-left: 20px;">
  <div style="flex: 0 0 120px; text-align: center; margin-right: 20px;">
    <a href="https://ethz.ch/en.html">
      <img src="images/logo/eth_pos.png" class="logo-light" style="max-height: 80px; max-width: 100%;" alt="ETH Zurich Logo">
      <img src="images/logo/eth_neg.png" class="logo-dark" style="max-height: 80px; max-width: 100%;" alt="ETH Zurich Logo">
    </a>
  </div>
  <div style="flex: 1;">
    <div style="font-weight: bold; font-size: 1.1em;"><a href="https://ethz.ch/en.html" style="color: inherit; text-decoration: none;">ETH Zurich</a></div>
    <div>Master of Science in Computer Science</div>
    <div style="color: gray; font-size: 0.9em;"><em>2023.09 - 2026.07 | Zurich, Switzerland</em></div>
  </div>
</div>

<div style="display: flex; align-items: center; margin-bottom: 20px; margin-left: 20px;">
  <div style="flex: 0 0 120px; text-align: center; margin-right: 20px;">
    <a href="https://www.unsw.edu.au">
      <img src="images/logo/unsw_pos.png" class="logo-light" style="max-height: 80px; max-width: 100%;" alt="UNSW Logo">
      <img src="images/logo/unsw_neg.png" class="logo-dark" style="max-height: 80px; max-width: 100%;" alt="UNSW Logo">
    </a>
  </div>
  <div style="flex: 1;">
    <div style="font-weight: bold; font-size: 1.1em;"><a href="https://www.unsw.edu.au" style="color: inherit; text-decoration: none;">University of New South Wales</a></div>
    <div>Bachelor of Science in Computer Science</div>
    <div style="color: gray; font-size: 0.9em;"><em>2020.06 - 2023.01 | Sydney, Australia</em></div>
  </div>
</div>

<!-- # 💬 Invited Talks
- *2021.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.03*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  \| [\[video\]](https://github.com/) -->

# 💻 Working Experience
<div style="display: flex; align-items: center; margin-bottom: 20px; margin-left: 20px;">
  <div style="flex: 0 0 120px; text-align: center; margin-right: 20px;">
    <img src="images/logo/stealth.jpeg" style="max-height: 65px; max-width: 100%;" alt="Stealth Startup Logo">
  </div>
  <div style="flex: 1;">
    <div style="font-weight: bold; font-size: 1.1em;">Stealth Startup</div>
    <div>Founding Member & Computer Vision Researcher</div>
    <div style="color: gray; font-size: 0.9em;"><em>2026.04 - Present | Zurich, Switzerland</em></div>
  </div>
</div>

<div style="display: flex; align-items: center; margin-bottom: 20px; margin-left: 20px;">
  <div style="flex: 0 0 120px; text-align: center; margin-right: 20px;">
    <a href="https://research.ibm.com/labs/zurich">
      <img src="images/logo/ibm_pos.svg" class="logo-light" style="max-height: 80px; max-width: 100%;" alt="IBM Research Logo">
      <img src="images/logo/ibm_neg.svg" class="logo-dark" style="max-height: 80px; max-width: 100%;" alt="IBM Research Logo">
    </a>
  </div>
  <div style="flex: 1;">
    <div style="font-weight: bold; font-size: 1.1em;"><a href="https://research.ibm.com/labs/zurich" style="color: inherit; text-decoration: none;">IBM Research</a></div>
    <div>Master Thesis Student</div>
    <div style="color: gray; font-size: 0.9em;"><em>2025.07 - 2025.10 | Zurich, Switzerland</em></div>
  </div>
</div>

<div style="display: flex; align-items: center; margin-bottom: 20px; margin-left: 20px;">
  <div style="flex: 0 0 120px; text-align: center; margin-right: 20px;">
    <a href="https://github.com/tencent-quantum-lab"><img src="images/logo/tencent_blue.avif" style="max-height: 80px; max-width: 100%;" alt="Tencent Quantum Lab Logo"></a>
  </div>
  <div style="flex: 1;">
    <div style="font-weight: bold; font-size: 1.1em;"><a href="https://github.com/tencent-quantum-lab" style="color: inherit; text-decoration: none;">Tencent Quantum Lab</a></div>
    <div>Research Intern</div>
    <div style="color: gray; font-size: 0.9em;"><em>2021.09 - 2022.07 | Shenzhen, China</em></div>
  </div>
</div>

# 📋 Academic Service
- Reviewer, IEEE International Conference on Robotics and Automation (ICRA), 2027
- Reviewer, [1st Workshop on Generative Digital Twins for Real2Sim and Sim2Real Transfer in Robotics](https://awesomedigitaltwin.github.io/2026_ICRA.html), ICRA 2026

# 🌍 Visitor Map
<div style="width:500px; margin:auto; padding-bottom:20px;">
<script type='text/javascript' id='mapmyvisitors' src='https://mapmyvisitors.com/map.js?cl=ffffff&w=a&t=tt&d=ap4Rv2BGPBgtLpfKbz4Gy75o7hGKe46IhRlynD5z7B4'></script>

<!-- <script type="text/javascript" id="mmvst_globe" src="//mapmyvisitors.com/globe.js?d=CVKCWZ7A1jLBqnayGh9bU-Y3mb3rDvudWzKUuZWz29s"></script> -->



<!-- <div style="width: 100%; max-width: 500px; margin: auto; padding-bottom: 20px; display: flex; justify-content: center;">
  <canvas id="cobe" style="width: 500px; height: 500px; max-width: 100%; cursor: grab;"></canvas>
</div>


<script type="module">
  import createGlobe from 'https://cdn.skypack.dev/cobe';

  let canvas = document.getElementById("cobe");
  let globe = null;

  const arcs = [
    { id: 'sz-syd', from: [22.5431, 114.0579], to: [-33.8688, 151.2093], label: 'Shenzhen → Sydney' },
    { id: 'syd-zur', from: [-33.8688, 151.2093], to: [47.3769, 8.5417], label: 'Sydney → Zurich' },
  ]

  let basePhi = 0;
  let currentR = 0;
  let targetR = 0;
  let pointerInteracting = null;

  function initGlobe() {
    if (globe) {
      globe.destroy();
    }

    const isDark = document.documentElement.getAttribute('data-theme') === 'dark';
    const baseColor = isDark ? [0.1, 0.1, 0.1] : [1, 1, 1];
    const glowColor = isDark ? [0.2, 0.2, 0.2] : [0.9, 0.9, 0.9];
    const markerColor = isDark ? [251/255, 140/255, 0/255] : [251/255, 100/255, 21/255];
    const arcColor = isDark ? [251/255, 140/255, 0/255] : [251/255, 100/255, 21/255];

    globe = createGlobe(canvas, {
      devicePixelRatio: 2,
      width: 1000,
      height: 1000,
      phi: 0,
      theta: 0.2,
      dark: isDark ? 1 : 0,
      diffuse: 1.2,
      mapSamples: 16000,
      mapBrightness: 6,
      baseColor: baseColor,
      markerColor: markerColor,
      glowColor: glowColor,
      markers: [
        { location: [47.3769, 8.5417], size: 0.05, id: 'zurich' }, 
        { location: [-33.8688, 151.2093], size: 0.05, id: 'sydney' }, 
        { location: [22.5431, 114.0579], size: 0.05, id: 'shenzhen' }  
      ],
      arcs: arcs.map(a => ({ from: a.from, to: a.to, id: a.id, color: arcColor })),
      arcHeight: 0.3,
      arcWidth: 0.4,
      onRender: (state) => {
        if (pointerInteracting === null) {
          basePhi += 0.005;
        }
        currentR += (targetR - currentR) * 0.1; 
        state.phi = basePhi + currentR;
      }
    });
  }

  initGlobe();

  const themeObserver = new MutationObserver(() => {
    initGlobe();
  });
  themeObserver.observe(document.documentElement, { attributes: true, attributeFilter: ['data-theme'] });

  canvas.addEventListener('pointerdown', (e) => {
    pointerInteracting = e.clientX; // pointerRef.current = e.clientX
    canvas.style.cursor = 'grabbing';
  });

  canvas.addEventListener('pointermove', (e) => {
    if (pointerInteracting !== null) {
      const delta = e.clientX - pointerInteracting;
      targetR = delta / 200; // api.start({ r: delta / 200 })
    }
  });

  const handlePointerUp = () => {
    if (pointerInteracting !== null) {
      pointerInteracting = null; // pointerRef.current = null
      canvas.style.cursor = 'grab';
      
      basePhi += currentR;
      targetR = 0;
      currentR = 0;
    }
  };

  canvas.addEventListener('pointerup', handlePointerUp);
  canvas.addEventListener('pointerout', handlePointerUp);
</script> -->
