---
layout: default
class: devsum-slide
---

<div class="slide-inner">

<span class="title-badge">Step 1 · Trigger</span>
<h2 style="margin-top:10px">Something starts the loop</h2>
<p class="lede">A schedule, a label, a pull request, a webhook. One clear start.</p>

<div class="diagram-chain" style="margin-top:28px">
  <div class="diagram-node blue">
    <div class="icon">⏰</div>
    <div class="label">Cron</div>
    <div class="sub">Sunday hunt</div>
  </div>
  <div class="diagram-arrow">→</div>
  <div class="diagram-node purple">
    <div class="icon">🏷️</div>
    <div class="label">Label</div>
    <div class="sub">Ready to fix</div>
  </div>
  <div class="diagram-arrow">→</div>
  <div class="diagram-node green">
    <div class="icon">📩</div>
    <div class="label">Event</div>
    <div class="sub">PR opened</div>
  </div>
</div>

<p class="footer-note">Pick one trigger first. Not five.</p>

</div>

<!--
PRESENTER NOTES, TRIGGER
- Rough timing: 4:00 to 5:00.
- Example from my site: Sunday schedule starts the hunt. A content PR starts the publish checks.
- Keep it concrete. One trigger per loop.
-->
