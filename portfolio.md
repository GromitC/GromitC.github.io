---
layout: default
title: Portfolio
---
<div class="onecol">
  <p>My research enhances what visualization can do for data analytics and communication. As AI gets more capable, much of that capability stays buried in the pipeline. I make it visual, so it becomes meaningful at the interface, where humans actually think, explore, and create.</p>
</div>

<div class="onecol">
  <div class="subheader">Visual Summarization As A Skill To Abstract Complex Data</div>
  <div class="showcase-frame showcase-frame--chat">
    <iframe src="assets/showcase/tivy-chat.html" title="Scripted chat replay: TiVy used as an agent skill on 2015-16 stock prices" loading="lazy"></iframe>
  </div>
  <p>Visualization research usually asks how to show a given dataset, treating the data as a fixed input and locating novelty in the encoding or the interaction. Yet the public has read the same handful of charts, bars, lines, and a few cousins, for two centuries, and foundation models now read visualizations through that same vocabulary. So I ask a different question: given the data and these de facto charts, how should we partition the data across them so that every chart is visually clear, and how do we do it fast enough to keep the analyst in flow? This treats the data transformation stage of the visualization pipeline as a first-class design surface, with its own perceptual objectives, display-driven algorithms, and latency budget.</p>
  <p>Off-the-shelf clustering and pattern mining fall short here: their similarity metrics are not visual, they demand parameters such as exact cluster counts that analysts cannot provide upfront, and they run for hours. My insight was to use visual similarity as the metric and visual complexity as the objective. For graphs drawn as adjacency matrices, <a target="_blank" href="assets/papers/chan-vast2018.pdf">ViBr</a> (VIS 2018) treats a block the eye reads as one unit as the metric and the Minimum Description Length as the objective. For time series, <a target="_blank" href="assets/papers/chan-vis2025.pdf">TiVy</a> (VIS 2025) uses Dynamic Time Warping, so two curves of the same shape shifted by a day still count as similar, and minimizes the number of small multiples needed to cover the dataset. Locality-sensitive hashing brings both from hours to seconds.</p>
  <p>These algorithms matter more, not less, now that agents do the exploring. An agent can call a data API and write plotting code, but it cannot read 4,470 overlapping lines any better than a person can, and it has no notion of how many trends exist or how long they last. A summarization algorithm packaged as a skill gives the agent a perception layer: a guarantee that what it plots, and what it reasons over, is visually clear and arrives in seconds. The scripted replay above shows this in three chat windows, one per step: an agent fetches 4,470 NASDAQ stocks for May 2015 to May 2016, calls the TiVy skill to summarize them, and then annotates the patterns by industry sector. Use the sector dropdown in the last window to change the view.</p>
</div>

<div class="onecol">
  <div class="subheader">Generative Models for Visualization</div>
  <p>Image generation has advanced at a remarkable pace, and it is tempting to assume that visualization generation will come along for the ride. The question feels especially pressing from where I sit at Adobe, where data products and creative products increasingly meet in the same workflow: the people authoring a campaign are often the people reading the dashboard behind it. Yet when I asked today's image models to turn a bar chart into a row of pagoda towers or a line chart into a branch of cherry blossom, the results looked plausible but read as broken visualizations. Bar heights drifted from the data, trends were smoothed into decorative shapes, and pie slice angles were quietly invented. The models were not weak. Nobody had built them for this task, and visualization is not a special case of natural image generation.</p>
  <div class="chartist-grid">
    <div class="chartist-row">
      <div class="chartist-cell chartist-ref"><img src="assets/images/chartist/line_ref_1.png" alt="Reference image for the line chart" loading="lazy"></div>
      <div class="chartist-op">+</div>
      <div class="chartist-cell chartist-skel" data-target="chartist-out-line" role="button" tabindex="0" aria-label="Swap the line chart data">
        <img src="assets/images/chartist/line_ref_sk_1_1.png" alt="line chart skeleton A" class="skel-option active" data-result="assets/images/chartist/line_ref_res_1_1.png">
        <img src="assets/images/chartist/line_ref_sk_1_2.png" alt="line chart skeleton B" class="skel-option" data-result="assets/images/chartist/line_ref_res_1_2.png" loading="lazy">
        <img src="assets/images/chartist/line_ref_sk_1_3.png" alt="line chart skeleton C" class="skel-option" data-result="assets/images/chartist/line_ref_res_1_3.png" loading="lazy">
        <span class="skel-hint">&#8631; click to swap</span>
      </div>
      <div class="chartist-op">=</div>
      <div class="chartist-cell chartist-out" id="chartist-out-line">
        <img src="assets/images/chartist/line_ref_res_1_1.png" alt="Generated pictorial line chart" class="result-img">
        <img src="assets/images/chartist/line_ref_sk_1_1.png" alt="" class="skeleton-overlay">
      </div>
    </div>
    <div class="chartist-row">
      <div class="chartist-cell chartist-ref"><img src="assets/images/chartist/pie_ref_1.png" alt="Reference image for the pie chart" loading="lazy"></div>
      <div class="chartist-op">+</div>
      <div class="chartist-cell chartist-skel" data-target="chartist-out-pie" role="button" tabindex="0" aria-label="Swap the pie chart data">
        <img src="assets/images/chartist/pie_ref_sk_1_1.svg" alt="pie chart skeleton A" class="skel-option active" data-result="assets/images/chartist/pie_ref_res_1_1.png">
        <img src="assets/images/chartist/pie_ref_sk_1_2.svg" alt="pie chart skeleton B" class="skel-option" data-result="assets/images/chartist/pie_ref_res_1_2.png" loading="lazy">
        <img src="assets/images/chartist/pie_ref_sk_1_3.svg" alt="pie chart skeleton C" class="skel-option" data-result="assets/images/chartist/pie_ref_res_1_3.png" loading="lazy">
        <span class="skel-hint">&#8631; click to swap</span>
      </div>
      <div class="chartist-op">=</div>
      <div class="chartist-cell chartist-out" id="chartist-out-pie">
        <img src="assets/images/chartist/pie_ref_res_1_1.png" alt="Generated pictorial pie chart" class="result-img">
        <img src="assets/images/chartist/pie_ref_sk_1_1.svg" alt="" class="skeleton-overlay">
      </div>
    </div>
  </div>
  <p>ChArtist is a diffusion model for pictorial charts, published at <a target="_blank" href="assets/papers/xiao-cvpr2026.pdf">CVPR 2026</a>. The core idea is that visualization needs a control representation that is minimal yet semantically precise: a skeleton that encodes only the data-bearing dimensions of a chart, such as bar heights, line trends, and slice angles, and leaves everything else free for the model to imagine. A reference image supplies the look, but the two controls are composed hierarchically rather than averaged. The spatial signal gates where and how strongly the subject can act, so data fidelity anchors visual expressiveness instead of competing with it. Measuring success also needed rethinking: a bar is correct when its height matches the data regardless of its width, so we introduced a structure-aware accuracy score that follows each chart type's data-encoding dimension. Below, one reference image is combined with different data. Click the skeleton to swap the data, and hover the result to see the skeleton underneath.</p>
</div>

<div class="onecol">
  <div class="subheader">Human-AI Collaborations To Work On/With Visualizations</div>
  <p>One of the main challenges of visualization systems is the distance between intent and the interactions needed to realize a final visualization. That gap also keeps moving: as AI advances, what people expect from an interaction shifts, and an interface that closes the gap today reopens it tomorrow. Bridging intent and interaction is therefore a continuous challenge rather than a problem to be solved once.</p>
  <p>My answer is to rethink what users interact with in the first place, so that interactions mirror the ways people already communicate. Infographics are a telling case. They are how most people actually meet data, yet making one still means assembling charts and pictures first and fitting them to the message afterwards. Epigraphics, published at <a target="_blank" href="assets/papers/zhou-chi2024.pdf">CHI 2024</a> with a Best Paper Honorable Mention, is built to invert that workflow. The author writes a concise statement of what the infographic should communicate, and the system uses it as the primary source for generating and recommending every visual component. Treating natural language as a first-class interaction medium aligns the output with the designer's communicative intent from the start. Epigraphics went on stage as Project Infograph It at Adobe Summit Sneaks 2024, in front of 11,000 attendees.</p>
  <div class="showcase-frame showcase-frame--wingbeat">
    <iframe src="assets/showcase/epigraphics-wingbeat.html" title="Epigraphics example: animated wingbeat infographic" loading="lazy"></iframe>
  </div>
   <p>The example above is one of the infographics authored in the paper. On the left is the message as written. Epigraphics picks out the word "canary" and retrieves a visual of the bird, and reads the phrase about traced wing positions as a chart specification, producing the two intermediate pieces in the middle. It then arranges them into the finished infographic on the right, recreated here as a live animation.</p>
  <div class="showcase-row">
    <div class="showcase-text">
      <p>At the same time we're entering a world where AI agents do the work and humans are left with the logs. Take usability testing. We can now spin up hundreds of simulated users, each with their own persona and goals, and have them attempt tasks on an interface while thinking aloud. That's a lot of data, but it arrives as a wall of unstructured text. The bottleneck is no longer generating feedback. It's making sense of it. That's a visualization problem.</p>
      <div class="showcase-frame">
      <iframe src="assets/showcase/agent-journeys-sankey.html" title="Agent Journeys: how simulated users moved through a website" loading="lazy"></iframe>
      </div>
      <p>A part of my recent work at <a target="_blank" href="assets/papers/holter-uist2026.pdf">UIST 2026</a> proposed aggregating free-form agent reasoning into a compact visualization of behaviors, so people can run usability testing at scale. The example shown here displays 120 agent runs on a research lab website, with journeys up to 14 steps long, collapsed into 29 distinct behaviors. I believe the next paradigm of human-AI interaction is interactive visual interfaces that let people steer, interrogate, and act on agent behavior at scale.</p>
    </div>
    
  </div>
</div>

<script>
  // Embedded showcases report their content height; size each iframe to match.
  window.addEventListener('message', function (e) {
    if (!e.data || e.data.type !== 'embed-height' || !(e.data.height > 0)) return;
    document.querySelectorAll('.showcase-frame iframe').forEach(function (f) {
      if (f.contentWindow === e.source) { f.style.aspectRatio = 'auto'; f.style.height = e.data.height + 'px'; }
    });
  });
  // Click a skeleton to cycle data; the result and hover overlay follow.
  document.querySelectorAll('.chartist-skel').forEach(function (skel) {
    var options = skel.querySelectorAll('.skel-option');
    var out = document.getElementById(skel.dataset.target);
    if (!out || !options.length) return;
    var result = out.querySelector('.result-img'), overlay = out.querySelector('.skeleton-overlay'), current = 0;
    function swap() {
      options[current].classList.remove('active');
      current = (current + 1) % options.length;
      options[current].classList.add('active');
      result.src = options[current].dataset.result;
      overlay.src = options[current].src;
    }
    skel.addEventListener('click', swap);
    skel.addEventListener('keydown', function (e) { if (e.key === 'Enter' || e.key === ' ') { e.preventDefault(); swap(); } });
  });
</script>
