---
layout: default
class: devsum-slide
---

<div class="slide-inner center">

<span class="title-badge">Step 5 · Repeat</span>
<h2 style="margin-top:10px">The loop turns again</h2>
<p class="lede" style="margin-bottom:28px">Same trigger. Same verify. Better next time because failures become checks.</p>

<div class="diagram-chain" style="max-width:1000px">
  <div class="diagram-node blue"><div class="label">Trigger</div></div>
  <div class="diagram-arrow">→</div>
  <div class="diagram-node purple"><div class="label">Act</div></div>
  <div class="diagram-arrow">→</div>
  <div class="diagram-node green"><div class="label">Verify</div></div>
  <div class="diagram-arrow">→</div>
  <div class="diagram-node orange"><div class="label">Decide</div></div>
  <div class="diagram-arrow">→</div>
  <div class="diagram-node pink"><div class="label">Repeat</div></div>
</div>

<p style="font-size:30px;font-weight:800;margin-top:34px;max-width:900px;margin-left:auto;margin-right:auto">
  Every silent failure should become a check.
</p>

</div>

<!--
PRESENTER NOTES, REPEAT
- Rough timing: 8:15 to 9:00.
- OpenAI harness idea in plain words: when something fails, add the missing capability. Don't just "try harder".
- This is the bridge into always-on agents.
-->
