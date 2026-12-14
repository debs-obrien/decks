---
layout: default
class: devsum-slide
---

<div class="slide-inner">

<h2>Identity and alerts</h2>
<p class="lede">So silence can't look like success.</p>

<div class="card-row" style="margin-top:18px;gap:18px">
  <div class="task-card" style="border-top:3px solid var(--blue)">
    <span class="task-id" style="color:var(--blue)">Identity</span>
    <h3>GitHub App bot</h3>
    <p>Short-lived tokens. One repo.</p>
  </div>
  <div class="task-card" style="border-top:3px solid var(--orange)">
    <span class="task-id" style="color:var(--orange)">Alert</span>
    <h3>Tell me when it fails</h3>
    <p>Next: a heartbeat for runs that never start.</p>
  </div>
</div>

</div>

<!--
PRESENTER NOTES, IDENTITY AND ALERTS
- Rough timing: 18:00 to 19:00.
- Personal token expiry is how I got silent weeks of failure and false greens.
- The alert bot is now a GitHub App: short-lived tokens, one repo.
- Do not claim the whole loop is PAT-free. The Copilot steps still use a PAT.
- Heartbeat = a check that scheduled runs actually started.
- I stay the human at the risk gate. Say that out loud if it fits.
-->
