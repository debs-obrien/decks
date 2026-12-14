---
layout: default
class: devsum-slide
---

<div class="slide-inner center">

<h2 style="font-size:34px;margin-bottom:10px;max-width:1000px;margin-left:auto;margin-right:auto;line-height:1.15">
  A second agent reviews the first
</h2>
<p class="lede" style="margin-bottom:16px;max-width:960px">The checks on the PR passed. A second agent still found problems.</p>

<div class="card-stack" style="max-width:980px;margin:0 auto;text-align:left;gap:10px">
  <div class="task-card" style="padding:12px 16px">
    <span class="task-id" style="color:var(--red)">Found</span>
    <h3 style="font-size:22px;margin:4px 0 0">The check ran code from the PR itself.</h3>
  </div>
  <div class="task-card" style="padding:12px 16px">
    <span class="task-id" style="color:var(--accent)">Fix</span>
    <h3 style="font-size:22px;margin:4px 0 0">Run untrusted checks without secrets. Merge from main.</h3>
  </div>
  <div class="task-card" style="padding:12px 16px">
    <span class="task-id" style="color:var(--orange)">Also found</span>
    <h3 style="font-size:20px;margin:4px 0 0;line-height:1.3">A faked QA status, a file list bug, and a check that could revert good content.</h3>
  </div>
</div>

</div>

<!--
PRESENTER NOTES, SECOND AGENT
- Rough timing: 16:15 to 17:30.
- The checks on the PR passed. A second agent still found problems.
- Found: the check ran code from the PR itself.
- Fix: run untrusted checks without secrets. Merge from main.
- Also found: a faked QA status, a file list bug, and a check that could revert good content.
- Every review round found new blockers. The fixes are in, and the final re-review is still running.
- Do not say review is finished.
-->
