---
layout: default
class: devsum-slide
---

<div class="slide-inner center">

<h2 style="margin-bottom:16px">A second agent reviewing the first</h2>

<p class="statement" style="font-size:40px;max-width:1000px;line-height:1.15">
  Green checks on the PR were not enough.<br>
  <span class="accent">A second agent reviewing the first one's work was.</span>
</p>

<div class="card-stack" style="max-width:960px;margin:28px auto 0;text-align:left">
  <div class="task-card">
    <span class="task-id" style="color:var(--red)">Caught</span>
    <h3 style="font-size:24px">The gate was running the PR's own code</h3>
    <p>So a PR could rewrite the check and still look green.</p>
  </div>
  <div class="task-card">
    <span class="task-id" style="color:var(--accent)">Fix shape</span>
    <h3 style="font-size:24px">Untrusted check. Trusted merge from main's code.</h3>
    <p>Plus more issues the independent review found that I had missed.</p>
  </div>
</div>

</div>

<!--
PRESENTER NOTES, SECOND AGENT
- Rough timing: 19:00 to 21:00.
- Independent review found the gate running PR code, plus edits slipping through, a YAML escape, javascript: podcast links, SVG thumbnails, and QA that could pass a broken entry. Pick two for the room.
- Quote rewritten without a semicolon, same meaning.
- Who checks the checker?
-->
