---
layout: default
class: devsum-slide
---

<div class="slide-inner">

<span class="title-badge">Step 3</span>
<h2 style="margin-top:10px">Check it worked</h2>
<p class="lede">How you know the task really happened.</p>

<div class="card-row" style="margin-top:16px">
  <div class="task-card" style="border-top:3px solid var(--red)">
    <span class="task-id" style="color:var(--red)">Not enough</span>
    <h3>The job finished without errors.</h3>
  </div>
  <div class="task-card" style="border-top:3px solid var(--accent)">
    <span class="task-id" style="color:var(--accent)">Better</span>
    <h3>Proof, like the pages it visited or a test passing on the live site.</h3>
  </div>
</div>

<p style="font-size:22px;color:var(--dark-navy);font-weight:700;margin:22px auto 0;max-width:980px;text-align:center">
  The check is the test. Mine uses Playwright on the preview, and a weekly run on the live site.
</p>

</div>

<!--
PRESENTER NOTES, CHECK
- Rough timing: 7:00 to 8:30.
- Finished without errors is not enough. You need proof the task happened.
- The check is the test. Mine uses Playwright on the preview, and a weekly run on the live site.
- Live site: weekly Endform run. The publish live check is built but has not run on real content.
-->
