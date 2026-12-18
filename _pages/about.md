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
{% else  %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

I graduated from the University of Electronic Science and Technology of China (UESTC) with a Bachelor of Engineering in Spatial Informatics and Digitalized Technology. After that, I joined the [Energy and Environment Group (EEG)](https://www.cst.cam.ac.uk/research/eeg) in the Department of Computer Science and Technology, University of Cambridge, as an Undergraduate Research Assistant under the supervision of my advisor, [Srinivasan Keshav](https://svr-sk818-web.cl.cam.ac.uk/keshav/wiki/index.php/Main_Page). Now, I am a PhD student under his supervision.

My research interest lies at the intersection of AI and Earth Science. I am particularly interested in developing Self-Supervised Learning (SSL) algorithms for remote sensing imagery. 

I serve as a reviewer for *Nature Machine Intelligence*, *Nature Sensors*, ICLR, CVPR, *Remote Sensing of Environment (RSE)*, and *IEEE Transactions on Geoscience and Remote Sensing (TGRS)*.

I am also the co-founder and president of the [China Artificial Intelligence Association (Cambridge)](https://www.cambridgesu.co.uk/organisation/26373/). We are dedicated to creating a platform for AI communication that integrates academia and industry, connecting universities in China and the UK to build a cross-national AI talent ecosystem. 

My main work at present is developing a remote sensing foundation model called [TESSERA](https://geotessera.org/). Our [TESSERA v2](https://arxiv.org/abs/2607.03949) paper has been accepted by ICLR 2027, and its [code](https://github.com/ucam-eo/tessera) and [model weights](https://huggingface.co/geotessera) are publicly available.

We would like to express our gratitude to [Isambard-AI](https://www.bristol.ac.uk/research/centres/bristol-supercomputing/), the UK's most powerful AI supercomputer, and [DAWN](https://www.hpc.cam.ac.uk/d-w-n), the fastest artificial intelligence supercomputer at Cambridge, for their generous support in this project. We also acknowledge the support from [NVIDIA](https://www.nvidia.com/en-us/), [AMD](https://www.amd.com/en.html), [Vultr](https://www.vultr.com/), [Microsoft AI For Good Lab](https://www.microsoft.com/en-us/research/group/ai-for-good-research-lab/), [dClimate](https://www.dclimate.net/), and [Amazon Web Services (AWS)](https://aws.amazon.com/). This work would not have been possible without their computational resources and technical assistance.

Outside of research, I am a big fan of FPS games. Over the years I have reached Top 500 on the China server of [<img class="game-icon" src="images/icons/overwatch.png" alt="">Overwatch](https://overwatch.blizzard.com/en-us/) (Master in all three roles), Diamond in [<img class="game-icon" src="images/icons/pubg.png" alt="">PUBG](https://pubg.com/en/), Master in [<img class="game-icon" src="images/icons/apex.png" alt="">Apex Legends](https://www.ea.com/games/apex-legends), and Delta Force Pinnacle in [<img class="game-icon" src="images/icons/deltaforce.png" alt="">Delta Force](https://www.playdeltaforce.com/en/).


# 🔥 News
- *2026.12*:  🎉🎉 Our [TESSERA v2](https://arxiv.org/abs/2607.03949) paper, "Scaling Pixel-wise Earth Foundation Models", was accepted by ICLR 2027!
- *2026.11*:  🎉🎉 TESSERA won the open source software project of the year at the 7th [OpenUK Awards](https://openuk.uk/awards/), held at the House of Commons in London! ([more](https://anil.recoil.org/notes/openuk-tessera-award))
- *2026.11*:  🎉🎉 We released the preprint of [E²Forecast](https://arxiv.org/abs/2611.02211), "Forecasting Earth Surface Change in Embedding Space", together with its [code](https://github.com/ucam-eo/e2forecast).
- *2026.09*:  🎉🎉 We released the preprint "[Annual Earth-observation embeddings encode wildfire disturbance and support simplified burned area mapping](https://arxiv.org/abs/2609.25731)".
- *2026.07*:  🎉🎉 I gave an oral presentation on TESSERA at the [AI for Good Global Summit](https://aiforgood.itu.int/summit26/) in Geneva, Switzerland.
- *2026.07*:  🎉🎉 We released [TESSERA v2](https://arxiv.org/abs/2607.03949)! The preprint, the [code](https://github.com/ucam-eo/tessera), and the distilled [model weights](https://huggingface.co/geotessera) are all publicly available. We ran 395 pretraining runs on 1024 Nvidia H100 GPUs to work out how pixel-wise Earth foundation models scale.
- *2026.07*:  🎉🎉 Our paper "Geospatial foundation models enable data-efficient tree species mapping in temperate mountain forests" was published in [Science of Remote Sensing](https://www.sciencedirect.com/science/article/pii/S2666017226001045).
- *2026.06*:  🎉🎉 TESSERA was featured by the [European Space Agency (ESA)](https://www.esa.int/Applications/Observing_the_Earth/Copernicus/Tessera_AI_model_offers_accessible_way_to_view_Earth): "Tessera AI model offers accessible way to view Earth".
- *2026.06*:  🎉🎉 TESSERA made its [CVPR 2026 debut](https://geotessera.org/news/2026-06-04-cvpr-earth-intelligence) in Denver.
- *2026.06*:  🎉🎉 Fresh blood for TESSERA! Two postdoctoral researchers and an assistant professor joined the team — welcome [Silja Sormunen](https://geotessera.org/blog/2026-07-11-new-faces-silja-sormunen), [Jingtao Li](https://geotessera.org/blog/2026-07-11-new-faces-jingtao-li), and [Kyle Gao](https://geotessera.org/blog/2026-07-21-new-faces-kyle-gao).
- *2026.02*:  🎉🎉 Our TESSERA paper was accepted by CVPR 2026.
- *2026.01*:  🎉🎉 I was honored to be invited to the [AI for Good Global Summit](https://aiforgood.itu.int/summit26/), held in Geneva, Switzerland, in July 2026, to present TESSERA-related works.
- *2025.12*:  🎉🎉 I was honored to be invited by IEEE GRSS to give a talk about TESSERA. Information and recording can be found [here](https://www.grss-ieee.org/event/tessera-precomputed-fair-global-pixel-embeddings-for-earth-representation-and-analysis/).
- *2025.11*:  🎉🎉 I was invited as a keynote speaker to the Open-Earth-Monitor Global Workshop 2026, which will be held in Barcelona, Spain, from 7–9 October 2026. The event is co-hosted by CREAF and the OpenGeoHub Foundation under the Open-Earth-Monitor-Cyberinfrastructure (OEMC) project.
- *2025.09*:  🎉🎉 I was honored to participate in the 13th Heidelberg Laureate Forum as a young researcher and presented the TESSERA work ([Heidelberg Laureate Forum](https://www.heidelberg-laureate-forum.org/)).
- *2025.07*:  🎉🎉 We have open-sourced the inference code for [TESSERA](https://github.com/ucam-eo/tessera?tab=readme-ov-file) and the code for using embeddings in downstream tasks ([GeoTessera](https://github.com/ucam-eo/geotessera)). We will be rolling out a global 10m resolution annual embedding product in the coming months.

<details class="news-more">
<summary><span class="news-more-show">Show older news</span><span class="news-more-hide">Hide older news</span></summary>
<div class="news-more-body" markdown="1">

- *2025.06*:  🎉🎉 We have released the preprint of our latest work, [TESSERA](https://arxiv.org/abs/2506.20380). We trained a 14B model to extract time-series spectral features from satellite images.
- *2025.03*:  🎉🎉 Our app, GreenLens, won the [Better Future Award](https://www.cst.cam.ac.uk/using-ai-see-wood-trees) from the Cambridge Ring!
- *2025.02*:  🎉🎉 We published "SPREAD: A large-scale, high-fidelity synthetic dataset for multiple forest vision tasks" in Ecological Informatics. We used Unreal Engine 5 to create the most realistic synthetic data for 2D and 3D vision tasks in forests.
- *2024.10*:  🎉🎉 I am thrilled to be fully funded to join the EEG, Department of Computer Science and Technology, University of Cambridge, as a PhD student.
- *2024.09*:  🎉🎉 "An app for tree trunk diameter estimation from coarse optical depth maps," was accepted by Ecological Informatics.

</div>
</details>

# 📝 Publications

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2027</div><img src='images/teaser_figure_v2_paper.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[TESSERA v2: Scaling Pixel-wise Earth Foundation Models](https://arxiv.org/abs/2607.03949)

[[**Tessera**]](https://github.com/ucam-eo/tessera)![](https://img.shields.io/github/stars/ucam-eo/tessera?style=social)&nbsp;&nbsp;&nbsp;[[**GeoTessera**]](https://github.com/ucam-eo/geotessera)![](https://img.shields.io/github/stars/ucam-eo/geotessera?style=social)&nbsp;&nbsp;&nbsp;[[**Models**]](https://huggingface.co/geotessera)![HuggingFace](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-geotessera-yellow)&nbsp;&nbsp;&nbsp;![License](https://img.shields.io/badge/License-MIT-blue.svg)

**Zhengpeng Feng**, Sadiq Jaffer, Ira Shokar, Jovana Knezevic, James Ball, Pedro Sousa, Mark Elvers, Madeline C. Lisaius, Clement Atzberger, Robin Young, Aneesh Naik, Niall Robinson, David Coomes, Anil Madhavapeddy, Srinivasan Keshav

- The largest controlled scaling study for Earth observation to date: 395 pretraining runs on 1024 Nvidia H100 GPUs.
- Pretraining loss barely predicts downstream performance, so selecting models by loss wastes compute.
- Our distilled 21M-parameter TESSERA v2-1B-M outperforms all open and proprietary models tested.
- Matryoshka embeddings: a 16-dimensional prefix keeps 92% of the full performance at 1/8 of the storage.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2026</div><img src='images/tessera.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[TESSERA: Temporal Embeddings of Surface Spectra for Earth Representation and Analysis](https://arxiv.org/abs/2506.20380)

[[**Tessera**]](https://github.com/ucam-eo/tessera)![](https://img.shields.io/github/stars/ucam-eo/tessera?style=social)&nbsp;&nbsp;&nbsp;[[**GeoTessera**]](https://github.com/ucam-eo/geotessera)![](https://img.shields.io/github/stars/ucam-eo/geotessera?style=social)&nbsp;&nbsp;&nbsp;[[**Models**]](https://huggingface.co/geotessera)![HuggingFace](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-geotessera-yellow)&nbsp;&nbsp;&nbsp;![PyPiVersion](https://img.shields.io/pypi/v/geotessera?label=PyPI%20version&color=blue)&nbsp;&nbsp;&nbsp;![License](https://img.shields.io/badge/License-MIT-blue.svg)

**Zhengpeng Feng**, Clement Atzberger, Sadiq Jaffer, Jovana Knezevic, Silja Sormunen, Robin Young, Madeline C. Lisaius, Markus Immitzer, Toby Jackson, James Ball, David A. Coomes, Anil Madhavapeddy, Andrew Blake, Srinivasan Keshav

- We trained a 1.4B model to extract time-series spectral features from satellite images.
- We are releasing 2.5PB of global 10m-resolution earth embeddings from 2017-2025.
- Researchers from over 200 groups worldwide are using TESSERA.
- Accepted by CVPR 2026.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Under Review (RSE)</div><img src='images/tessera_rse.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

Applications of the TESSERA Geospatial Foundation Model to Diverse Environmental Mapping Tasks

**Zhengpeng Feng**, Clement Atzberger, Sadiq Jaffer, Jovana Knezevic, Silja Sormunen, Robin Young, Madeline C. Lisaius, Markus Immitzer, Toby Jackson, James Ball, David A. Coomes, Anil Madhavapeddy, Andrew Blake, Srinivasan Keshav

- Under review at Remote Sensing of Environment (RSE).
- Extension of the CVPR 2026 TESSERA paper with additional downstream tasks and more detailed analysis.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Sci. Remote Sens. 2026</div><img src='images/1-s2.0-S2666017226001045-gr2.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Geospatial foundation models enable data-efficient tree species mapping in temperate mountain forests](https://www.sciencedirect.com/science/article/pii/S2666017226001045)

James G.C. Ball, Jana Annika Wicklein, **Zhengpeng Feng**, Jovana Knezevic, Sadiq Jaffer, Anil Madhavapeddy, Clement Atzberger, Michele Dalponte, David A. Coomes

- We evaluate two geospatial foundation model embeddings, TESSERA and AlphaEarth, for mapping 18 tree species and groups in a demanding mountain landscape (Trentino, Italy).
- The embeddings consistently beat conventional Sentinel-1+2 composites (weighted F1 = 0.83 vs. 0.80), approaching saturation with only 5% of the training parcels and organising species into ecologically meaningful groupings.
- Realising this advantage requires a nonlinear classifier, and training with parcel-level species proportions as soft labels improves minority-species discrimination.
- Temporal transfer across years remains the bottleneck, shifting the challenge from feature engineering toward the availability, quality, and temporal alignment of reference data.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Preprint 2026</div><img src='images/e2forecast.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Forecasting Earth Surface Change in Embedding Space](https://arxiv.org/abs/2611.02211)

[[**Code**]](https://github.com/ucam-eo/e2forecast) ![](https://img.shields.io/github/stars/ucam-eo/e2forecast?style=social)

Jingtao Li, Sadiq Jaffer, Anil Madhavapeddy, Pedro Sousa, Anthony Ortiz, Kyle Gao, **Zhengpeng Feng**, Yanfei Zhong, Kevin White, Srinivasan Keshav

- We argue that forecasting in the embedding space of Earth foundation models is more effective than forecasting raw spectral values, which are corrupted by clouds, shadows, and sensor noise.
- E²Forecast is a two-branch transformer: a Gaussian branch gives a point forecast with per-dimension uncertainty, and a rectified-flow branch generates forecast ensembles.
- On Sentinel-1 and Sentinel-2 benchmarks it halves the cosine distance (0.20 to 0.10) and greatly reduces overconfidence.
- Comparing new observations with forecasts detects anomalous change without labels or retraining, validated on nine remote sensing foundation models.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Preprint 2026</div><img src='images/wildfire_embeddings.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Annual Earth-observation embeddings encode wildfire disturbance and support simplified burned area mapping](https://arxiv.org/abs/2609.25731)

Jovana Knezevic, Clement Atzberger, **Zhengpeng Feng**, Adam F. A. Pellegrini, Srinivasan Keshav, David Coomes

- TESSERA annual embeddings strongly encode wildfire disturbance, so even linear models separate burned from unburned pixels.
- A single TESSERA embedding matches or exceeds models using paired pre- and post-fire HLS imagery.
- Applied across California with no California training data, it recovers 97% of the reference burned area and detects more small and medium-sized fires than GABAM or MCD64A1.
- A model trained on US fires transfers without retraining to 88 European fires (F1 = 0.88).
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">bioRxiv 2026</div><img src='images/million_tree_teaser_fig.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[MillionTrees: A global benchmark for tree detection across geography, sensor, and annotation geometry](https://www.biorxiv.org/content/10.1101/2026.10.30.762845v1)

[[**Code**]](https://github.com/weecology/MillionTrees) ![](https://img.shields.io/github/stars/weecology/MillionTrees?style=social)&nbsp;&nbsp;&nbsp;[[**Docs**]](https://milliontrees.idtrees.org/en/latest/datasets.html)

Ben G. Weinstein, Josh Veitch-Michaelis, ..., **Zhengpeng Feng**, ..., et al.

- A global benchmark for airborne tree detection, aiming at a single model that works across geography, sensor, and annotation geometry.
- Three datasets (TreeBoxes, TreePoints, and TreePolygons) with over 3.6 million annotations across 73,000+ images from 32 sources.
- Three evaluation settings: within-distribution, cross-geometry, and zero-shot on entirely held-out sources.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Preprint 2026</div><img src='images/hpc_teaser_fig.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

Operational HPC lessons learnt training the Tessera geospatial foundation model series

**Zhengpeng Feng**, Mark Elvers, Sadiq Jaffer, Michael Dales, et al.

- Lessons learnt from operating large-scale HPC systems to train the TESSERA model series.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Ecological Informatics 2025</div><img src='images/spread.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[SPREAD: A large-scale, high-fidelity synthetic dataset for multiple forest vision tasks](https://www.sciencedirect.com/science/article/pii/S1574954125000949)

[[**Code**]](https://github.com/FrankFeng-23/SPREAD) ![](https://img.shields.io/github/stars/FrankFeng-23/SPREAD?style=social)&nbsp;&nbsp;&nbsp;![License](https://img.shields.io/badge/License-MIT-blue.svg)

**Zhengpeng Feng**, Yihang She, Srinivasan Keshav

- We used Unreal Engine 5 to create the super realistic synthetic data for 2D and 3D vision tasks in forests.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Ecological Informatics 2024</div><img src='images/greenlens.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[An app for tree trunk diameter estimation from coarse optical depth maps](https://www.sciencedirect.com/science/article/pii/S1574954124003169)

[[**Code**]](https://github.com/MingyueX/GreenLens) ![](https://img.shields.io/github/stars/MingyueX/GreenLens?style=social)&nbsp;&nbsp;&nbsp;![License](https://img.shields.io/badge/License-MIT-blue.svg)&nbsp;&nbsp;&nbsp;[[**APK**]](https://drive.google.com/drive/u/0/folders/17-Yu3KXcgJiFapGc2AjJ2dHNC30YUbup)

**Zhengpeng Feng**, Mingyue Xie, Amelia Holcomb, Srinivasan Keshav

- An app for fast in-situ tree trunk diameter estimation.
- The app won the Cambridge Ring Better Future Award!
- [More](https://www.cst.cam.ac.uk/using-ai-see-wood-trees) about the app
</div>
</div>

# 🎖 Honors and Awards
- *2026.11* OpenUK Awards, Open Source Software Project of the Year (TESSERA team)
- *2026.10* Early Career Researcher (ECR), Nature Portfolio journals
- *2025.09* Heidelberg Laureate Forum Young Researcher
- *2025.03* Cambridge Ring Better Future Award
- *2024.06* Robert Sansom Studentship
- *2022.12* The Most Outstanding Students Award of UESTC (top 10)
- *2022.11* Gratitude Scholarship for Chinese Modern Scientists
- *2022.10* National Scholarship

# 📖 Educations
- *2024.10 - Present*, PhD in Computer Science, Department of Computer Science and Technology, University of Cambridge.
- *2023.07 - 2024.07*, Research Assistant, Department of Computer Science and Technology, University of Cambridge.
- *2019.09 - 2023.06*, B.Eng. in Spatial Informatics and Digitalized Technology, University of Electronic Science and Technology of China (UESTC).

# 💬 Invited Talks
- *2027.04 (upcoming)*, Invited talk and panel debate, 5th Workshop on Machine Learning for Remote Sensing, ICLR 2027, San Francisco, USA. Workshop theme: "From Papers to Products".
- *2027.03 (upcoming)*, TESSERA, GDSL Brown Bag Seminar, Geographic Data Science Lab, University of Liverpool, UK (online).
- *2026.10*, Letting AI See the Earth: Open Earth Foundation Models and Global Research Collaboration, 2026 Artificial Intelligence Open Computing Conference & FlagOS Technical Conference, Beijing, China (keynote, invited by BAAI).
- *2026.10*, TESSERA: A Foundation Model for Label-Efficient and Multi-Modal EO at Scale, Open-Earth-Monitor Global Workshop 2026, Barcelona, Spain (keynote).
- *2026.09*, TESSERA v2: Scaling Pixel-wise Earth Foundation Models, Wuhan University, Wuhan, China.
- *2026.09*, TESSERA v2: Scaling Pixel-wise Earth Foundation Models, Beijing Academy of Artificial Intelligence (BAAI), Beijing, China.
- *2026.07*, TESSERA, AI for Good Global Summit, workshop "GeoAI for our shared future", Geneva, Switzerland (oral presentation). | [\[link\]](https://aiforgood.itu.int/summit26/)
- *2026.07*, TESSERA v2: Scaling Pixel-wise Earth Foundation Models, Photogrammetry and Remote Sensing (PRS) Group, ETH Zurich, Switzerland.
- *2026.06*, TESSERA, Imago, London, UK.
- *2026.01*, Tessera: A Temporal Foundation Model for Earth Observation, Satellite Image Deep Learning podcast (with Sadiq Jaffer).
- *2025.12*, TESSERA: Precomputed FAIR Global Pixel Embeddings for Earth Representation and Analysis, IEEE GRSS Earth Science Informatics Technical Committee (webinar). | [\[link\]](https://www.grss-ieee.org/event/tessera-precomputed-fair-global-pixel-embeddings-for-earth-representation-and-analysis/)
- *2025.12*, TESSERA, RISE Research Institutes of Sweden. | [\[video\]](https://www.youtube.com/watch?v=AQhzSBxvhVM)
- *2025.10*, TESSERA, GEDI Group, University of Maryland, USA. | [\[link\]](https://gedi.umd.edu/mission/mission-team/)
- *2025.05*, TESSERA, Department of Plant Sciences, University of Cambridge, UK.
- *2025.04*, TESSERA, Cambridge Conservation Initiative (CCI), Cambridge, UK.
- *2024.06*, An App for Tree Trunk Diameter Estimation from Coarse Optical Depth Maps. | [\[video\]](https://www.youtube.com/watch?v=ePLKoPkt_CA)

# 💼 Internships
- *2026.09 - 2026.11*, [Beijing Academy of Artificial Intelligence (BAAI)](https://www.baai.ac.cn/en), AI Infra Team, Beijing, China.
  - Architecture optimisation for LLM + TESSERA.
  - Architecture optimisation of TESSERA.
  - Large-scale alignment of Earth embeddings and text.

# 📚 Teaching
- *2026.12*, Guest lecturer, Geospatial Representation Learning course and ILR Research Seminar, University of Bonn, Germany (online, open to the public): "TESSERA: Geospatial Foundation Models".
- *2026.10*, Instructor, hands-on TESSERA workshop, Open-Earth-Monitor Global Workshop 2026, Barcelona, Spain.
- *2026.06*, Instructor, hands-on TESSERA workshop, ML4EO 2026 (Machine Learning for Earth Observation), University of Exeter, UK. Invited to run it again in 2027.
- *2026.01 - 2026.02*, Instructor (with Srinivasan Keshav), ITU AI for Good: introductory webinar on TESSERA and the online session "Hands-on TESSERA: Time-series embeddings for geospatial analysis".
- *2025, 2026*, Supervisor, [Part IB CST Artificial Intelligence](https://www.cl.cam.ac.uk/teaching/2425/ArtInt/), Fitzwilliam College, University of Cambridge. Small-group supervisions for second-year undergraduates.
- *2019 - 2023*, Guest lecturer, UESTC: a lecture for the department on designing clear and effective presentation slides.
