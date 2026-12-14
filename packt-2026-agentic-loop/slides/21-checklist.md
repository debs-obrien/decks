---
layout: default
class: devsum-slide
---

<div class="slide-inner">

<h2 style="font-size:36px;margin-bottom:16px">Checklist</h2>

<div class="check-grid">
  <div class="check-item"><span>☐</span> One trigger</div>
  <div class="check-item"><span>☐</span> One job</div>
  <div class="check-item"><span>☐</span> A check that proves it happened</div>
  <div class="check-item"><span>☐</span> Pass, retry or stop</div>
  <div class="check-item"><span>☐</span> Retry cap</div>
  <div class="check-item"><span>☐</span> Bot with limited access</div>
  <div class="check-item"><span>☐</span> Short-lived tokens</div>
  <div class="check-item"><span>☐</span> Alert on failure</div>
</div>

</div>

<style>
.check-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px 24px;
  max-width: 1000px;
  margin-left: auto;
  margin-right: auto;
}
.check-item {
  background: var(--surface);
  border: 1px solid var(--code-border);
  border-radius: 12px;
  padding: 12px 16px;
  font-size: 20px;
  font-weight: 700;
  color: var(--dark-navy);
  display: flex;
  align-items: center;
  gap: 12px;
}
.check-item span {
  color: var(--brand);
  font-size: 24px;
  font-weight: 900;
  width: 28px;
  flex-shrink: 0;
}
</style>

<!--
PRESENTER NOTES, CHECKLIST 1
- Rough timing: 20:30 to 21:00.
- Start with trigger, task, check, and decide.
- Safety items continue on the next slide.
-->
