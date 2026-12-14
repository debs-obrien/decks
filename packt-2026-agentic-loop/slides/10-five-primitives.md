---
layout: default
class: devsum-slide
---

<div class="slide-inner">

<h2 style="font-size:40px;margin-bottom:6px">Five primitives on the loop</h2>
<p class="lede" style="margin-bottom:16px">Anthropic's always-on building blocks, mapped to trigger → act → verify → decide.</p>

<div class="prim-grid">
  <div class="prim-card" style="border-color:var(--blue)">
    <div class="prim-name">Event inbox</div>
    <div class="prim-map">→ Trigger</div>
    <p>PRs and labels start the check. Safe to repeat.</p>
  </div>
  <div class="prim-card" style="border-color:var(--orange)">
    <div class="prim-name">Timers</div>
    <div class="prim-map">→ Trigger</div>
    <p>Cron starts the hunt. Heartbeat if a run never starts.</p>
  </div>
  <div class="prim-card" style="border-color:var(--purple)">
    <div class="prim-name">Memory</div>
    <div class="prim-map">→ Act</div>
    <p>Pointers to runs and docs. Links, not secret copies.</p>
  </div>
  <div class="prim-card" style="border-color:var(--accent)">
    <div class="prim-name">Permissions</div>
    <div class="prim-map">→ Act / Decide</div>
    <p>Short-lived tokens. Least privilege. Deferred yes for risk.</p>
  </div>
  <div class="prim-card" style="border-color:var(--pink)">
    <div class="prim-name">Outbox</div>
    <div class="prim-map">→ Decide</div>
    <p>Stay quiet on success. Alert on failure or silence.</p>
  </div>
</div>

</div>

<style>
.prim-grid {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 12px;
  margin-top: 8px;
}
.prim-card {
  background: var(--surface);
  border: 2px solid var(--code-border);
  border-radius: 14px;
  padding: 16px 12px;
  min-height: 210px;
}
.prim-name {
  font-size: 22px;
  font-weight: 850;
  line-height: 1.15;
  color: var(--text);
  margin-bottom: 6px;
}
.prim-map {
  font-size: 15px;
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
PRESENTER NOTES, FIVE PRIMITIVES
- Rough timing: 10:15 to 12:00.
- Walk left to right. Keep each primitive to one sentence.
- Outbox tip: start quiet. Only ping me when something fails twice or goes missing.
- Permissions: bots never hold the long-lived key. Mint short-lived tokens.
-->
