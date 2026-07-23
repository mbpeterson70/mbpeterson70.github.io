---
title: "Relative Robot Localization and Frame Alignment for Multi-Robot Collaboration"
authors: "Mason Peterson"
venue: "SM Thesis, MIT Department of Aeronautics and Astronautics"
year: "2024"
status: "published"
type: "sm thesis"
awards: "N/A"
image: "thesis_fig.png"
abstract: >
  The growing field of collaborative robotics has the potential to enable and
  improve the execution of many challenging robot applications. For instance, with
  teamwork between multiple agents, dynamic object tracking can more completely cover
  an environment and trajectory planning becomes safer. However, for robots to share
  the quickly changing spatial information involved in these tasks, robots need to be
  able to express information originally sensed or planned in their own frame into the
  frame of neighboring agents. This can be challenging in cases where robots have no
  global pose information resulting in steady accumulation of error, or drift, in their
  local pose estimates. To mitigate the effects of drift, neighboring agents must make
  up-to-date estimates of the alignment between their frames, which can be difficult due
  to ambiguous alignments and the presence of outlier measurements. To address these
  issues, the first contribution of this thesis is a method for performing fast
  incremental frame alignment between pairs of robots, enabling collaborative multiple
  object tracking (MOT), the task of monitoring the locations of dynamic objects in an
  environment. To perform frame alignment, robots build up maps of recently seen static
  objects and use these maps and the detections of tracked dynamic objects to correct
  for frame drift. Using frame alignment estimates, agents share object detection
  information and account for additional uncertainty associated with the alignment
  estimate. The second contribution of this thesis presents a method to perform frame
  alignment with no initial guess. Many potential frame alignments are computed and we
  develop a filter that uses temporal consistency to reject outlier alignments and only
  accept a series of alignments that are consistent over time. We demonstrate in hardware
  experiments our ability to perform frame alignment in difficult scenarios and improve
  the quality of collaborative object tracking onboard real robots.
arxiv: "https://dspace.mit.edu/handle/1721.1/157823"
official_link: ""
doi: ""
month: "5"
address: ""
school: "Massachusetts Institute of Technology"
notes: ""
include_on_website: true
links_to_code: ""
links_to_video: ""
links_to_website: ""
links_to_citation: ""
collection: publications
permalink: /publication/2024-thesis.html
---
<br/>
```bibtex
@mastersthesis{peterson2024thesis,
  Title = {Relative Robot Localization and Frame Alignment for Multi-Robot Collaboration},
  Author = {Peterson, Mason B.},
  School = {Massachusetts Institute of Technology},
  Year = {2024},
  Month = {5},
  Url = {https://dspace.mit.edu/handle/1721.1/157823},
}
```
