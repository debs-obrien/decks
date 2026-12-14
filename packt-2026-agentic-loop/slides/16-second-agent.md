---
layout: default
class: devsum-slide
---

<div class="slide-inner center">

<h2 style="font-size:34px;margin-bottom:10px;max-width:1000px;margin-left:auto;margin-right:auto;line-height:1.15">
  Green checks were not enough
</h2>
<p class="lede" style="margin-bottom:16px;max-width:960px">Two independent reviewers found blockers the other missed.</p>

<div class="card-stack" style="max-width:980px;margin:0 auto;text-align:left;gap:10px">
  <div class="task-card" style="padding:12px 16px">
    <span class="task-id" style="color:var(--red)">Caught</span>
    <h3 style="font-size:22px;margin:4px 0 0">The gate ran the PR's own code</h3>
  </div>
  <div class="task-card" style="padding:12px 16px">
    <span class="task-id" style="color:var(--accent)">Fix</span>
    <h3 style="font-size:22px;margin:4px 0 0">Untrusted check. Trusted merge from main.</h3>
  </div>
  <div class="task-card" style="padding:12px 16px">
    <span class="task-id" style="color:var(--orange)">Also</span>
    <h3 style="font-size:20px;margin:4px 0 0;line-height:1.3">Faked QA status. Hidden file list. Smoke that could revert healthy content.</h3>
  </div>
</div>

</div>

<!--
PRESENTER NOTES, SECOND AGENT
- Rough timing: 19:00 to 21:00.
- Reviewers found blockers. Do not say review is finished.
- This morning a second agent found two more blockers. Those were fixed. Final re-review is still running.
- Gate running PR code is the big one. Fix: untrusted check with no secrets, trusted merge from main, pinned to the commit SHA.
- Third card full wording: A faked "QA passed" status, a file-list bug that hid every file, a smoke check that could revert healthy content.
- Who checks the checker?
-->
