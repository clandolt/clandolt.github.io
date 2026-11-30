---
title: "Does AI Help Cyber Attackers or Defenders? Evidence from Nonpublic Vulnerabilities and Subsequent Attacks"
collection: publications
permalink: /publication/2026-10-05-does-ai-help-cyber-attackers-or-defenders
excerpt: 'The release decision for frontier AI systems increasingly relies on cyber capability benchmarks, yet public vulnerability benchmarks can expose agents to previously published advisories, exploits, and fixes, making it difficult to distinguish prior exposure from capability on unseen vulnerabilities. We evaluate open-weight and proprietary AI models on exploit generation, vulnerability repair and subsequent attacks in five nonpublic software environments, including vulnerabilities we privately disclosed while they remained unpatched. Researcher-developed and reviewed deterministic graders, not LLM judges, determine task scores. Comparisons with 209 disclosed vulnerabilities and cryptographic challenges reveal substantial variation across systems and vulnerability types. Repair scores exceed attack scores in two nonpublic environments and fall below them in three. Passing an initial security test is also insufficient: another exploit succeeds in 92 of 524 non-independent defender test intervals after the initial exploit is stopped. These results motivate vulnerability-specific attack-repair comparisons and subsequent resistance tests.'
date: 2026-10-05
authors: 'Tobias Heldt, Matt Turk, Christoph R Landolt, Mario Fritz'
venue: 'arXiv preprint'
paperurl: 'https://arxiv.org/pdf/2610.06584'
arxivurl: 'https://arxiv.org/abs/2610.06584'
summary: 'Evaluates AI models on exploit generation, vulnerability repair and follow-on attacks in five nonpublic software environments, showing that whether AI favours attackers or defenders varies by system and vulnerability — and that passing an initial security test does not stop subsequent exploits.'
# slidesurl: ''   # add to show a Slides button
# codeurl: ''     # add to show a Code button
citation: 'Tobias Heldt, Matt Turk, Christoph R Landolt, Mario Fritz. (2026). &quot;Does AI Help Cyber Attackers or Defenders? Evidence from Nonpublic Vulnerabilities and Subsequent Attacks.&quot; <i>arXiv preprint arXiv:2610.06584</i>.'
bibtex: |
  @article{heldt2026doesai,
    title         = {Does AI Help Cyber Attackers or Defenders? Evidence from Nonpublic Vulnerabilities and Subsequent Attacks},
    author        = {Heldt, Tobias and Turk, Matt and Landolt, Christoph R. and Fritz, Mario},
    journal       = {arXiv preprint arXiv:2610.06584},
    year          = {2026},
    eprint        = {2610.06584},
    archivePrefix = {arXiv},
    primaryClass  = {cs.CR}
  }
---
