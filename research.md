---
title: Research
eyebrow: Research
heading: Research & projects
lede: Privacy-preserving machine learning, statistics, and trustworthy AI for real-world problems in Africa.
permalink: /research/
description: >-
  Research projects by Gideon Nakibinge: privacy-preserving machine learning
  for mobile money fraud detection, an MS in Statistics at Wuhan University of
  Technology, explainable deep learning for forecasting, and AI for health and climate.
---
<div class="content"><div class="wrap">

<h2>Current projects</h2>

<article class="project" id="ppml">
  <div>
    <span class="status">Dissertation in final revision</span>
    <h3>Privacy-Preserving Machine Learning for Mobile Money Fraud Detection</h3>
    <p>Mobile money is the backbone of digital payments across East Africa, and fraud detection on these platforms depends on highly sensitive transaction data. This project studies how fraud-detection models can be trained and evaluated on <strong>homomorphically encrypted</strong> transaction data, allowing a third party to compute on the data without ever seeing it in plaintext.</p>
    <p>The system runs <strong>encrypted inference</strong> for both gradient-boosted trees (XGBoost) and a neural network. On the MoMTSim synthetic mobile money dataset (about 1.7 million transactions), the encrypted models make exactly the same decisions as their unencrypted versions, at about 28 ms per transaction for encrypted XGBoost; the encrypted neural network scores over 340,000 transactions in under a minute in batch mode. The dissertation also adds account-history features to improve detection of rare fraud cases.</p>
    <ul class="chips mono"><li>homomorphic encryption</li><li>privacy-preserving ML</li><li>XGBoost</li><li>fraud detection</li><li>encrypted inference</li></ul>
    <p class="small">Related: <a href="#dp-credit">differentially private credit risk prediction</a> (under review).</p>
  </div>
  <aside><dl>
    <dt>Programme</dt><dd>MSc Computer Science, Makerere University</dd>
    <dt>Timeline</dt><dd>2023 – 2027</dd>
    <dt>Supervisor</dt><dd>Mr. Denish Azamuke</dd>
    <dt>Data</dt><dd>MoMTSim synthetic mobile money transactions</dd>
    <dt>Code</dt><dd><a href="https://github.com/NAKIBINGEGIDEON/privacy-preserving-fraud-detection">GitHub repository</a></dd>
  </dl></aside>
</article>

<article class="project" id="ms-statistics">
  <div>
    <span class="status">In progress</span>
    <h3>Offline Multi-Objective Optimization</h3>
    <p class="muted small" style="margin:0">MS in Statistics research · Wuhan University of Technology</p>
    <p>My MS research at Wuhan University of Technology is in <strong>data optimization</strong>. I am currently working on <strong>offline multi-objective optimization</strong>: many real problems involve several objectives that pull against each other, and evaluating new candidate solutions can be expensive or impossible. Offline methods learn from a fixed, previously collected dataset to find a set of good trade-off (Pareto-optimal) solutions without further costly evaluations.</p>
    <p>I am developing a method that combines <strong>stacked surrogate models</strong> with <strong>front-weighted model selection</strong>, and pools candidate solutions from several search pipelines before choosing the final set. It is benchmarked on real-world engineering problems (the RE suite) and a portfolio-optimization problem against leading offline methods, including IBMS (Liu, Wang &amp; Jin, 2023), DOMOO, and NSGA-II/III. Results so far are consistently competitive or better, with the largest gains on harder, small-data problems with three or more objectives. A first paper is in preparation.</p>
    <ul class="chips mono"><li>data optimization</li><li>multi-objective optimization</li><li>offline optimization</li><li>Pareto front</li><li>surrogate models</li><li>evolutionary algorithms</li></ul>
  </div>
  <aside><dl>
    <dt>Programme</dt><dd>MS Statistics, Wuhan University of Technology, China</dd>
    <dt>Started</dt><dd>October 2026</dd>
    <dt>Output</dt><dd>Paper 1 in preparation</dd>
    <dt>Funding</dt><dd>Chinese Government (CSC) Scholarship</dd>
    <dt>Supervisor</dt><dd><span class="todo">to add</span></dd>
  </dl></aside>
</article>

<h2>Earlier and ongoing work</h2>

<article class="project" id="dp-credit">
  <div>
    <span class="status">Under review</span>
    <h3>Credit Risk Prediction with Differentially Private Machine Learning and Synthetic Data</h3>
    <p>Credit scoring needs data that is often scarce and tightly regulated. This study examines the <strong>privacy–utility trade-off</strong> in credit risk modelling by generating synthetic loan data with Conditional Tabular GANs (CTGAN) and training <strong>differentially private</strong> classifiers, including DP variants of logistic regression, decision trees and Gaussian naive Bayes.</p>
    <ul class="chips mono"><li>differential privacy</li><li>synthetic data</li><li>CTGAN</li><li>credit scoring</li></ul>
  </div>
  <aside><dl>
    <dt>Authors</dt><dd>B. Lakot, G. Nakibinge, D. Azamuke, M. Katarahweire, E. Bainomugisha</dd>
    <dt>Affiliation</dt><dd>Department of Computer Science, Makerere University</dd>
    <dt>Status</dt><dd>Under review · <a href="{{ '/publications/' | relative_url }}">Publications</a></dd>
  </dl></aside>
</article>

<article class="project" id="forecasting">
  <div>
    <span class="status muted">Manuscript</span>
    <h3>Trustworthy Deep Learning for Stock Index Forecasting</h3>
    <p>A hybrid RNN–LSTM architecture with attention and explainability for multi-step stock index forecasting, aimed at forecasts that are both accurate and interpretable.</p>
    <ul class="chips mono"><li>LSTM</li><li>attention</li><li>explainable AI</li><li>time series</li></ul>
  </div>
  <aside><dl>
    <dt>Role</dt><dd>Co-author</dd>
    <dt>Status</dt><dd><span class="todo">submitted / published, venue</span></dd>
  </dl></aside>
</article>

<article class="project" id="health-climate">
  <div>
    <span class="status muted">Exploratory</span>
    <h3>AI for Health and Climate</h3>
    <p>Exploratory work applying machine learning to healthcare and climate-education datasets in Sub-Saharan Africa.</p>
    <ul class="chips mono"><li>AI for social good</li><li>health data</li><li>climate education</li></ul>
  </div>
  <aside><dl>
    <dt>Region</dt><dd>Sub-Saharan Africa</dd>
  </dl></aside>
</article>

</div></div>
