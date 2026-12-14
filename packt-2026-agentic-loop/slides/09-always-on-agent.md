---
layout: default
class: devsum-slide
---

<div class="slide-inner center">

<h2>Always-on agents</h2>
<p class="lede">The same loop, running when I'm not there.</p>

<div class="card-row" style="max-width:960px;margin:28px auto 0;gap:20px">
  <div class="task-card" style="text-align:left">
    <span class="task-id">With me there</span>
    <h3>I catch the 401</h3>
  </div>
  <div class="task-card" style="text-align:left;border-color:var(--accent)">
    <span class="task-id" style="color:var(--accent)">Always on</span>
    <h3>The loop has to notice itself</h3>
  </div>
</div>

<p class="footer-note" style="margin-top:28px;font-size:20px">
  Credit: Anthropic, "Building always-on agents"
</p>

</div>

<!--
PRESENTER NOTES, ALWAYS-ON
- Rough timing: 9:00 to 10:15.
- Always-on is not a smarter model. It is the loop plus the stuff around it so it can run unattended.
- Harness (say once in notes, not on stage) = the surrounding system that runs the loop.
- Source: https://claude.com/resources/articles/building-always-on-agents
- Next slide maps the five building blocks: event inbox, timers, memory, permissions, outbox.
-->
