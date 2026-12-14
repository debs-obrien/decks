---
layout: default
class: devsum-slide
---

<div class="slide-inner">

<span class="title-badge">Step 1</span>
<h2 style="margin-top:10px">Trigger</h2>
<p class="lede">What starts the loop.</p>

<div class="diagram-chain" style="margin-top:28px">
  <div class="diagram-node blue">
    <div class="label" style="font-size:22px">Every Sunday morning</div>
  </div>
  <div class="diagram-arrow">→</div>
  <div class="diagram-node purple">
    <div class="label" style="font-size:20px">When I add a label to a pull request</div>
  </div>
  <div class="diagram-arrow">→</div>
  <div class="diagram-node green">
    <div class="label" style="font-size:20px">When someone opens a pull request</div>
  </div>
</div>

</div>

<!--
PRESENTER NOTES, TRIGGER
- Rough timing: 5:00 to 6:00.
- A trigger is what starts the loop.
- Examples on stage: every Sunday morning; when I add a label to a pull request; when someone opens a pull request. My real bug hunt runs Sundays at 06:00 UTC. My fix job runs daily at 07:00 UTC.
- Pick one trigger per loop.
-->
