---
layout: archive
title: "Research"
permalink: /research/
author_profile: true
---

{% include base_path %}

<style>
/* Research page: topical tag in a left gutter, title-first typography. Color is kept for the topic tags and the
   job market paper flag; links are navy text in brackets. */
.rsch-key{ font-size:.8rem; margin:.3rem 0 1.6rem; max-width:none !important; }
.rsch-key b{ font-weight:600; }
.rsch-key .hint{ color:#6b6b6b; }
html[data-theme="dark"] .rsch-key .hint{ color:#b9bdc2; }
.rsch-key .rsch-tags{ display:flex; flex-wrap:nowrap; align-items:center; gap:.4rem; margin-top:.45rem; }
.tag{ display:inline-block; font-size:.6rem; font-weight:600; letter-spacing:.02em; text-transform:uppercase;
  padding:.12rem .5rem; border-radius:1rem; white-space:nowrap; border:1px solid transparent; line-height:1.5; }
.tag.urban  { background:rgba(59,82,139,.10);  color:#33477a; border-color:rgba(59,82,139,.28); }
.tag.well   { background:rgba(33,145,140,.11); color:#13716b; border-color:rgba(33,145,140,.32); }
.tag.method { background:rgba(94,201,98,.15);  color:#2f6b33; border-color:rgba(94,201,98,.50); }
.rsch-key .rsch-tags .tag, .pub-tag .tag{ margin:0; }
.pub{ grid-template-columns:9.2rem 1fr; gap:.15rem 1.2rem; margin:0 0 1.45rem; }
.pub-tag{ padding-top:.15rem; }
.pub-title{ margin:0 0 .2rem; font-size:.94rem; font-weight:600; line-height:1.35; }
.pub-flag{ margin-left:0; font-weight:600; letter-spacing:.03em; font-size:.58rem; background:#3B528B; }
.pub-meta, .pub-journal, .pub-status{ font-size:.82rem; color:#4d5358; margin:0; line-height:1.5; }
.pub-journal{ margin:.05rem 0 0; }
.pub-fund, .pub-pres{ font-size:.72rem; color:#6b6b6b; line-height:1.5; }
.pub-fund{ margin:.25rem 0 0; }
.pub-pres{ margin:.25rem 0 0; }
.pub details{ margin:0; }
.pub details p, .pub .pub-abs{ font-size:.77rem; line-height:1.6; color:#4d5358; margin:.35rem 0 .2rem; }
.pub-links{ margin:.3rem 0 .1rem; display:flex; flex-wrap:wrap; gap:.35rem; }
.pub-links a, .pub-links button{ display:inline-block; font:inherit; font-size:.7rem; font-weight:600; line-height:1.5; white-space:nowrap;
  color:var(--ui-soft-text); background:var(--ui-soft-bg); border:1px solid var(--ui-soft-border); border-radius:4px;
  padding:.12rem .55rem; text-decoration:none !important; cursor:pointer; }
.pub-links a:hover, .pub-links button:hover, .pub-links button[aria-expanded="true"]{ background:var(--ui-soft-border); }
.pub summary{ font-size:.79rem; color:var(--global-link-color); }
.js-on .pub details > summary{ display:none; }
.pub-dag{ color:#1f4480; }
@media (max-width:50em){ .pub{ grid-template-columns:1fr; gap:.3rem; } .pub-tag{ padding-top:0; } }
@media (max-width:767px){ .rsch-key .rsch-tags{ flex-wrap:wrap; } .tag{ font-size:.66rem; }
  .pub-meta, .pub-journal, .pub-status{ font-size:.9rem; } .pub-links{ font-size:.9rem; line-height:1.8; }
  .pub details p, .pub .pub-abs{ font-size:.86rem; } .pub-fund, .pub-pres{ font-size:.8rem; } .pub-title{ font-size:1.02rem; }
  .pub-links a, .pub-links button{ font-size:.8rem; padding:.2rem .6rem; } }
html[data-theme="dark"] .tag.urban  { background:rgba(150,172,222,.13); color:#b9c8ea; border-color:rgba(150,172,222,.32); }
html[data-theme="dark"] .tag.well   { background:rgba(110,190,184,.13); color:#9fd2cd; border-color:rgba(110,190,184,.30); }
html[data-theme="dark"] .tag.method { background:rgba(140,205,142,.13); color:#b0dcb1; border-color:rgba(140,205,142,.30); }
html[data-theme="dark"] .pub-meta, html[data-theme="dark"] .pub-journal, html[data-theme="dark"] .pub-status,
html[data-theme="dark"] .pub details p, html[data-theme="dark"] .pub .pub-abs{ color:#d2d5d9; }
html[data-theme="dark"] .pub-fund, html[data-theme="dark"] .pub-pres{ color:#b9bdc2; }
html[data-theme="dark"] .pub summary{ color:var(--global-link-color); }
html[data-theme="dark"] .pub-dag{ color:#b9cbe6; }
/* clickable topic filter */
.rsch-key .tag{ cursor:pointer; user-select:none; }
.rsch-key .tag-active{ box-shadow:0 0 0 2px currentColor inset; }
.tag.all{ background:#ececec; color:#555; border-color:#cfcfcf; }
html[data-theme="dark"] .tag.all{ background:#333a44; color:#cbd2da; border-color:#454e59; }
.pub{ transition:opacity .2s; }
.pub.pub-dim{ opacity:.15; }
.pub-tag .tag.tag-off{ display:none; }  /* when a topic filter is active, hide a multi-tag paper's other-topic tags */
.pub-flag.pre{ background:#6a7480; }
.pub-dag{ font-weight:700; }
.pub-legend{ margin:-.6rem 0 1.6rem; font-size:.75rem; color:#6b6b6b; }
html[data-theme="dark"] .pub-legend{ color:#b9bdc2; }
.pub{ display:grid; align-items:start; }
.pub-tag{ display:flex; flex-direction:column; gap:.12rem; align-items:flex-start; }
.pub-body{ min-width:0; }
@media (max-width:50em){ .pub-tag{ flex-direction:row; flex-wrap:wrap; gap:.3rem; } }
.pub-flag{ display:inline-block; text-transform:uppercase; color:#fff; border:none; border-radius:1rem; padding:.12rem .6rem; vertical-align:middle; }
.pub-meta{ margin:0; } .pub-journal em{ font-style:italic; } .pub-status{ font-style:italic; }
.pub summary{ cursor:pointer; }
</style>

**Fields:** Development Economics, Urban Economics, Behavioral & Experimental Economics

**Profiles:** [Google Scholar](https://scholar.google.com/citations?user=WXqdhzsAAAAJ)

<p class="rsch-key"><b>Research topics</b> <span class="hint">(click to filter)</span><span class="rsch-tags"><span class="tag all tag-active" role="button" tabindex="0">All</span> <span class="tag urban" role="button" tabindex="0">Urban &amp; Migration</span> <span class="tag well" role="button" tabindex="0">Wellbeing &amp; Education</span> <span class="tag method" role="button" tabindex="0">Methods &amp; Replication</span></span></p>

## Working Papers

<div class="pub">
<div class="pub-tag"><span class="tag urban">Urban &amp; Migration</span></div>
<div class="pub-body">
<p class="pub-title">Feeding the City: Rural Productivity and Urban Structural Change <span class="pub-flag">Job Market Paper</span></p>
<p class="pub-meta">Solo-authored</p>
<p class="pub-links"><a href="/files/Grigoryeva_JMP.pdf">Paper</a> <a href="/files/Grigoryeva_JMP_slides.pdf">Slides (15min)</a> <a href="https://grp.cepr.org/publications/steg-policy-brief/agricultural-productivity-structural-transformation-and-urbanization">STEG Policy Brief</a></p>
<p class="pub-fund">Funding: STEG PhD Research Grant ($20,500); IHS Research &amp; Travel Grants ($12,800)</p>
<details><summary>Abstract</summary><p>Agricultural productivity in the countryside can promote structural transformation in the cities it supplies with food. Using Indonesia's Transmigration Program, I exploit as-if-random variation in settlers' familiarity with farming conditions at their destinations, which affected the productivity of transmigration villages. I show that more productive rural hinterlands shift employment in nearby cities from agriculture toward manufacturing and services. Urban households consume more food while devoting a smaller share of their budgets to it, consistent with improved food availability supporting greater spending on manufactured goods and services. The gains in food consumption are accompanied by higher incomes and household spending, suggesting improvements in urban living standards. These employment gains are larger in cities with weaker access to international food markets, in line with their greater reliance on local food supply. I use a calibrated spatial model to examine this mechanism, showing how food trade facilitates urban structural transformation that rural-to-urban migration alone would not explain. The urban response to rural productivity gains therefore depends on the cost of trading food with the hinterland and with outside markets.</p></details>
<p class="pub-pres">Presented at: CEGA Research Retreat (R²), UC Berkeley (2026); NEUDC, Cornell University (2026); UEA North American Meeting, Federal Reserve Bank of Chicago (2026, Honorable Mention, Prize for Best Student Paper); 10th Urbanization &amp; Development Conference, World Bank, Washington DC (2026); PacDev, UC Davis (2026); Development and Political Economics PhD Student Conference (DevPEC), Stanford (2026); UEA PhD Summer School, LSE (2026); University of Melbourne (2026); CEPR Paris Symposium, Paris (2025); University of Hawaii Applied Seminar (2025); Lindau Nobel Laureates Meeting, Germany (2025); IHS Migration Workshop, UC Davis (2025); Cities &amp; Development Workshop, Harvard (2024); IHS Trade Workshop, Harvard (2024); Economics of Migration Summer School, Mexico (2024)</p>
</div>
</div>

<div class="pub">
<div class="pub-tag"><span class="tag urban">Urban &amp; Migration</span><span class="tag well">Wellbeing &amp; Education</span></div>
<div class="pub-body">
<p class="pub-title">Shootings, Stress, and Tests: Exposure to Violence and Educational Trajectories in Rio de Janeiro</p>
<p class="pub-meta">with <a href="https://sites.google.com/view/viniciuspecanha/home">Vinicius Peçanha</a></p>
<p class="pub-status">Draft available upon request.</p>
<p class="pub-links"><a href="/files/Rio_Violence_Education_slides.pdf">Slides</a></p>
<p class="pub-fund">Funding: Weiss Fund ($12,900); IHS Research &amp; Travel Grant; Jacobs Social Impact Summer Research Grant ($6,000)</p>
<details><summary>Abstract</summary><p>A single high-stakes exam decides college access in much of the world, and in many cities of the Global South gun violence is routine in the weeks students sit it. We link shootings near Rio de Janeiro schools to an administrative panel that follows students from elementary school through college, comparing school-years with a shooting shortly before Brazil's national exam (ENEM) to school-years without one. Exposure lowers math scores by about 0.05 of a standard deviation, and by 0.20 among marginal students, yet on-time college entry does not move, a fairly precise null. The composition of entry changes instead: enrollment shifts from public into private institutions, take-up of federal student aid expands, and entrants avoid flagship public universities, consistent with Brazil's threshold-based admission rules. A few days of violence leaves the level of college access intact while durably re-sorting who pays for college, in which sector, and on what timeline.</p></details>
<p class="pub-pres">Presented at: LACEA-LAMES Annual Meeting, Lima, Peru (2026, upcoming); Workshop on the Economics of Education, Universidad de los Andes, Santiago, Chile (2024); Urban Economics Association, Washington DC (2022, Honorable Mention, Prize for Best Student Paper); International &amp; Development Economics Summer School, Italy (2022)</p>
</div>
</div>

<div class="pub">
<div class="pub-tag"><span class="tag well">Wellbeing &amp; Education</span></div>
<div class="pub-body">
<p class="pub-title">Economic Consequences of Improving Sleep Among the Poor through Cognitive Behavioral Therapy for Insomnia</p>
<p class="pub-meta">with <a href="https://sites.google.com/view/michelleescobar/main">Michelle Escobar Carias</a>, <a href="https://www.jpablofranco.com">Juan Pablo Franco</a>, and <a href="https://research.monash.edu/en/persons/sean-drummond/">Sean Drummond</a></p>
<p class="pub-status">Endline data collected, analysis in progress</p>
<p class="pub-fund">Funding: Weiss Fund ($24,400); CEGA Development Challenge ($20,000)</p>
<details><summary>Abstract</summary><p>Up to one in three adults report insomnia symptoms; the burden falls hardest on the urban poor. Whether poor sleep helps keep poor people poor is untested: the one field experiment raising sleep among low-income workers added time in bed without adding quality, and found no gains in cognition, productivity, or earnings. We ask whether the constraint is instead sleep quality, and test it with Cognitive Behavioral Therapy for Insomnia (CBT-I), the clinical first-line treatment, which raises sleep efficiency while leaving sleep time roughly unchanged: any economic effect cannot come from more hours of sleep. In an experiment with nearly 300 adults with insomnia symptoms in Nairobi, we compare four weeks of lay-facilitated group CBT-I with an active control, with pre-registered endpoints spanning sleep, mental health, cognition, and economic outcomes. To our knowledge, this is the first adult randomized trial of CBT-I in sub-Saharan Africa.</p></details>
<p class="pub-pres">Presented at: Advances with Field Experiments (AFE) Conference, Chicago (2026)</p>
</div>
</div>

<div class="pub">
<div class="pub-tag"><span class="tag urban">Urban &amp; Migration</span></div>
<div class="pub-body">
<p class="pub-title">Rural Spillovers of Urban Growth</p>
<p class="pub-meta">with <a href="https://www.jpchauvin.com/">Juan Pablo Chauvin</a>, <a href="https://samuelasher.com/">Sam Asher</a>, and <a href="http://paulnovosad.com/">Paul Novosad</a></p>
<p class="pub-links"><a href="/files/Rural_Spillovers_of_Urban_Growth.pdf">Paper</a></p>
<p class="pub-fund">Funding: IHS Humane Studies Fellowships ($9,500, 2023-2025)</p>
<details><summary>Abstract</summary><p>This paper estimates how urban employment growth affects population and non-farm employment in surrounding villages, and how these effects vary with distance from the city. Using census data for 256,000 Indian villages between 1998 and 2013, we identify these effects with a shift-share design that uses plausibly exogenous variation in nearby urban growth driven by national industry trends. A 10-percentage-point increase in nearby urban employment growth lowers village population growth by about 1.6 percentage points while raising non-farm employment growth by about 6.2 percentage points. Urban growth raises services employment and has no detectable effect on manufacturing. Near the city, the employment gains are largest in trade and services. Farther away, they are concentrated in resource extraction. A model in which growing cities draw workers from villages while creating demand for village services and resource products can account for these patterns and their variation with distance.</p></details>
<p class="pub-pres">Presented at: European Meeting of the Urban Economics Association (EMUEA), Barcelona (2026)</p>
</div>
</div>

## Publications

<div class="pub">
<div class="pub-tag"><span class="tag well">Wellbeing &amp; Education</span></div>
<div class="pub-body">
<p class="pub-title">Beliefs, Information Sharing, and Mental Health Care Use Among University Students <sup class="pub-dag">&dagger;</sup></p>
<p class="pub-meta">with <a href="https://alisher-batmanov.github.io/">Alisher Batmanov</a>, <a href="https://www.bruno-calderon.com/">Bruno Calderon-Hernandez</a>, <a href="https://robertoglz.github.io/">Roberto Gonzalez-Tellez</a>, and <a href="https://research.tec.mx/vivo-tec/display/PID_316616">Alejandro Guardiola-Ramirez</a></p>
<p class="pub-journal"><em>Journal of Development Economics</em> 180: 103646 (2026)</p>
<p class="pub-links"><a href="/papers/2026-06-JDE-Beliefs--information-sharing--and-mental-health-care.pdf">Paper</a> <a href="https://doi.org/10.1016/j.jdeveco.2025.103646">Journal</a> <a href="/files/Student_Mental_Health_Mex_JDE_slides.pdf">Slides</a> <a href="https://voxdev.org/topic/health/can-correcting-misconceptions-about-therapy-help-students-seek-care">VoxDev</a> <a href="https://www.socialscienceregistry.org/trials/14804">Pre-registration</a></p>
<p class="pub-fund">Funding: Weiss Fund ($14,300); UC-MX Alianza Field Research Grant ($7,600); IHS Travel Research Grants ($7,000, 2023-2024)</p>
<details><summary>Abstract</summary><p>This paper investigates the role of beliefs and stigma in shaping students' use of professional mental health services at a large private university in Mexico, where services are readily accessible. In a survey experiment with 680 students, we find that nearly 50% of students in distress do not receive professional support despite high awareness and perceived effectiveness, a substantial treatment gap. We document stigmatized beliefs correlated with this gap: three-quarters of students incorrectly believe that those in distress perform worse academically and that most students going to therapy are in severe distress. An information intervention correcting these beliefs increases students' sharing of on-campus mental health resources with peers and their willingness to recommend these resources to a friend in distress, yet it lowers willingness to pay for private therapy and does not reduce self-reported therapy use six months later.</p></details>
<p class="pub-pres">Presented at: Melbourne Institute (2026); Advances with Field Experiments (AFE) Conference (2025); Field Experiments in Developing Countries (SEEDEC), Norway (2024); IEPS Seminar, Brazil (2024); UCSD-ITAM Collaborative Workshop, UC San Diego (2023); ITAM Applied Econometrics guest lecture (2023)</p>
</div>
</div>

<div class="pub">
<div class="pub-tag"><span class="tag urban">Urban &amp; Migration</span></div>
<div class="pub-body">
<p class="pub-title">Income Strongly Moderates Climate-Driven Migration</p>
<p class="pub-meta">with <a href="https://gps.ucsd.edu/faculty-directory/gaurav-khanna.html">Gaurav Khanna</a>, <a href="https://ppolonik2.github.io/">Pascal Polonik</a>, <a href="https://jessicaswan.github.io/">Jessica Wan</a>, <a href="https://jacopolunghi.github.io/">Jacopo Lunghi</a>, and <a href="https://katericke.com/">Katharine Ricke</a></p>
<p class="pub-journal"><em>PNAS</em>, accepted (2026)</p>
<p class="pub-links"><a href="https://eartharxiv.org/repository/view/11088/">Paper</a></p>
<details><summary>Abstract</summary><p>Understanding how climate change will reshape human migration remains an open empirical challenge. Migration decisions reflect a complex interplay of environmental and socioeconomic factors, yet existing data and models have struggled to capture this interaction at a global scale. To address this, we assemble spatially granular, long-panel migration data covering nearly the entire world and develop a statistical model that captures how both climate and income dynamics shape rural-to-urban migration responses. Using this new approach, we uncover a strong and globally robust dependence of climate-driven migration on income levels, as well as a nonlinear relationship between internal migration and climate. We then use these relationships, together with international migration data, to project how immigration pressures will be shaped by the interaction between warming and income growth. Our findings show that the magnitude and geography of climate-induced migration will depend critically on how quickly incomes rise across the world.</p></details>
</div>
</div>

<div class="pub">
<div class="pub-tag"><span class="tag well">Wellbeing &amp; Education</span></div>
<div class="pub-body">
<p class="pub-title">Out-of-Class Assignments Versus Midterms: Shifting Grade Weights to Improve Student Learning in Economics</p>
<p class="pub-meta">with <a href="https://econweb.ucsd.edu/~kantonov/">Kate Antonovics</a> and <a href="https://econweb.ucsd.edu/~mfamulari/">Melissa Famulari</a></p>
<p class="pub-journal"><em>Journal of Economic Education</em>, accepted (2026)</p>
<details><summary>Abstract</summary><p>We examine whether requiring out-of-class work improves student learning using a within-class randomized controlled trial involving 1,211 students in five introductory and intermediate microeconomics courses. Treated students received a small grade weight on out-of-class work, offset by a corresponding reduction in the weight on midterm exams; for control students, out-of-class work carried no grade weight. Final exam scores are 0.21 standard deviations higher for treated students at both course levels, although the introductory-course estimate is sensitive to selective attrition. Treatment-control differences are largest toward the lower end of the final exam score distribution. We find no evidence that treatment affects other study methods or performance in concurrent courses. Shifting a small grade weight from midterms to out-of-class work can improve learning in college economics courses.</p></details>
</div>
</div>

<div class="pub">
<div class="pub-tag"><span class="tag urban">Urban &amp; Migration</span></div>
<div class="pub-body">
<p class="pub-title">Stay-at-Home Orders, Social Distancing, and Trust</p>
<p class="pub-meta">with <a href="https://sites.google.com/site/abelbrodeur/">Abel Brodeur</a> and <a href="https://sites.google.com/georgetown.edu/lamiskattan/home">Lamis Kattan</a></p>
<p class="pub-journal"><em>Journal of Population Economics</em> 34(4): 1321-1354 (2021)</p>
<p class="pub-links"><a href="https://link.springer.com/article/10.1007/s00148-021-00848-z">Journal</a></p>
<details><summary>Abstract</summary><p>A clear understanding of community response to government decisions is crucial for policy makers and health officials during the COVID-19 pandemic. In this study, we document the determinants of implementation and compliance with stay-at-home orders in the USA, focusing on trust and social capital. Using cell phone data measuring changes in non-essential trips and average distance traveled, we find that mobility decreases significantly more in high-trust counties than in low-trust counties after the stay-at-home orders are implemented, with larger effects for more stringent orders. We also provide evidence that the estimated effect on post-order compliance is especially large for confidence in the press and governmental institutions, and relatively smaller for confidence in medicine and in science.</p></details>
</div>
</div>

<div class="pub">
<div class="pub-tag"><span class="tag urban">Urban &amp; Migration</span></div>
<div class="pub-body">
<p class="pub-title">The Price Ripple Effect in the Vancouver Housing Market <sup class="pub-dag">&dagger;</sup></p>
<p class="pub-meta">with <a href="https://blogs.ubc.ca/dley/">David Ley</a></p>
<p class="pub-journal"><em>Urban Geography</em> 40(8): 1168-1190 (2019)</p>
<p class="pub-links"><a href="https://doi.org/10.1080/02723638.2019.1567202">Journal</a></p>
<p class="pub-fund">Funding: Neighborhood Change Research Grant ($11,000)</p>
<details><summary>Abstract</summary><p>Models of housing market dynamics examine the spatial diffusion of price changes from an epicenter through a regional or national network of geographic units. Less common has been the study of a ripple effect of price changes within a single metropolitan area, with implications for the erosion of residential affordability. Such trends have particular salience in the Vancouver metropolitan area, the least affordable housing market in North America. Using quarterly price data from local real estate boards, we examine price changes through municipal regions from 2005-2017, a period including several externally-induced price shocks. A time lag of three months consistently exists in the communication of price shocks from an originating epicenter to other parts of the metropolitan region, with longer lags for several more distant municipalities, confirming the presence of an intra-metropolitan ripple effect.</p></details>
</div>
</div>


<p class="pub-legend"><span class="pub-dag">&dagger;</span> (Co-)corresponding author</p>

### Large-team replication projects as a contributing author

<div class="pub">
<div class="pub-tag"><span class="tag method">Methods &amp; Replication</span></div>
<div class="pub-body">
<p class="pub-title">Reproducibility and Robustness of Economics and Political Science Research</p>
<p class="pub-meta">with <a href="https://sites.google.com/site/abelbrodeur/">Abel Brodeur</a>, <a href="https://sites.google.com/view/derekmikola/">Derek Mikola</a>, <a href="https://sites.google.com/site/nikolaimcook/home">Nikolai Cook</a>, et al. (347 authors in total; Institute for Replication)</p>
<p class="pub-journal"><em>Nature</em> 652(8108): 151-156 (2026)</p>
<p class="pub-links"><a href="https://doi.org/10.1038/s41586-026-10251-x">Journal</a></p>
<details><summary>Abstract</summary><p>Reproducibility efforts strengthen science by testing the reliability of published findings and promoting self-correction. Computational reproductions, whereby independent researchers reproduce the results of published studies, are an essential diagnostic tool. We reproduced original analyses and conducted robustness checks of 110 articles published in leading economics and political science journals with mandatory data- and code-sharing policies. More than 85% of published claims were computationally reproducible. In robustness checks, 72% of statistically significant estimates remained significant and in the same direction, and the median reproduced effect size was 99% of the originally published effect size. Six independent research teams then examined 12 pre-specified hypotheses about the determinants of robustness: teams with more experience found lower levels of robustness, and robustness did not correlate with author characteristics or data availability.</p></details>
</div>
</div>

<div class="pub">
<div class="pub-tag"><span class="tag method">Methods &amp; Replication</span></div>
<div class="pub-body">
<p class="pub-title">AI-Assisted Teams Outperform AI-Led Teams but Not Human-Only Teams in Assessing Research Reproducibility in Quantitative Social Science</p>
<p class="pub-meta">with <a href="https://sites.google.com/site/abelbrodeur/">Abel Brodeur</a>, <a href="https://valenta.dev/">David Valenta</a>, <a href="http://alexandrumarcoci.com/">Alexandru Marcoci</a>, et al. (272 authors in total; Institute for Replication)</p>
<p class="pub-journal"><em>Proceedings of the National Academy of Sciences (PNAS)</em> 123(22): e2524747123 (2026)</p>
<p class="pub-links"><a href="https://doi.org/10.1073/pnas.2524747123">Journal</a></p>
<details><summary>Abstract</summary><p>Large language models (LLMs) such as ChatGPT are transforming how scientists conduct and validate research, yet computational reproducibility and error detection remain expensive and labor-intensive. We experimentally test how collaboration between researchers and LLM assistants influences the reproduction of quantitative social science findings. We randomly assigned 288 researchers to 103 teams working under three conditions: human-only, AI-assisted (ChatGPT as a collaborative tool), or AI-led (ChatGPT with minimal human oversight). Teams reproduced published results from leading social science journals, detected coding errors, and proposed robustness checks. Human-only and AI-assisted teams achieved comparable reproduction rates (94% vs. 91%), and human-only teams identified more major coding errors. Both substantially outperformed AI-led teams, which achieved a 37% reproduction rate, detected fewer errors, and proposed weaker robustness checks. Expert human judgment currently remains indispensable for reliable empirical verification.</p></details>
</div>
</div>
## Work in Progress

<div class="pub">
<div class="pub-tag"><span class="tag well">Wellbeing &amp; Education</span></div>
<div class="pub-body">
<p class="pub-title">You're Better Than You Think: Does Revealing Hidden Talent with a Novel Assessment Improve Student Outcomes?</p>
<p class="pub-meta">with <a href="https://sites.google.com/view/michelleescobar/main">Michelle Escobar Carias</a></p>
<p class="pub-fund">Funding: NBER PhD Dissertation Fellowship on Identifying &amp; Nurturing Math Talent ($50,000); Global Talent Fund ($20,000)</p>
</div>
</div>

<div class="pub">
<div class="pub-tag"><span class="tag well">Wellbeing &amp; Education</span></div>
<div class="pub-body">
<p class="pub-title">Coping with Chronic Stress: Socio-Emotional Training for Frontline Workers</p>
<p class="pub-meta">with <a href="https://sites.google.com/view/michelleescobar/main">Michelle Escobar Carias</a></p>
<p class="pub-status">Endline in progress</p>
<p class="pub-links"><a href="https://www.socialscienceregistry.org/trials/18308">Pre-registration</a></p>
<details><summary>Abstract</summary><p>Essential public-sector workers in low- and middle-income countries (teachers, health workers, police officers) operate under chronic stress, exposure to community violence, and institutional neglect of their mental health. Burnout, anxiety, and untreated trauma are pervasive among these frontline workers, yet rigorous evidence on scalable interventions to support their wellbeing remains nearly nonexistent. This gap matters not only to the workers themselves, but also to the quality of public services they deliver. We provide experimental evidence on whether socio-emotional resilience training can improve the mental health and professional effectiveness of essential workers, focusing on public school teachers in Guatemala. We evaluate SanaMente, a trauma-informed training program that builds skills in stress recognition, emotional regulation, and supportive workplace practices, using a school-level cluster-randomized trial across 120 schools targeting 600 teachers in three municipalities in Guatemala.</p></details>
</div>
</div>

<div class="pub">
<div class="pub-tag"><span class="tag well">Wellbeing &amp; Education</span></div>
<div class="pub-body">
<p class="pub-title">Importance of Peers in Teaching: A Peer-Support Intervention on a Tutoring Platform</p>
<p class="pub-meta">with <a href="https://alisher-batmanov.github.io/">Alisher Batmanov</a> · SSRN Working Paper (2025)</p>
<p class="pub-links"><a href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5552038">Paper</a></p>
<details><summary>Abstract</summary><p>We design and test a novel tutor-training intervention on a tutoring platform, with a focus on peer-group discussions. Roughly 2,000 university-student volunteer tutors lead math sessions for around 8,000 schoolchildren. By comparing Social and Emotional Learning (SEL) training with and without peer-group discussions, we isolate the role of peer connections in improving teaching, self-confidence, and communication. Pilot results indicate that students assigned to tutors who participated in peer-group discussions show larger gains in endline math scores than those whose tutors trained individually or without SEL training; tutors trained in peer groups also feel more connected and supported.</p></details>
</div>
</div>

<div class="pub">
<div class="pub-tag"><span class="tag well">Wellbeing &amp; Education</span></div>
<div class="pub-body">
<p class="pub-title">Learning About Therapy From Friends: Conversations &amp; Treatment Take-Up Among Students</p>
<p class="pub-meta">with <a href="https://alisher-batmanov.github.io/">Alisher Batmanov</a></p>
<p class="pub-status">Designing experiment</p>
<details><summary>Abstract</summary><p>Many university students in mental distress do not seek professional help, even where counseling is free and widely regarded as effective. Information interventions that correct misperceptions about therapy have been shown to increase conversations about mental health and the sharing of resources among peers, yet their effects on individual help-seeking remain limited. In this project, we ask whether learning from friends' therapy-use experience can shift help-seeking itself. We propose a field experiment at a large university with free on-campus counseling, in which students attend small group sessions with their peers. In treated groups, a structured conversation invites participants to share how they or people close to them came to seek therapy and what the experience was like, while control groups discuss an unrelated campus topic. Our primary outcome is subsequent use of counseling services. To our knowledge, this is the first experiment to test whether learning from the lived experiences of peers moves students from talking about mental health to seeking care.</p></details>
</div>
</div>

<div class="pub">
<div class="pub-tag"><span class="tag urban">Urban &amp; Migration</span></div>
<div class="pub-body">
<p class="pub-title">Migrant Protection Protocols ("Remain in Mexico") and Procedural Fairness in U.S. Immigration Courts</p>
<p class="pub-meta">with <a href="https://sites.ucmerced.edu/amuedo-dorantes/">Catalina Amuedo-Dorantes</a></p>
<p class="pub-fund">Funding: IHS Mentorship Grant ($8,000)</p>
<details><summary>Abstract</summary><p>The Migrant Protection Protocols (MPP, "Remain in Mexico") required non-Mexican asylum seekers arriving at the U.S.&ndash;Mexico border to wait in Mexico during their immigration court proceedings. Using administrative case-level microdata from the Executive Office for Immigration Review covering over one million cases from 2012 to 2020, we estimate the causal effect of MPP on procedural-fairness outcomes with an event-study difference-in-differences design, comparing non-Mexican respondents, who could be placed in MPP, with exempt Mexican respondents in the four border courts that operated MPP dockets. MPP eligibility reduced legal representation by 7 to 13 percentage points, and a triple difference against other border-state court cities locates the decline specifically in MPP courts. In-absentia adjudication and removal also rose, but comparably elsewhere along the border. Access to counsel is an important and less visible margin through which border policy shapes participation in immigration court.</p></details>
</div>
</div>

<div class="pub">
<div class="pub-tag"><span class="tag method">Methods &amp; Replication</span></div>
<div class="pub-body">
<p class="pub-title">Robustness in Empirical Economics: A Meta-Reproduction of 66 Articles from Leading Journals</p>
<p class="pub-meta">with <a href="https://www.rwi-essen.de/en/rwi/team/person/joerg-ankel-peters">Jörg Ankel-Peters</a>, <a href="https://www.rwi-essen.de/en/rwi/team/person/gunther-bensch">Gunther Bensch</a>, <a href="https://sites.google.com/site/abelbrodeur/">Abel Brodeur</a>, et al. · Mimeo (2026)</p>
</div>
</div>

## Pre-PhD Research

<div class="pub">
<div class="pub-tag"><span class="tag urban">Urban &amp; Migration</span></div>
<div class="pub-body">
<p class="pub-title">The Latin American Urbanization Puzzle: Structural Transformation and the Colonial Past</p>
<p class="pub-meta">M.A. thesis, Department of Economics, University of British Columbia (2019)</p>
<details><summary>Abstract</summary><p>The most urbanized continent, Latin America lags on the economic development expected of its high urbanization rates. Across the region, I find that while industrialization and resource rents explain some variation, they are insufficient to account for exceptionally high urbanization. I present suggestive evidence that the colonial past created an urban system later conducive to "urbanization without growth."</p></details>
</div>
</div>

<div class="pub">
<div class="pub-tag"><span class="tag urban">Urban &amp; Migration</span></div>
<div class="pub-body">
<p class="pub-title">Factors of Urban Income Inequality in High- and Middle-Income Countries</p>
<p class="pub-meta">B.A. thesis, NRU Higher School of Economics · ECINEQ Conference Working Paper, Paris (2019)</p>
<details><summary>Abstract</summary><p>Inequality is widely studied within and across countries, but much less is known about inequality between the leading cities of different countries. I study an international cross-section of leading cities in high- and middle-income countries and propose a measure of the gap between a major city's per capita income and its country's national average. Since 2010 most countries in the sample have been catching up with their leading cities, consistent with cities acting as engines of growth. Reading the cross-section through a structural transformation lens, and clustering cities by a principal component approach, I find convergence both between clusters of developed- and developing-country cities and within clusters of similarly developed cities. Cities growing faster in population and per capita income show a wider city-country gap, while a stronger national economy and a larger primary-sector share in city output narrow it.</p></details>
</div>
</div>

<div class="pub">
<div class="pub-tag"><span class="tag urban">Urban &amp; Migration</span></div>
<div class="pub-body">
<p class="pub-title">Slums of Hope: Opportunities in the Developing World</p>
<p class="pub-meta">TEDxUBC talk, University of British Columbia (2019) · <a href="https://www.ted.com/talks/idaliya_grigoryeva_slums_of_hope_opportunities_in_the_developing_world">Watch on TED</a></p>
</div>
</div>

<script>
/* Put an "Abstract" button first in each entry's row of paper buttons. Without JavaScript the native
   "Abstract" triangle stays, so nothing is hidden from anyone. */
(function(){
  document.body.classList.add('js-on');
  [].forEach.call(document.querySelectorAll('.pub-body'), function(body){
    var det=body.querySelector('details'); if(!det) return;
    var row=body.querySelector('.pub-links');
    if(!row){ row=document.createElement('p'); row.className='pub-links'; body.insertBefore(row, body.querySelector('.pub-fund, details, .pub-pres')); }
    var b=document.createElement('button'); b.type='button'; b.textContent='Abstract'; b.setAttribute('aria-expanded','false');
    b.addEventListener('click', function(){ det.open=!det.open; b.setAttribute('aria-expanded', det.open ? 'true' : 'false'); });
    row.insertBefore(b, row.firstChild);
    row.parentNode.insertBefore(det, row.nextSibling);
  });
})();
</script>

<script>
(function(){
  var key=document.querySelector('.rsch-key'); if(!key) return;
  var pubs=[].slice.call(document.querySelectorAll('.pub'));
  var topics=['urban','well','method'];
  var tags=[].slice.call(key.querySelectorAll('.tag'));
  var allBtn=key.querySelector('.tag.all');
  var pubTags=[].slice.call(document.querySelectorAll('.pub-tag .tag'));
  function clear(){ pubs.forEach(function(p){p.classList.remove('pub-dim');}); pubTags.forEach(function(t){t.classList.remove('tag-off');}); tags.forEach(function(t){t.classList.remove('tag-active');}); key.removeAttribute('data-active'); if(allBtn) allBtn.classList.add('tag-active'); }
  function apply(topic){ pubs.forEach(function(p){ var ts=p.querySelectorAll('.pub-tag .tag'); var match=false; for(var i=0;i<ts.length;i++){ if(ts[i].classList.contains(topic)){ match=true; ts[i].classList.remove('tag-off'); } else { ts[i].classList.add('tag-off'); } } if(match) p.classList.remove('pub-dim'); else p.classList.add('pub-dim'); }); }
  if(allBtn){
    allBtn.addEventListener('click',clear);
    allBtn.addEventListener('keydown',function(e){ if(e.key==='Enter'||e.key===' '){ e.preventDefault(); clear(); } });
  }
  tags.forEach(function(tag){ var t=null; for(var i=0;i<topics.length;i++){ if(tag.classList.contains(topics[i])) t=topics[i]; } if(!t) return;
    function toggle(){ if(key.getAttribute('data-active')===t){ clear(); } else { clear(); key.setAttribute('data-active',t); tag.classList.add('tag-active'); if(allBtn) allBtn.classList.remove('tag-active'); apply(t); } }
    tag.addEventListener('click',toggle);
    tag.addEventListener('keydown',function(e){ if(e.key==='Enter'||e.key===' '){ e.preventDefault(); toggle(); } });
  });
})();
</script>
