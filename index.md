---
title: About
permalink: /
description: >-
  Gideon Nakibinge is a data scientist and statistician researching
  privacy-preserving machine learning, with an MSc in Computer Science at
  Makerere University and an MS in Statistics at Wuhan University of Technology.
---
{% assign a = site.author %}
<section class="hero">
  {% include hero-plot.svg %}
  <div class="wrap hero-inner">
    <div>
      <p class="eyebrow">Data Science · Statistics · Privacy-Preserving ML</p>
      <h1>Gideon Nakibinge</h1>
      <p class="tagline">I build <span class="grad">statistically rigorous, privacy-preserving</span> machine learning for problems that matter in Africa, from secure fraud detection in mobile money to health and climate.</p>
      <p class="summary">MSc candidate in Computer Science (Data Science &amp; AI) at Makerere University, MS student in Statistics at Wuhan University of Technology, and Data Analyst at Save the Children International.</p>
      <div class="actions">
        <a class="btn btn-primary" href="{{ '/research/' | relative_url }}">View research {% include icon.html name="arrow" %}</a>
        <a class="btn btn-ghost" href="{{ '/cv/' | relative_url }}">Curriculum vitae</a>
        {% include social.html %}
      </div>
    </div>
    <div class="hero-photo">
      <div class="portrait-frame">
        <picture>
          <source type="image/webp" srcset="{{ '/assets/images/gideon-260.webp' | relative_url }} 260w, {{ '/assets/images/gideon-520.webp' | relative_url }} 520w" sizes="(max-width: 820px) 62vw, 260px">
          <img src="{{ '/assets/images/gideon-520.jpg' | relative_url }}"
               srcset="{{ '/assets/images/gideon-260.jpg' | relative_url }} 260w, {{ '/assets/images/gideon-520.jpg' | relative_url }} 520w"
               sizes="(max-width: 820px) 62vw, 260px"
               width="520" height="520" alt="Portrait of Gideon Nakibinge" fetchpriority="high">
        </picture>
        <span class="portrait-badge"><span class="dot"></span>Open to research collaboration</span>
      </div>
    </div>
  </div>
</section>

<section class="stats" aria-label="At a glance">
  <div class="wrap">
    <div class="stats-grid">
      <div class="stat"><span class="num">5<small>+ yrs</small></span><span class="lbl">Applied data analysis in research and development</span></div>
      <div class="stat"><span class="num">2</span><span class="lbl">Graduate programmes in progress: CS and Statistics</span></div>
      <div class="stat"><span class="num">3.9<small>/5</small></span><span class="lbl">CGPA, B.Sc. Statistics, Makerere University</span></div>
      <div class="stat"><span class="num">4</span><span class="lbl">Professional societies and research groups</span></div>
    </div>
  </div>
</section>

<section class="section" id="about">
  <div class="wrap about-grid">
    <div>
      <p class="kicker">About</p>
      <div class="section-head"><h2>Statistics meets secure machine learning</h2></div>
      <p>My research focuses on <strong>privacy-preserving machine learning</strong>, with an emphasis on secure fraud detection in mobile money systems through <strong>homomorphic encryption</strong> and modern machine learning models. I am also interested in applications of AI to health and climate.</p>
      <p>Alongside my studies I work as a <strong>Data Analyst at Save the Children International</strong> on the Saving Women and Premature Babies (SWAP) project, where I design and review quantitative and qualitative assessment tools, oversee data collection and analysis, and support monitoring, evaluation and research for evidence-based decision-making.</p>
      <p>I hold a B.Sc. in Statistics (Statistical Computing) from Makerere University and have worked as a Quantitative Researcher at Vashi Impact Group and as a Data Analyst at Bronkar (U) Limited.</p>
      <p class="quote">I believe in the transformative power of computational technology and intelligence to tackle complex societal challenges and improve people's lives.</p>
    </div>
    <div>
      <div class="panel">
        <h3>Research interests</h3>
        <ul class="chips">
          <li>Privacy-preserving ML</li><li>Homomorphic encryption</li><li>Fraud detection</li>
          <li>Digital financial services</li><li>Statistical learning</li><li>Explainable AI</li>
          <li>Time-series forecasting</li><li>AI for health</li><li>AI for climate</li>
        </ul>
      </div>
      <div class="panel" style="margin-top:1.25rem">
        <h3>Listen: audio introduction</h3>
        {% include audio-player.html %}
      </div>
    </div>
  </div>
</section>

<section class="section alt" id="projects">
  <div class="wrap">
    <p class="kicker">Selected work</p>
    <div class="section-head">
      <h2>Research &amp; projects</h2>
      <a class="more" href="{{ '/research/' | relative_url }}">All research {% include icon.html name="arrow" %}</a>
    </div>
    <div class="cards">
      {% include project-card.html viz="viz-ppml.svg" status="In progress" url="/research/#ppml"
         title="Privacy-Preserving ML for Mobile Money Fraud Detection"
         meta="MSc research · Makerere University"
         summary="Training and evaluating fraud-detection models on homomorphically encrypted transactions, so sensitive financial data is never exposed in plaintext."
         tags="homomorphic encryption, XGBoost, fraud detection" %}
      {% include project-card.html viz="viz-stats.svg" status="In progress" url="/research/#ms-statistics"
         title="MS in Statistics"
         meta="Wuhan University of Technology · since Oct 2026"
         summary="Graduate training in statistical theory and methodology, building on an undergraduate foundation in statistical computing."
         tags="statistical inference, modelling" %}
      {% include project-card.html viz="viz-ts.svg" status="Manuscript" muted=true url="/research/#forecasting"
         title="Trustworthy Deep Learning for Stock Index Forecasting"
         meta="Co-authored paper"
         summary="A hybrid RNN–LSTM model with attention and explainability for accurate, interpretable multi-step stock index forecasts."
         tags="LSTM, attention, explainable AI" %}
      {% include project-card.html viz="viz-health.svg" status="Exploratory" muted=true url="/research/#health-climate"
         title="AI for Health and Climate"
         meta="Sub-Saharan Africa"
         summary="Exploratory machine learning on healthcare and climate-education datasets in Sub-Saharan Africa."
         tags="AI for social good, health data" %}
    </div>
  </div>
</section>

<section class="section" id="skills">
  <div class="wrap">
    <p class="kicker">Toolkit</p>
    <div class="section-head"><h2>Skills &amp; methods</h2></div>
    <div class="skills">
      <div class="panel">
        <h3><span class="ix">01</span> Statistics &amp; research</h3>
        <ul class="chips"><li>Statistical modelling</li><li>Survey &amp; assessment design</li><li>Quantitative analysis</li><li>Qualitative analysis</li><li>Monitoring &amp; evaluation</li><li>Data collection</li></ul>
      </div>
      <div class="panel">
        <h3><span class="ix">02</span> Machine learning</h3>
        <ul class="chips"><li>Gradient boosting (XGBoost)</li><li>Deep learning</li><li>RNN / LSTM</li><li>Attention models</li><li>Explainable AI</li><li>Time-series forecasting</li></ul>
      </div>
      <div class="panel">
        <h3><span class="ix">03</span> Privacy &amp; security</h3>
        <ul class="chips"><li>Homomorphic encryption</li><li>Privacy-preserving ML</li><li>Secure analytics on sensitive data</li></ul>
      </div>
    </div>
    <p class="small muted" style="margin-top:1rem"><span class="todo">Add programming languages and tools, e.g. Python, R, SQL, Stata, TenSEAL</span></p>
  </div>
</section>

<section class="section alt" id="experience">
  <div class="wrap two-col">
    <div>
      <p class="kicker">Experience</p>
      <h3>Professional</h3>
      <ol class="timeline">
        <li class="current"><span class="when">2022 – present</span><p class="title">Data Analyst</p><span class="org">Save the Children International</span><p>Saving Women and Premature Babies (SWAP) project.</p></li>
        <li><span class="when">Jan – Jun 2025</span><p class="title">Quantitative Researcher</p><span class="org">Vashi Impact Group</span></li>
        <li><span class="when">2021 – 2022</span><p class="title">Data Analyst</p><span class="org">Bronkar (U) Limited</span></li>
      </ol>
    </div>
    <div>
      <p class="kicker">Education</p>
      <h3>Academic</h3>
      <ol class="timeline">
        <li class="current"><span class="when">Oct 2026 – present</span><p class="title">MS in Statistics</p><span class="org">Wuhan University of Technology</span></li>
        <li class="current"><span class="when">2023 – 2027 (expected)</span><p class="title">MSc in Computer Science</p><span class="org">Makerere University</span><p>Data Science &amp; AI</p></li>
        <li><span class="when">2017 – 2020</span><p class="title">B.Sc. in Statistics</p><span class="org">Makerere University</span><p>Statistical Computing · CGPA 3.9/5.0</p></li>
      </ol>
    </div>
  </div>
</section>

<section class="section" id="affiliations">
  <div class="wrap">
    <p class="kicker">Community</p>
    <div class="section-head"><h2>Professional affiliations</h2></div>
    <ul class="chips">
      <li>Uganda Statistical Society</li><li>African Data Science Association</li>
      <li>AI for Finance Research Group, Makerere University</li><li>Python Uganda</li>
    </ul>
  </div>
</section>

<section class="section" style="padding-top:0">
  <div class="wrap">
    <div class="cta">
      <div>
        <h2>Let's collaborate</h2>
        <p>Open to research collaborations, data science projects and speaking invitations.</p>
      </div>
      <a class="btn btn-primary" href="mailto:{{ a.email }}">{% include icon.html name="mail" %} {{ a.email }}</a>
    </div>
  </div>
</section>
