---
layout: default
class: devsum-slide
---

<div class="slide-inner">

<span class="title-badge">Build your own · 3</span>
<h2 style="margin-top:6px;font-size:34px">Make it safe overnight</h2>
<p class="lede" style="margin-bottom:10px;font-size:20px">Identity, alerts, and a second pair of eyes.</p>

<div class="safe-list">
  <div><span>5</span> Least-privilege bot identity</div>
  <div><span>6</span> Alert on failure. Heartbeat for missing runs.</div>
  <div><span>7</span> Human gate. Allowlist added files only.</div>
  <div><span>8</span> Never run PR code where secrets live.</div>
  <div><span>9</span> Merge pinned to the tested commit.</div>
  <div><span>10</span> Required check. Secrets on main only.</div>
  <div><span>11</span> Second agent reviews the first</div>
</div>

</div>

<style>
.safe-list {
  max-width: 980px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 8px;
}
.safe-list > div {
  display: flex;
  align-items: center;
  gap: 14px;
  background: var(--surface);
  border: 1px solid var(--code-border);
  border-radius: 12px;
  padding: 10px 14px;
  font-size: 20px;
  font-weight: 700;
  color: var(--text);
  line-height: 1.25;
}
.safe-list span {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 32px;
  height: 32px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--accent), var(--accent2));
  color: #000;
  font-weight: 800;
  font-size: 14px;
  flex-shrink: 0;
}
</style>

<!--
PRESENTER NOTES, BUILD 3
- Rough timing: 24:30 to 26:00.
- Full checklist items also live on the next two slides.
- Never run PR code where secrets live. Merge pinned to the tested commit SHA.
- Branch ruleset + required check. Secrets in an environment limited to main.
- Second agent is not optional once the first agent can change the checks.
-->
