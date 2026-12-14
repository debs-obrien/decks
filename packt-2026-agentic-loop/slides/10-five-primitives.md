---
layout: default
class: devsum-slide
---

<div class="slide-inner prim-slide">

<h2 style="font-size:36px;margin-bottom:6px">Five building blocks</h2>
<p class="lede" style="margin-bottom:12px">From Anthropic's article on always-on agents.</p>

<div class="prim-grid">
  <div class="prim-card" style="border-color:var(--blue)">
    <div class="prim-name">Event inbox</div>
    <p>Pull requests and labels start the loop.</p>
  </div>
  <div class="prim-card" style="border-color:var(--orange)">
    <div class="prim-name">Timers</div>
    <p>Cron runs on a schedule. Heartbeat still to add.</p>
  </div>
  <div class="prim-card" style="border-color:var(--purple)">
    <div class="prim-name">Memory</div>
    <p>Keep links to the work. Do not store secret copies.</p>
  </div>
  <div class="prim-card" style="border-color:var(--accent)">
    <div class="prim-name">Permissions</div>
    <p>Give the bot a short-lived token.</p>
  </div>
  <div class="prim-card" style="border-color:var(--pink)">
    <div class="prim-name">Outbox</div>
    <p>On success it stays quiet. On failure it sends me a message.</p>
  </div>
</div>

<p style="font-size:18px;color:var(--text-dim);margin:16px auto 0;max-width:1040px;line-height:1.4">
  Cron = a timer that runs on a schedule. Heartbeat = a regular "I'm still running" signal (still to add). Token = a password for a script.
</p>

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
  border-radius: 12px;
  padding: 16px 12px;
  min-height: 150px;
  box-shadow: 0 2px 4px -1px rgba(9, 26, 40, 0.06);
}
.prim-name {
  font-size: 20px;
  font-weight: 850;
  line-height: 1.15;
  color: var(--dark-navy);
  margin-bottom: 10px;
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
- Rough timing: 11:15 to 13:00.
- Source: https://claude.com/resources/articles/building-always-on-agents
- Walk each block once.
- Cron = a timer that runs on a schedule. Heartbeat = a regular "I'm still running" signal (still to add). Token = a password for a script.
- Do not claim the whole loop is PAT-free. Copilot steps still use a PAT.
-->
