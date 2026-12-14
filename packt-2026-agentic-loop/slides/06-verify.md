---
layout: default
class: devsum-slide
---

<div class="slide-inner">

<span class="title-badge">Step 3</span>
<h2 style="margin-top:10px">Check it worked</h2>
<p class="lede">Finished is not the same as happened.</p>

<div class="card-row" style="margin-top:20px">
  <div class="task-card" style="border-top:3px solid var(--red)">
    <span class="task-id" style="color:var(--red)">Weak</span>
    <h3>Exit code 0</h3>
    <p>Green, but maybe idle.</p>
  </div>
  <div class="task-card" style="border-top:3px solid var(--accent)">
    <span class="task-id" style="color:var(--accent)">Strong</span>
    <h3>Proof</h3>
    <p>Pages visited. Live smoke after deploy.</p>
  </div>
</div>

</div>

<!--
PRESENTER NOTES, VERIFY / CHECK
- Rough timing: 6:00 to 7:15. Spend time here. This is the heart of the talk.
- False green: job skips work and still succeeds. Or permissions deny the site and the job still passes.
- Strong check: proof of work, red before green, live smoke after deploy.
- Smoke test = a short live check that the key pages still work.
- A check the agent can run itself, and that can fail.
-->
