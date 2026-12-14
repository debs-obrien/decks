---
layout: default
class: devsum-slide
---

<div class="slide-inner step-slide">

<h2 style="font-size:28px;margin-bottom:2px">Step 4: Alerts when jobs fail</h2>
<p style="font-size:18px;font-weight:700;color:#091a28;margin:0 0 2px;max-width:1040px">Scheduled jobs (bug hunt, bug fix, and a weekly test on the live site) tell me when they fail.</p>
<p style="font-size:16px;color:#4a6a82;margin:0 0 6px;max-width:1040px">A silent failure is worse than a loud one.</p>

<div class="shot-wrap">
  <img src="../public/proof/step4-scheduled-agent-bug-fix.png" alt="Agent bug fix scheduled runs green from 4 to 14 December" />
</div>

<p style="text-align:center;font-size:17px;font-weight:700;color:#b45309;margin:8px 0 0">Still to add: an alert when a scheduled job never starts.</p>

</div>

<style>
.step-slide .shot-wrap {
  max-width: 1040px;
  margin: 0 auto;
  border: 1px solid var(--code-border);
  border-radius: 10px;
  overflow: hidden;
  background: #fff;
  height: 400px;
}
.step-slide .shot-wrap img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: top left;
  display: block;
}
</style>

<!--
PRESENTER NOTES, STEP 4
- Rough timing: 14:40 to 15:20.
- What: scheduled jobs tell me when they fail. Visual is the daily Agent bug fix runs, green from 4 to 14 Dec.
- Do not say the scheduled bug hunt is green. Those failed on bad credentials until today. Only today's manual hunt runs passed.
- Do not say the weekly live-site Endform runs are green. 7 Dec and 14 Dec failed on a test setup problem that is being fixed.
- Still to add: an alert when a scheduled job never starts. Failure alerts exist. Missed-start alerts do not.
-->
