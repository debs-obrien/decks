---
layout: default
class: devsum-slide
---

<div class="slide-inner prim-slide">

<h2 style="font-size:38px;margin-bottom:6px">Five building blocks</h2>
<p class="lede" style="margin-bottom:18px">From Anthropic's always-on write-up. Mapped onto the loop.</p>

<div class="prim-grid">
  <div class="prim-card" style="border-color:var(--blue)">
    <div class="prim-name">Event inbox</div>
    <div class="prim-map">→ Trigger</div>
    <p>PRs and labels start it.</p>
  </div>
  <div class="prim-card" style="border-color:var(--orange)">
    <div class="prim-name">Timers</div>
    <div class="prim-map">→ Trigger</div>
    <p>Cron. Plus a heartbeat.</p>
  </div>
  <div class="prim-card" style="border-color:var(--purple)">
    <div class="prim-name">Memory</div>
    <div class="prim-map">→ Act</div>
    <p>Links, not secret copies.</p>
  </div>
  <div class="prim-card" style="border-color:var(--accent)">
    <div class="prim-name">Permissions</div>
    <div class="prim-map">→ Act</div>
    <p>Short-lived tokens.</p>
  </div>
  <div class="prim-card" style="border-color:var(--pink)">
    <div class="prim-name">Outbox</div>
    <div class="prim-map">→ Decide</div>
    <p>Quiet on success.</p>
  </div>
</div>

</div>

<style>
.slidev-layout.devsum-slide .slide-inner.prim-slide {
  display: flex;
  flex-direction: column;
  justify-content: center;
  min-height: 640px;
  margin-top: 0;
  margin-bottom: 0;
}
.prim-grid {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 12px;
  margin-top: 0;
}
.prim-card {
  background: var(--surface);
  border: 2px solid var(--code-border);
  border-radius: 14px;
  padding: 16px 12px;
  min-height: 180px;
}
.prim-name {
  font-size: 22px;
  font-weight: 850;
  line-height: 1.15;
  color: var(--text);
  margin-bottom: 6px;
}
.prim-map {
  font-size: 16px;
  font-weight: 700;
  color: var(--accent);
  margin-bottom: 10px;
  letter-spacing: 0.2px;
}
.prim-card p {
  font-size: 17px;
  line-height: 1.35;
  color: var(--text-dim);
  margin: 0;
}
</style>

<!--
PRESENTER NOTES, FIVE BUILDING BLOCKS
- Rough timing: 10:15 to 12:00.
- Source: Anthropic, "Building always-on agents". Names checked: event inbox, timers, memory, permissions, outbox.
- Say "building blocks" on stage, not "primitives".
- Walk left to right. One sentence each.
- Outbox: start quiet. Only ping me when something fails twice or goes missing.
- Permissions: short-lived tokens. Do not claim the whole loop is PAT-free. Copilot steps still use a PAT.
- Heartbeat = a check that scheduled runs actually started.
-->
