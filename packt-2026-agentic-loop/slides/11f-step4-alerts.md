---
layout: default
class: devsum-slide
---

<div class="slide-inner step-slide">

<h2 style="font-size:28px;margin-bottom:2px">Step 4: Alerts when jobs fail</h2>
<p style="font-size:18px;font-weight:700;color:#091a28;margin:0 0 6px;max-width:1040px;line-height:1.3">Since today, scheduled jobs (bug hunt, bug fix, and a weekly test on the live site) open an alert issue when they fail.</p>

<div class="shot-wrap">
  <img src="../public/proof/step4-ci-alert-issue-755.png" alt="GitHub ci-alert issue opened by scheduled-failure-alert after an Endform failure" />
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
  height: 420px;
}
.step-slide .shot-wrap img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: top center;
  display: block;
}
</style>

<!--
PRESENTER NOTES, STEP 4
- Rough timing: 14:40 to 15:20.
- Since today, scheduled jobs open an alert issue when they fail. Visual is the public ci-alert issue from scheduled-failure-alert.
- Do not say the scheduled bug hunt is green. Those failed on bad credentials until today. Only today's manual hunt runs passed.
- The last Endform failure was a PDF worker setup problem on Endform's machines, fixed in #752. A run on a PR then passed 243 tests. Next scheduled run 21 Dec.
- This alert came from a manual Endform run. The same alert covers scheduled runs.
- Still to add: an alert when a scheduled job never starts.
-->
