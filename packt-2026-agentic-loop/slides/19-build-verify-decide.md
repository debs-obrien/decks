---
layout: default
class: devsum-slide
---

<div class="slide-inner">

<span class="title-badge">How to build your own · 2 / 3</span>
<h2 style="margin-top:10px;font-size:42px">Prove, then decide</h2>
<p class="lede">This is where most loops stay weak.</p>

<div class="card-row" style="margin-top:22px;gap:18px">
  <div class="task-card" style="border-left:4px solid var(--accent)">
    <span class="task-id" style="color:var(--accent)">3. Verify</span>
    <h3>Write the check that proves it happened</h3>
    <p>Not exit code alone. Evidence: pages, screenshots, red then green, live smoke.</p>
  </div>
  <div class="task-card" style="border-left:4px solid var(--orange)">
    <span class="task-id" style="color:var(--orange)">4. Decide</span>
    <h3>Pass, retry, or stop and ask</h3>
    <p>Cap retries. Anything irreversible waits for a human.</p>
  </div>
</div>

</div>

<!--
PRESENTER NOTES, BUILD 2
- Rough timing: 23:15 to 24:30.
- Ask the room: "What would prove your agent actually did the job?"
- Plant a canary if the job is "find bugs". Prove the hunter can hunt.
-->
