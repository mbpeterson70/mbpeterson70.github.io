---
title: "MOTLEE: Distributed Mobile Multi-Object Tracking with Localization Error Elimination"
authors: "Mason Peterson, Parker C. Lusk, Jonathan P. How"
venue: "IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)"
year: "2023"
status: "published"
type: "conference"
awards: "N/A"
image: "motlee_fig1.png"
abstract: >
  We present MOTLEE, a distributed mobile multi-object tracking algorithm that
  enables a team of robots to collaboratively track moving objects in the presence
  of localization error. Existing approaches to distributed tracking make limiting
  assumptions regarding the relative spatial relationship of sensors, including
  assuming a static sensor network or that perfect localization is available.
  Instead, we develop an algorithm based on the Kalman-Consensus filter for
  distributed tracking that properly leverages localization uncertainty in
  collaborative tracking. Further, our method allows the team to maintain an accurate
  understanding of dynamic objects in the environment by realigning robot frames and
  incorporating frame alignment uncertainty into our object tracking formulation. We
  evaluate our method in hardware on a team of three mobile ground robots tracking
  four people. Compared to previous works that do not account for localization error,
  we show that MOTLEE is resilient to localization uncertainties, enabling accurate
  tracking in distributed, dynamic settings with mobile tracking sensors.
arxiv: "https://arxiv.org/abs/2304.12175"
official_link: ""
doi: ""
month: "10"
address: ""
school: ""
notes: ""
include_on_website: true
links_to_code: "https://github.com/mit-acl/motlee"
links_to_video: ""
links_to_website: ""
links_to_citation: ""
collection: publications
permalink: /publication/2023-motlee.html
---
<br/>
```bibtex
@inproceedings{peterson2023motlee,
  Title = {MOTLEE: Distributed Mobile Multi-Object Tracking with Localization Error Elimination},
  Author = {Peterson, Mason B. and Lusk, Parker C. and How, Jonathan P.},
  Booktitle = {IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)},
  Year = {2023},
  Url = {https://arxiv.org/abs/2304.12175},
}
```
