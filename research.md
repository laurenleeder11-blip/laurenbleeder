---
layout: page
permalink: /research/
title: research
description: Reproductive governance, spatial inequality, and disability, housing, and health.
nav: true
nav_order: 2
---

<p>
  <a href="https://orcid.org/0000-0002-4425-8826" target="_blank"><i class="ai ai-orcid"></i> ORCID</a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/laurenleeder/" target="_blank"><i class="fa-brands fa-linkedin"></i> LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="/publications/"><i class="fa-solid fa-book"></i> Publications</a>
  <!-- Google Scholar: once you have your profile URL, paste this in above, replacing the URL:
  &nbsp;·&nbsp;
  <a href="https://scholar.google.com/citations?user=YOUR_ID" target="_blank"><i class="ai ai-google-scholar"></i> Google Scholar</a>
  -->
</p>

## Reproductive Governance

### Pronatalist Political Economy (MA thesis)

My MA thesis, **"Abortion as a Lens on Health Governance in the Post-Dobbs United States,"** develops an original theoretical framework, **Pronatalist Political Economy (PPE)**. PPE explains how three interlocking mechanisms work together as one system of abortion governance and produce unequal outcomes across states:

- **Legal restrictions:** state abortion and telehealth laws
- **Ideological infrastructure:** crisis pregnancy centers, which are overwhelmingly Christian organizations offering pseudo-medical services
- **Structural conditions:** clinic geography, insurance, and poverty

Drawing on Gramsci, Althusser, Foucault, Mies, Dorothy Roberts, and reproductive justice scholarship, the framework treats crisis pregnancy centers as ideological infrastructure that governs at a distance from the state. To test it, I built the **Abortion Governance Dataset**, an original dataset of 31 variables across all 50 states and Washington, D.C. The dataset introduces a ratio of crisis pregnancy centers to abortion clinics, which ranges from roughly 0.15 to 1 in some states to about 45 to 1 in others. I presented this work as a finalist in Georgia State's 2026 Three Minute Thesis competition, and I am developing it into a journal article.

**[Read more about the framework, data, and findings →](/research/pronatalist-political-economy/)**

### Current project: Mapping reproductive governance in Georgia and Molise, Italy

My current project extends Gannon and Pullan's typology of regional abortion policy ("sanctuaries, islands, and deserts") to ask how institutions are arranged _inside_ abortion deserts. It pairs a quantitative spatial model of Georgia counties with a case study of Molise, Italy, comparing the locations of abortion providers, anti-abortion organizations (crisis pregnancy centers in Georgia and _Centri di Aiuto alla Vita_ in Italy), and general reproductive health care. Earlier work, presented at the 2026 Atlanta Studies Symposium, found that Georgia's crisis pregnancy centers are spread across the state while abortion facilities cluster in a few metro areas, and that nearly all crisis pregnancy centers are in counties with below-average OB-GYN density. _(In progress)_

### Future directions

Building on these projects, I plan to study reproductive governance across spatial, transnational, and digital scales, including the international networks that link anti-abortion organizations across countries.

## Disability, Housing, and Health (iCORD Lab)

### Housing conditions for disabled veterans

Using IPUMS microdata and an original state-level database of veterans' resources, our team found that disabled veterans face higher risks of poor housing conditions than either nondisabled veterans or disabled nonveterans, and that existing resources do not close that gap.

- Article: [_Cityscape_ 28(1), 2026](https://www.huduser.gov/portal/periodicals/cityscape/vol28num1/article1.html)
- News coverage: [Graduate Researchers in Georgia State's iCORD Lab Uncover Housing Risks Facing Disabled Veterans](https://news.gsu.edu/2026/08/24/graduate-researchers-in-georgia-states-icord-lab-uncover-housing-risks-facing-disabled-veterans/) (Georgia State University News)

### Disability and housing as a social determinant of health

- Article: ["Disabled and Left Behind: U.S. Poor Housing through a Social Determinants of Health Lens," _Journal of Public Health Research_, 2026](https://doi.org/10.1177/22799036261426204)

### Community integration and health among disabled adults

A study of how community integration relates to mental and overall health among disabled adults, co-led with Iris (Jingyun) Pi. Our presentation of this work won **second place for oral presentations** at the Georgia State University Graduate Conference (November 2026; [Georgia State announcement](https://gsu.meritpages.com/stories/Lauren-Leeder-Wins-Second-Place-at-Georgia-State-University-s-Graduate-Conference/204451013)). _(Manuscript in progress)_

### Earlier work on disability and housing

- Sellers, Pasciuti, Tilder, **Leeder**, and Anderson. "When It Rains, It Pours: Compounding Housing Issues and Precarity Among Disabled Adults in the United States, 2019–2022." [_Urban Science_ 8(4), 2024](https://doi.org/10.3390/urbansci8040251)
- Research briefs: _Veterans and Disability_ (2026); _Disability and Housing Cost Burden_ (2025); _Livability vs. Affordability_ (2025)

## Presentations

<div class="row">
{% for photo in site.data.photos %}
  <div class="col-sm-6 col-md-4 mb-4">
    <a href="{{ '/assets/img/photos/' | append: photo.file | relative_url }}" target="_blank">
      <img src="{{ '/assets/img/photos/' | append: photo.file | relative_url }}" alt="{{ photo.caption | escape }}" loading="lazy" class="img-fluid rounded z-depth-1" style="width: 100%; height: 240px; object-fit: cover; object-position: center {% if photo.focus == 'center' %}50%{% elsif photo.focus == 'bottom' %}85%{% else %}20%{% endif %};">
    </a>
    <div class="caption">{{ photo.caption }}</div>
  </div>
{% endfor %}
</div>

<blockquote class="instagram-media" data-instgrm-permalink="https://www.instagram.com/p/Df-K2e0l9vS/" data-instgrm-version="14" style="max-width: 540px; width: 100%; margin: 1rem auto;">
  <a href="https://www.instagram.com/p/Df-K2e0l9vS/" target="_blank">View this post from Georgia State University on Instagram</a>
</blockquote>
<script async src="https://www.instagram.com/embed.js"></script>

## Highlights from LinkedIn

<div class="row">
{% for post in site.data.linkedin %}
  <div class="col-md-6 mb-4">
    <p><strong>{{ post.title }}</strong></p>
    <iframe src="https://www.linkedin.com/embed/feed/update/{{ post.urn }}?collapsed=1" height="{{ post.height | default: 627 }}" width="100%" style="max-width: 504px; border: 0;" loading="lazy" allowfullscreen title="LinkedIn post: {{ post.title | escape }}"></iframe>
  </div>
{% endfor %}
</div>

## All presentations

- **Second Place, Oral Presentation.** "Disabled Adults in the U.S.: Community Integration and Health Outcomes Under Social Determinants of Health." With Iris (Jingyun) Pi and iCORD Lab co-authors. Georgia State University Graduate Conference, November 2026. [Georgia State announcement](https://gsu.meritpages.com/stories/Lauren-Leeder-Wins-Second-Place-at-Georgia-State-University-s-Graduate-Conference/204451013)
- **Panelist.** "Reproductive Governance from a Comparative Perspective: China and the United States." With Iris (Jingyun) Pi, Zohana Afrin, and Jun Yang. Georgia Sociological Association, October 2026.
- "Mapping Misinformation: Crisis Pregnancy Centers and Unequal Reproductive Healthcare Access Across Georgia." Atlanta Studies Symposium, May 2026.
- "Working Side By Side with Side By Side, Atlanta's Brain Injury Clubhouse." With iCORD Lab co-authors. GSU Sociology Conference, April 2026.
- **Three Minute Thesis (3MT) Finalist.** "Abortion as a Lens on Health Governance." Georgia State University, March 2026.
- "Abortion as a Lens on Health Governance." Poster. Georgia State University Graduate Conference for Research, Scholarship, and Creativity, February 2026.
- "Abortion as a Lens on Health Governance: Law, Ideology, and Infrastructure." Georgia Sociological Association, November 2025.
- "Community Integration and Health Outcomes for Disabled Adults: A Comparative Study of Urban and Rural Settings." With iCORD Lab co-authors. Georgia Sociological Association, November 2025.
- "The Map Back to Home: Where Do Atlantans Live after Catastrophic, Rehabilitation Care?" With iCORD Lab co-authors. Atlanta Studies Symposium, May 2025.
- "Disabled Women in the American South: The Compounding Effects of Marginalized Identities." With iCORD Lab co-authors. WGS South Conference, March 2025.
- "Prevalence of Housing Issues for Disabled Adults" and "Disparities in Housing Challenges Between Disabled and Non-Disabled Adults in the U.S." Posters. American Congress of Rehabilitation Medicine (ACRM), October 2024.
- "Abortion: Examining Birth Control Usage Nationally." Center for Neighborhood and Community Conference, Georgia State University, May 2023.

For the full list with all co-authors, download my [CV](/assets/pdf/Leeder_CV.pdf).
