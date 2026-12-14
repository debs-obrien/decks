---
layout: default
class: devsum-slide
---

<div class="slide-inner">

<span class="title-badge">Step 3 · Verify</span>
<h2 style="margin-top:10px">Prove it happened</h2>
<p class="lede">Not "the job finished". Proof that the work is real.</p>

<div class="card-row" style="margin-top:20px">
  <div class="task-card" style="border-top:3px solid var(--red)">
    <span class="task-id" style="color:var(--red)">Weak</span>
    <h3>Exit code 0</h3>
    <p>Finished. Maybe idle. Maybe denied. Still green.</p>
  </div>
  <div class="task-card" style="border-top:3px solid var(--accent)">
    <span class="task-id" style="color:var(--accent)">Strong</span>
    <h3>Evidence</h3>
    <p>Pages visited. Test failed then passed. Live smoke on the merge SHA.</p>
  </div>
</div>

<p class="footer-note" style="font-size:28px;color:var(--text);font-weight:700;margin-top:28px">
  A check the agent can run itself, and that can fail.
</p>

</div>

<!--
PRESENTER NOTES, VERIFY
- Rough timing: 6:00 to 7:15. Spend time here. This is the heart of the talk.
- False green: job skips work and still succeeds. Or permissions deny the site and the job still passes.
- Strong verify: proof of work, red before green, post-deploy smoke.
-->
