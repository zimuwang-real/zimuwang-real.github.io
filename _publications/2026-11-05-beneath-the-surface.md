---
title: 'Beneath the Surface: What We Overlook When We Talk About Agent Evolution'
collection: publications
category: conferences
permalink: /publication/beneath-the-surface/
excerpt: A study of whether gains from agent harness evolution preserve previously solved tasks, transfer across benchmarks,
  and justify deployment costs.
date: '2026-11-05'
venue: arXiv preprint
link: https://arxiv.org/abs/2611.07624
external_only: false
display_order: 2
authors: Xiaobo Wang<sup title="Equal contribution">*</sup>, <u>Zimu Wang</u><sup title="Equal contribution">*</sup>, Siyu
  Ye<sup title="Equal contribution">*</sup>, Jiaqi Li<sup title="Equal contribution">*</sup>, Min Tang, Jun Bai, Yuling Shi,
  Ruobing Wang, Jingjing Zhang, Chaofan Wang, Kai Wu, Mengnan Qi, Kai Cai, Xiaodong Gu, Qi Liu, Zilong Zheng
citation: Xiaobo Wang<sup>*</sup>, <u>Zimu Wang</u><sup>*</sup>, Siyu Ye<sup>*</sup>, Jiaqi Li<sup>*</sup>, Min Tang, Jun
  Bai, Yuling Shi, Ruobing Wang, Jingjing Zhang, Chaofan Wang, Kai Wu, Mengnan Qi, Kai Cai, Xiaodong Gu, Qi Liu, Zilong Zheng.
  arXiv preprint, 2026. <sup>*</sup> Equal contribution.
paperurl: /publication/beneath-the-surface/arxiv-2611.07624.pdf
bibtexurl: /publication/beneath-the-surface/citation.bib
layout: archive
scholar:
  authors:
  - Wang, Xiaobo
  - Wang, Zimu
  - Ye, Siyu
  - Li, Jiaqi
  - Tang, Min
  - Bai, Jun
  - Shi, Yuling
  - Wang, Ruobing
  - Zhang, Jingjing
  - Wang, Chaofan
  - Wu, Kai
  - Qi, Mengnan
  - Cai, Kai
  - Gu, Xiaodong
  - Liu, Qi
  - Zheng, Zilong
  publication_date: 2026/11/05
  doi: 10.48550/arXiv.2611.07624
  journal: arXiv preprint arXiv:2611.07624
  publisher_url: https://arxiv.org/abs/2611.07624
  pdf_url: https://zimuwang-real.github.io/publication/beneath-the-surface/arxiv-2611.07624.pdf
  page_url: https://zimuwang-real.github.io/publication/beneath-the-surface/
  arxiv_id: '2611.07624'
  structured_data:
    '@context': https://schema.org
    '@type': ScholarlyArticle
    '@id': https://zimuwang-real.github.io/publication/beneath-the-surface/#article
    name: 'Beneath the Surface: What We Overlook When We Talk About Agent Evolution'
    url: https://zimuwang-real.github.io/publication/beneath-the-surface/
    author:
    - '@type': Person
      name: Xiaobo Wang
    - '@type': Person
      name: Zimu Wang
    - '@type': Person
      name: Siyu Ye
    - '@type': Person
      name: Jiaqi Li
    - '@type': Person
      name: Min Tang
    - '@type': Person
      name: Jun Bai
    - '@type': Person
      name: Yuling Shi
    - '@type': Person
      name: Ruobing Wang
    - '@type': Person
      name: Jingjing Zhang
    - '@type': Person
      name: Chaofan Wang
    - '@type': Person
      name: Kai Wu
    - '@type': Person
      name: Mengnan Qi
    - '@type': Person
      name: Kai Cai
    - '@type': Person
      name: Xiaodong Gu
    - '@type': Person
      name: Qi Liu
    - '@type': Person
      name: Zilong Zheng
    datePublished: '2026-11-05'
    abstract: 'Agent harness evolution enables recursive self-improvement (RSI) without updating model weights. We examine
      whether higher benchmark scores yield reliable, efficient, and transferable improvement. We evaluate four methods across
      harnesses, general and coding tasks. Repeated evaluations, controlled agent expansion, component interventions, and
      admission replays reveal recurring patterns. All sixteen evolved agents gain previously uncovered tasks while losing
      previously covered ones. In one general-task case, reliability rises by 5.2 points despite losing ten previously covered
      tasks. Most reliability gains also increase deployment cost. Specific changes usually outperform generic reminders,
      but their benefits can change when combined. The highest-scoring agent does not yield the largest mean improvement in
      any of our four pools, and stricter admission can discard useful alternatives. Transfer selectively preserves gains:
      coverage usually falls on the general-task target across both harness types and paradigms, but rises on the coding target
      with the outer-layer-only harness. These findings motivate preservation-aware evaluation, tested decision rules, and
      explicit applicability conditions. As a constructive follow-up, EvoAudit turns these diagnostics into revisions of select,
      analyze, mutate, and gate, achieving the best performance.'
    sameAs:
    - https://arxiv.org/abs/2611.07624
    - https://doi.org/10.48550/arXiv.2611.07624
    identifier:
      '@type': PropertyValue
      propertyID: DOI
      value: 10.48550/arXiv.2611.07624
    encoding:
      '@type': MediaObject
      encodingFormat: application/pdf
      contentUrl: https://zimuwang-real.github.io/publication/beneath-the-surface/arxiv-2611.07624.pdf
---

Xiaobo Wang<sup title="Equal contribution">*</sup>, <u>Zimu Wang</u><sup title="Equal contribution">*</sup>, Siyu Ye<sup title="Equal contribution">*</sup>, Jiaqi Li<sup title="Equal contribution">*</sup>, Min Tang, Jun Bai, Yuling Shi, Ruobing Wang, Jingjing Zhang, Chaofan Wang, Kai Wu, Mengnan Qi, Kai Cai, Xiaodong Gu, Qi Liu, Zilong Zheng

<sup>*</sup> Equal contribution.

[Publisher record](https://arxiv.org/abs/2611.07624) · [PDF](/publication/beneath-the-surface/arxiv-2611.07624.pdf) · [DOI](https://doi.org/10.48550/arXiv.2611.07624) · [BibTeX](/publication/beneath-the-surface/citation.bib)

First published 2026-11-05. arXiv preprint.

## Abstract

Agent harness evolution enables recursive self-improvement (RSI) without updating model weights. We examine whether higher benchmark scores yield reliable, efficient, and transferable improvement. We evaluate four methods across harnesses, general and coding tasks. Repeated evaluations, controlled agent expansion, component interventions, and admission replays reveal recurring patterns. All sixteen evolved agents gain previously uncovered tasks while losing previously covered ones. In one general-task case, reliability rises by 5.2 points despite losing ten previously covered tasks. Most reliability gains also increase deployment cost. Specific changes usually outperform generic reminders, but their benefits can change when combined. The highest-scoring agent does not yield the largest mean improvement in any of our four pools, and stricter admission can discard useful alternatives. Transfer selectively preserves gains: coverage usually falls on the general-task target across both harness types and paradigms, but rises on the coding target with the outer-layer-only harness. These findings motivate preservation-aware evaluation, tested decision rules, and explicit applicability conditions. As a constructive follow-up, EvoAudit turns these diagnostics into revisions of select, analyze, mutate, and gate, achieving the best performance.

## Citation

{% raw %}
```bibtex
@article{wang2026beneathsurfaceoverlooktalk,
  title         = {{Beneath the Surface: What We Overlook When We Talk About Agent Evolution}},
  author        = {Wang, Xiaobo and Wang, Zimu and Ye, Siyu and Li, Jiaqi and Tang, Min and Bai, Jun and Shi, Yuling and Wang, Ruobing and Zhang, Jingjing and Wang, Chaofan and Wu, Kai and Qi, Mengnan and Cai, Kai and Gu, Xiaodong and Liu, Qi and Zheng, Zilong},
  year          = {2026},
  journal       = {arXiv preprint arXiv:2611.07624},
  doi           = {10.48550/arXiv.2611.07624},
  url           = {https://arxiv.org/abs/2611.07624},
  eprint        = {2611.07624},
  archivePrefix = {arXiv},
  note          = {Preprint}
}
```
{% endraw %}

[Code and experiments](https://github.com/simple-agent-lab/RSIHub).
