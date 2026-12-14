---
layout: default
class: devsum-slide
---

<div class="slide-inner center">

<h2>Always-on agents</h2>
<p class="lede">Agents that run on a trigger or a schedule, without me starting them.</p>

<div class="card-row" style="max-width:960px;margin:28px auto 0;gap:20px">
  <div class="task-card" style="text-align:left">
    <span class="task-id">When I run it</span>
    <h3>I see when it fails.</h3>
  </div>
  <div class="task-card" style="text-align:left;border-color:var(--accent)">
    <span class="task-id" style="color:var(--accent)">When it runs on its own</span>
    <h3>It has to tell me when it fails.</h3>
  </div>
</div>

<p class="footer-note" style="margin-top:28px;font-size:20px">
  Credit: Anthropic, "Building always-on agents"
</p>

</div>

<!--
PRESENTER NOTES, ALWAYS-ON
- Rough timing: 10:15 to 11:15.
- Always-on means it starts on a trigger or schedule without me.
- If I start it, I see failures. If it runs alone, it has to tell me when it fails.
- Failure alert for the bug hunt, bug fix and weekly Endform run, added today. A heartbeat for runs that never start is still to add.
- Source: https://claude.com/resources/articles/building-always-on-agents
-->
