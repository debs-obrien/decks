---
layout: default
class: devsum-slide
---

<div class="slide-inner">

<span class="title-badge">Step 1</span>
<h2 style="margin-top:10px">Trigger</h2>
<p class="lede">Something starts it. Pick one.</p>

<div class="diagram-chain" style="margin-top:28px">
  <div class="diagram-node blue">
    <div class="label" style="font-size:24px">Schedule</div>
    <div class="sub">daily fix</div>
  </div>
  <div class="diagram-arrow">→</div>
  <div class="diagram-node purple">
    <div class="label">Label</div>
    <div class="sub">picks work</div>
  </div>
  <div class="diagram-arrow">→</div>
  <div class="diagram-node green">
    <div class="label">Event</div>
    <div class="sub">PR opened</div>
  </div>
</div>

</div>

<!--
PRESENTER NOTES, TRIGGER
- Rough timing: 4:00 to 5:00.
- Daily fix is a schedule. It picks issues by label. The label does not trigger the job.
- Sunday hunt is also a schedule. A content PR event starts the publish checks.
- Keep it concrete. One trigger per loop.
-->
