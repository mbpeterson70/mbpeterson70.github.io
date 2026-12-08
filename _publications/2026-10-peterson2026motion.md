---
title: "Open-World Object Motion Anticipation via Meta-Learned Semantic Adaptation"
authors: "Mason Peterson, Gage MacLin, Camilla Tabasso, Jonathan P. How, Joshua Migdal, Tye Brady, Taşkın Padır"
venue: "arXiv preprint"
year: "2026"
status: "in review"
type: "preprint"
awards: "N/A"
image: "motion_anticipation_fig1.png"
abstract: >
  Anticipating the motion of nearby objects is critical for safe and efficient
  robot navigation. Without a proper understanding of what may move, a robot may
  plan overly conservative, inefficient trajectories to guarantee safety, or it may
  be overly risky, resulting in unacceptable collisions. While tracking and
  predicting the motion of known objects has seen significant progress, little
  research addresses how a robot should adapt online to novel objects, including
  anticipating how one object may move another (e.g., a person operating a forklift
  to move a pallet). To enable this capability, we propose a meta-learned graph
  neural network that leverages a semantic, geometric, and relational history of
  objects to accurately predict, from a few online observations, when objects will
  begin to move in new environments. We demonstrate that our method, which is
  trained only in simulation, accurately anticipates the motion of objects unseen at
  training time, transfers to hardware without any fine-tuning, and outperforms a
  vision-language model and a class-frequency baseline in both simulation and
  hardware experiments. Our method's accurate prediction enables collision-free
  traversals in a closed-loop navigation simulation, while remaining within four
  seconds of the fastest, collision-prone planner.
arxiv: "https://arxiv.org/abs/2610.38993"
official_link: ""
doi: ""
month: "10"
address: ""
school: ""
notes: ""
include_on_website: true
links_to_code: ""
links_to_video: ""
links_to_website: ""
links_to_citation: ""
collection: publications
permalink: /publication/2026-motion-anticipation.html
---
<br/>
```bibtex
@article{peterson2026motion,
  Title = {Open-World Object Motion Anticipation via Meta-Learned Semantic Adaptation},
  Author = {Peterson, Mason B. and MacLin, Gage and Tabasso, Camilla and How, Jonathan P. and Migdal, Joshua and Brady, Tye and Padir, Ta{\c{s}}k{\i}n},
  Journal = {arXiv preprint arXiv:2610.38993},
  Year = {2026},
  Url = {https://arxiv.org/abs/2610.38993},
}
```
