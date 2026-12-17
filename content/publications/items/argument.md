---
title: "Argument Strength at Scale: Bayesian Relevance vs. Conditional Probability in Large Language Models"
date: 2026-12-08
publishDate: 2026-12-08
authors: [Germans Savcisens ,Branden Fitelson ,Tina Eliassi-Rad]
publication_type: preprint
hidden: true
highlight: true
create_page: true
venue: "arXiv:2612.12407"
abstract: "Given an input X, a large language model (LLM) outputs the probability P(Y|X) that an output Y will follow. An LLM uses such probabilities to generate text, and a user may interpret a high probability as confidence that the output is correct. Yet P(Y|X) can be high even when X is not relevant to the truth of Y. Confirmation theory treats probability and relevance as two dimensions of argument strength. We adapt a relevance measure for LLMs and ask two questions: (1) Does the relevance score R(Y, X) distinguish sound arguments from unsound ones better than probability P(Y|X)? Sound arguments are arguments with true completed sentences (e.g., X = 'The capital of France is' and Y = 'Paris'). (2) How much overlap and absorption is there between probability and relevance (in separating sound from unsound arguments)? We answer these questions using 27 instruction-tuned LLMs from six families, ranging from 135 million to 72 billion parameters, and templated arguments built from PopQA. First, relevance distinguishes sound from unsound arguments better than probability alone in 26 of 27 LLMs (significantly in 22 after FDR correction). The gap is largest among models with fewer than 2 billion total parameters, where average precision is 0.78 for relevance and 0.67 for probability. Among LLMs with more than 13 billion parameters, the gap averages 0.03. Second, in LLMs with fewer than 2 billion total parameters, probability captures about 23% of what relevance explains about whether an argument is sound. In LLMs with more than 13 billion parameters, that figure rises to 50%. LLMs with more parameters tend to show greater overlap between probability and relevance scores. After accounting for similarities within model families, we find no clear evidence that vocabulary size or the LLMs' width-to-depth ratio explains this additional overlap."
pub_link: https://arxiv.org/abs/2612.12407
bib_type: misc
doi: "10.48550/arXiv.2612.12407"
wikidata: "Q142431689"
arxiv: "2612.12407"
versions:
  - label: "arXiv"
    link: https://arxiv.org/abs/2612.12407
    doi: "10.48550/arXiv.2612.12407"
    date: 2026-12-08

resources:
  - name: arXiv
    link: https://arxiv.org/abs/2612.12407
    on-card: true
    on-page: false
  - name: Explainer
    link: https://savcisens.com/argstr/
    doi: "10.5281/zenodo.25113920"
    on-card: true
    on-page: true
  - name: Code
    link: https://github.com/carlomarxdk/argument-strength-at-scale
    on-card: true
    on-page: true
    on-cv: true
  
mixtape_note: "The soundtrack to the last few drafts"
mixtape:
  - title: "Someday, somewhere"
    artist: "Jungle"
    url: https://youtu.be/_tjvUJ9rJJI
  - title: "Guilty Party (Live on KEXP)"
    artist: "The National"
    url: https://youtu.be/9qSP-kd3P8I
  - title: "Hawai'i Au"
    artist: "The Sunday Manoa"
    url: https://youtu.be/7gDvFt-nccU
  - title: "Does the Swallow Dream of Flying"
    artist: "Cosmo Sheldrake"
    url: https://youtu.be/oYgF5VLKUtw
  - title: "Yo pensaba que me había tocado Dios "
    artist: "Barry B, Carolina Durante"
    url: https://youtu.be/kFSrwav583o
---
