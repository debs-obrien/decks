---
layout: default
class: devsum-slide
---

<div class="slide-inner center">

<h2 style="margin-bottom:10px">What's a software factory?</h2>

<div class="card-stack" style="max-width:920px;margin:0 auto 18px;text-align:left;gap:10px">
  <div class="task-card" style="padding:12px 16px">
    <h3 style="margin:0;font-size:22px">One loop is one worker. It does one job and checks it.</h3>
  </div>
  <div class="task-card" style="padding:12px 16px">
    <h3 style="margin:0;font-size:22px">A software factory is a trigger plus a loop.</h3>
  </div>
  <div class="task-card" style="padding:12px 16px">
    <h3 style="margin:0;font-size:22px">That is how Lauren Tan and Matt Palmer define it.</h3>
  </div>
</div>

<div class="factory-chain" aria-hidden="true">
  <div class="factory-unit">
    <div class="diagram-node blue"><div class="label">Trigger</div></div>
    <div class="diagram-arrow">+</div>
    <div class="diagram-node green"><div class="label">Loop</div></div>
  </div>
  <div class="factory-pass">→</div>
  <div class="factory-unit">
    <div class="diagram-node blue"><div class="label">Trigger</div></div>
    <div class="diagram-arrow">+</div>
    <div class="diagram-node green"><div class="label">Loop</div></div>
  </div>
  <div class="factory-pass">→</div>
  <div class="factory-unit">
    <div class="diagram-node blue"><div class="label">Trigger</div></div>
    <div class="diagram-arrow">+</div>
    <div class="diagram-node green"><div class="label">Loop</div></div>
  </div>
</div>

</div>

<style>
.factory-chain {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  margin-top: 8px;
}
.factory-unit {
  display: flex;
  align-items: center;
  gap: 6px;
  background: var(--surface);
  border: 1px solid var(--color-border);
  border-radius: 12px;
  padding: 10px 12px;
}
.factory-unit .diagram-node {
  min-height: 70px;
  min-width: 96px;
  padding: 10px 12px;
  flex: 0 0 auto;
}
.factory-unit .diagram-node .label { font-size: 18px; }
.factory-unit .diagram-arrow { font-size: 22px; padding: 0; }
.factory-pass {
  color: var(--brand);
  font-size: 28px;
  font-weight: 900;
}
</style>

<!--
PRESENTER NOTES, SOFTWARE FACTORY
- Rough timing: 13:00 to 14:15.
- A software factory is a trigger plus a loop (Lauren Tan and Matt Palmer). Mine has several of them passing work to each other.
- Credit Lauren Tan and Matt Palmer (not Matt Pocock).
- Next slide: my loops on debbie.codes.
-->
