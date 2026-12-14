---
layout: default
class: devsum-slide
---

<div class="slide-inner">

<span class="title-badge">Step 4</span>
<h2 style="margin-top:10px">Decide</h2>
<p class="lede">What happens after the check.</p>

<div class="diagram-chain" style="margin-top:30px">
  <div class="diagram-node green">
    <div class="label">Pass</div>
    <div class="sub">carry on</div>
  </div>
  <div class="diagram-arrow" style="font-size:22px">or</div>
  <div class="diagram-node orange">
    <div class="label">Retry</div>
    <div class="sub">with a limit</div>
  </div>
  <div class="diagram-arrow" style="font-size:22px">or</div>
  <div class="diagram-node red">
    <div class="label">Stop</div>
    <div class="sub">ask a person</div>
  </div>
</div>

</div>

<!--
PRESENTER NOTES, DECIDE
- Rough timing: 8:30 to 9:30.
- After the check: pass and carry on, retry with a limit, or stop and ask a person.
- My publish smoke: if it fails twice, the bot opens a revert pull request and waits for my yes. Built, not yet run.
-->
