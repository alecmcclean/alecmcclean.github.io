---
layout: default
---

<div class="hero">
<div class="hero-text">
<h1>Alec McClean</h1>
<p class="hero-headline">I build AI models for cancer prognosis and treatment selection, and develop statistical methods for causal inference.</p>
<p class="hero-role">Research Scientist at <a href="https://www.ataraxis.ai/">Ataraxis AI</a></p>
<ul class="icon-links">
<li><a href="https://scholar.google.com/citations?user=lsB4VsUAAAAJ&amp;hl=en">{% include icon.html name="scholar" %}<span>Scholar</span></a></li>
<li><a href="https://github.com/alecmcclean">{% include icon.html name="github" %}<span>GitHub</span></a></li>
<li><a href="https://www.linkedin.com/in/alec-mcclean/">{% include icon.html name="linkedin" %}<span>LinkedIn</span></a></li>
<li><a href="https://bsky.app/profile/alecmcclean.bsky.social">{% include icon.html name="bluesky" %}<span>Bluesky</span></a></li>
<li><a href="mailto:amcclean@alumni.cmu.edu">{% include icon.html name="email" %}<span>Email</span></a></li>
<li><a href="files/Alec_McClean_CV.pdf">{% include icon.html name="cv" %}<span>CV</span></a></li>
</ul>
</div>
<div class="profile-picture">
<img src="{{ site.baseurl }}/files/am_pp.png" alt="Alec McClean" />
</div>
</div>

## Current work

At [Ataraxis AI](https://www.ataraxis.ai/), I work on AI models that combine pathology images with clinical data to estimate a patient's prognosis and how much they stand to benefit from chemotherapy. Recent papers:

* [Validation on the SWOG-8814 trial](https://www.medrxiv.org/content/10.64898/2026.10.21.26366092v1) in node-positive, HR+ breast cancer, presented at *SABCS 2026*
* [Chemotherapy benefit in the TAILORx trial](https://www.medrxiv.org/content/10.64898/2026.09.12.26362500v2) in node-negative, HR+/HER2- breast cancer, presented at *SABCS 2026*
* [Causal multi-modal AI](https://arxiv.org/abs/2609.13567) for personalized chemosensitivity prediction

---
## News

{% assign news = site.data.news %}
<ul class="news-list">
{% for item in news %}<li{% if forloop.index > 5 %} class="news-older"{% endif %}><span class="news-date">({{ item.date }})</span> {{ item.text | markdownify | remove: '<p>' | remove: '</p>' | strip }}</li>
{% endfor %}</ul>
{% if news.size > 5 %}<button class="news-toggle" aria-expanded="false">Show older</button>{% endif %}

---
## Background

Before joining Ataraxis AI, I was a Postdoctoral Fellow in the [Division of Biostatistics](https://med.nyu.edu/departments-institutes/population-health/divisions-sections-centers/biostatistics/) at NYU Grossman School of Medicine, where I worked with [Iván Díaz](https://www.idiaz.xyz/) and [Wenbo Wu](https://www.wenbowu.me/) on theory and methods at the intersection of statistics, machine learning, and causal inference, with applications in healthcare. I also collaborated with the [Tech & Society Lab](https://www.anxiousgeneration.com/research) to assess the causal effects of social media use on mental health. I received my PhD in [Statistics from Carnegie Mellon University](http://stat.cmu.edu/), where I was advised by [Zach Branson](https://sites.google.com/site/zjbranson/?pli=1) and [Edward Kennedy](https://www.ehkennedy.com/), and worked closely with [Siva Balakrishnan](https://www.stat.cmu.edu/~siva/) and [Larry Wasserman](https://www.stat.cmu.edu/~larry/).

My research develops nonparametric statistical methods that leverage machine learning to estimate causal effects from complex observational and longitudinal data, with an emphasis on robustness to assumption violations and statistical efficiency in high-dimensional settings. This work has been recognized with the [Tom Ten Have Award](https://sci-info.org/tom-ten-have-award/) for exceptional research in causal inference. Recently, I have focused on longitudinal causal inference, developing new interventions and efficient sequential double machine learning estimators that address positivity violations.

---
## Selected papers
[Google Scholar](https://scholar.google.com/citations?user=lsB4VsUAAAAJ&hl=en) and [most recent CV](files/Alec_McClean_CV.pdf)

{::nomarkdown}
{% include papers.html %}
{:/nomarkdown}

--- 
## Software
Contributor to [`npcausal`](https://github.com/ehkennedy/npcausal) package

---
## Teaching
### As Course Instructor
* *Introduction to Statistical Inference* (Summer 2022 and Spring 2024)

### As Teaching Assistant

* *Introduction to Statistical Inference* (Spring 2024 - Head TA)
* *Intermediate Statistics 36-705* (Fall 2023 - Head TA)
* *Optum Summer Undergraduate Research Experience* (Summer 2023)
* *Introduction to Causal Inference 36-318* (Spring 2022 and 2023)
* *Foundations and Modern Causal Inference* (Fall 2022)
* *Statistical Reasoning with R* 90-711 (Fall 2020 and 2021 - Head TA)
* *Methods for Statistics and Data Science* (Summer 2021)
* *Advanced Methods for Data Analysis* (Spring 2021 - Head TA)
* *Modern Regression* (Fall 2019)

--- 

## Service
* Reviewer for *ACIC 2024*, the *American Journal of Epidemiology*, the *Annals of Statistics*, *Behavioral Research Methods*, *Bernoulli*, *Biometrika*, *JASA Theory & Methods*, *Observational Studies*, the *Review of Economics and Statistics*, and *Statistics in Medicine*
* CMU Statistics Student Activities Committee representative
* Pittsburgh ASA CMU student representative

<br/><br/>
