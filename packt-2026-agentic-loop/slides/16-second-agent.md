---
layout: default
class: devsum-slide
---

<div class="slide-inner center">

<h2 style="font-size:32px;margin-bottom:10px;max-width:1000px;margin-left:auto;margin-right:auto;line-height:1.2">
  A second agent caught what the checks missed
</h2>

<div class="card-stack" style="max-width:980px;margin:16px auto 0;text-align:left;gap:12px">
  <div class="task-card" style="padding:14px 16px">
    <h3 style="font-size:22px;margin:0;line-height:1.3">My checks passed. The reviewer found the check ran code from the pull request itself.</h3>
  </div>
  <div class="task-card" style="padding:14px 16px">
    <h3 style="font-size:22px;margin:0;line-height:1.3">Fix: untrusted checks get no secrets, and the merge runs main's code.</h3>
  </div>
</div>

</div>

<!--
PRESENTER NOTES, SECOND AGENT
- Rough timing: 21:30 to 23:00.
- My checks passed. The reviewer found the check ran code from the pull request itself.
- Fix: untrusted checks get no secrets, and the merge runs main's code.
- Also found (notes only): a faked QA status, a file list bug, and a check that could revert good content.
- Plain analogy for me only: like letting the person being inspected write the inspection. Do not put that on stage.
- Every review round found new problems. The fixes went in and it was merged today.
-->
