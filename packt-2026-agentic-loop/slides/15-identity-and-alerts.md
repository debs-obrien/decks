---
layout: default
class: devsum-slide
---

<div class="slide-inner">

<h2 style="font-size:32px;margin-bottom:14px">A bot account, not my personal token</h2>

<div class="card-stack" style="max-width:980px;margin:0 auto;gap:10px">
  <div class="task-card" style="padding:12px 16px">
    <h3 style="margin:0;font-size:20px">A token is a password for a script. My personal one can do everything I can.</h3>
  </div>
  <div class="task-card" style="padding:12px 16px">
    <h3 style="margin:0;font-size:20px">A GitHub App is a bot account. It gets a new short-lived key each run and can only touch one repo.</h3>
  </div>
  <div class="task-card" style="padding:12px 16px">
    <h3 style="margin:0;font-size:20px">Since today, if a run fails, it opens an alert.</h3>
  </div>
  <div class="task-card" style="padding:12px 16px">
    <h3 style="margin:0;font-size:20px">Still to add: an alert when a run never starts.</h3>
  </div>
</div>

</div>

<!--
PRESENTER NOTES, BOT ACCOUNT
- Rough timing: 23:40 to 24:30.
- A token is a password for a script. My personal one can do everything I can. That is how silent weeks of failure happened.
- A GitHub App is a bot account with a short-lived key and one repo.
- Since today, if a run fails, it opens an alert. Heartbeat for missing runs is still to add.
- Do not claim the whole loop is PAT-free. Copilot steps still use a PAT.
-->
