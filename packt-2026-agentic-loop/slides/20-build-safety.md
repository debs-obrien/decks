---
layout: default
class: devsum-slide
---

<div class="slide-inner">

<span class="title-badge">Build your own · 3</span>
<h2 style="margin-top:10px">Make it safe overnight</h2>
<p class="lede">Three trust habits. The full list is next.</p>

<div class="card-row" style="margin-top:22px;gap:16px">
  <div class="task-card" style="border-left:4px solid var(--blue)">
    <span class="task-id" style="color:var(--blue)">5-6</span>
    <h3>Bot identity and alerts</h3>
  </div>
  <div class="task-card" style="border-left:4px solid var(--orange)">
    <span class="task-id" style="color:var(--orange)">7-10</span>
    <h3>Human gate. Secrets stay on main.</h3>
  </div>
  <div class="task-card" style="border-left:4px solid var(--accent)">
    <span class="task-id" style="color:var(--accent)">11</span>
    <h3>Second agent reviews the first</h3>
  </div>
</div>

</div>

<!--
PRESENTER NOTES, BUILD 3
- Rough timing: 24:30 to 26:00.
- Keep this short on stage. Full checklist is the next two slides.
- 5 Least-privilege bot identity
- 6 Alert on failure. Heartbeat for missing runs.
- 7 Human gate. Allowlist added files only.
- 8 Never run PR code where secrets live.
- 9 Merge pinned to the tested commit SHA.
- 10 Required check. Secrets on main only.
- 11 Second agent reviews the first
- Branch ruleset + required check. Secrets in an environment limited to main.
- Second agent is not optional once the first agent can change the checks.
-->
