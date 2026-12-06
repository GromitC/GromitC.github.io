---
layout: default
title: Home
---

<div class="two-col">
  <div class="col-left">
    <img id="portrait" src="assets/images/portrait.png" alt="Portrait of Gromit Yeuk-Yin Chan">
    <div class="contact"><i class="fa fa-envelope"></i> gromit.y.chan(at)gmail(dot)com</div>
    <div class="contact"><i class="fa fa-twitter"></i> <a href="https://twitter.com/GromitC">GromitC</a> &nbsp; <i class="fa fa-graduation-cap"></i> <a href="https://scholar.google.com/citations?user=t7tR7O0AAAAJ">Google Scholar</a></div>
    <div class="news-feed">
      {% for item in site.data.news %}
      <div class="news-item"><span class="news-date">{{ item.date }}</span> — {{ item.text | strip }}</div>
      {% endfor %}
    </div>
  </div>

  <div class="col-right">
    <div class="subheader">Welcome</div>
    <div class="subsubheader">About Me:</div>
    My name is Gromit Yeuk-Yin CHAN (陳若然), a Senior Research Scientist in Adobe Research.
    <br>
    I received my PhD in Computer Science from New York University in 2021, advised by <a target="_blank" href="https://ctsilva.github.io/">prof. Claudio T. Silva</a> and <a target="_blank" href="https://vgc.poly.edu/~juliana/">prof. Juliana Freire</a>.
    Before that, I obtained my double degree in Computer Engineering and Business Management from HKUST in 2016.
    My research focus has been mainly in the area of Visualization, Data Management and Human Computer Interaction, including large scale data visualization, Machine Learning algorithms and Generative AI models, and creativity support tools.
    As a research scientist, I develop and transfer visualization, database, and HCI technologies to Adobe Experience Cloud.
    <br>
    <br>
    Here are two projects that keep me busy these days:
    <div class="busy-grid">
      <figure class="busy-item">
        <img src="assets/images/home/coworker-genui.jpg" alt="Adobe CoWorker building a marketing campaign from a prompt, with audience, brand kit, and analytics cards">
        <figcaption><strong>Generative UIs for CoWorker</strong><br>Integrating interactive visualizations as generative UIs into Adobe CoWorker.</figcaption>
      </figure>
      <figure class="busy-item">
        <img src="assets/images/home/express-assistant.jpg" alt="Adobe Express AI Assistant editing a pineapple soda poster from chat prompts">
        <figcaption><strong>Agentic Evaluation for Express Assistant</strong><br>Large scale agentic evaluations on Adobe Express AI Assistant.</figcaption>
      </figure>
    </div>
    Here's what I've shipped to Adobe products (see my <a href="assets/cv/CV-Gromit.pdf">CV</a> for the full list):
    <div class="busy-grid busy-grid--three">
      <figure class="busy-item">
        <img src="assets/images/home/audience-agent.jpg" alt="Audience Agent result card showing a newly created audience with its profile count, status, and definition">
        <figcaption><strong><a target="_blank" href="https://business.adobe.com/products/sensei/ai-assistant.html">AI Assistant</a> and <a target="_blank" href="https://experienceleague.adobe.com/en/docs/cx-enterprise-ai/experience-cloud-ai/agents/audience">Audience Agent</a></strong><br>Text-to-knowledge-graph-SQL and text-to-segment-definition modeling. Adobe Experience Platform, 2024 to 2026.</figcaption>
      </figure>
      <figure class="busy-item">
        <img src="assets/images/home/intelligent-captions.jpg" alt="Customer Journey Analytics line chart with Intelligent Captions describing anomalies, min, max, spike, and decline">
        <figcaption><strong><a target="_blank" href="https://research.adobe.com/news/intelligent-captions-transforming-data-into-actionable-accessible-words/">Intelligent Captions</a></strong><br>Natural-language chart summaries. Adobe Analytics and Experience Platform, 2022 and 2024.</figcaption>
      </figure>
      <figure class="busy-item">
        <img src="assets/images/home/html-converter.jpg" alt="Journey Optimizer Email Designer with the Html converter panel and Convert button">
        <figcaption><strong><a target="_blank" href="https://experienceleague.adobe.com/en/docs/journey-optimizer/using/email/design-email/start-creating-content/existing-content">HTML Email Converter</a></strong><br>Turns existing HTML emails into editable designs. Adobe Journey Optimizer, 2023.</figcaption>
      </figure>
    </div>
    I publish at leading scientific venues in Visualization, Data Management, and Human-Computer Interaction, including <strong>VIS, CHI, UIST, SIGMOD, VLDB, KDD, WWW, and CVPR</strong>. My work has received a <strong>Best Paper Award at INLG 2023</strong>, a <strong>Best Paper Honorable Mention at CHI 2024</strong>, and a <strong>Best Demo Honorable Mention at SIGMOD 2017</strong>.
    My research has also led to <strong>25 US patents</strong>, and three <strong>Adobe Summit Sneaks</strong>: <a target="_blank" href="https://www.youtube.com/watch?v=o8azsdA0ozU">Project Style Blast</a> (2022), <a target="_blank" href="https://www.youtube.com/watch?v=XSMO9-7pcq8">Project Infograph It</a> (2024), and <a target="_blank" href="https://research.adobe.com/news/the-research-behind-project-get-savvy/">Project Get Savvy</a> (2025), with press coverage in <a target="_blank" href="https://www.fastcompany.com/9106869 1/adobes-new-ai-tool-can-turn-anyone-into-an-infographics-wiz">Fast Company</a> and <a target="_blank" href="https://www.zdnet.com/article/adobe-shares-sneak-peeks-of-what-its-future-generative-ai-products-could-look-like/">ZDNET</a>. I have mentored <strong>more than ten research interns</strong> at Adobe, whose work with me has appeared at CHI, UIST, CVPR, and VLDB.
    <br>
    <br>
    I serve as <strong>Supporter Chair for IEEE VIS 2027</strong> and <strong>Systems Track Chair for the VLDB DASHSys Workshop 2026</strong>, and on the program committees of CHI, VIS, DIS, AAAI, and WWW.
    <br>
    <br>
    I am constantly looking for interns and collaborators to work on research projects in VIS/DB/HCI. Please send me an email to reach out and learn more.
  </div>
</div>
