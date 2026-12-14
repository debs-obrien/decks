---
layout: default
class: devsum-slide
---

<div class="slide-inner">

<h2 style="font-size:40px">Identity and silence</h2>
<p class="lede">Two fixes that stop "green and quiet" from lying to you.</p>

<div class="card-row" style="margin-top:18px;gap:18px">
  <div class="task-card" style="border-top:3px solid var(--blue)">
    <span class="task-id" style="color:var(--blue)">Identity</span>
    <h3>GitHub App bot</h3>
    <p>Short-lived tokens. Scoped to one repo. Least privilege. Not my personal account.</p>
  </div>
  <div class="task-card" style="border-top:3px solid var(--orange)">
    <span class="task-id" style="color:var(--orange)">Alert</span>
    <h3>Silence is never success</h3>
    <p>Fail loudly. Alert on denial, bad credentials, and missing runs. Quiet only when work is proven.</p>
  </div>
</div>

<p class="footer-note" style="font-size:26px;margin-top:28px;color:var(--text);font-weight:700">
  Bots are "it". I stay the human at the risk gate.
</p>

</div>

<!--
PRESENTER NOTES, IDENTITY AND ALERTS
- Rough timing: 18:00 to 19:00.
- Personal token expiry is how I got silent weeks of failure and false greens.
- App mints short-lived tokens. One repo. No long-lived personal PAT in the loop.
- Do not show secrets, token names as values, or emails.
-->
