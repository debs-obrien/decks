---
layout: default
class: devsum-slide
---

<div class="slide-inner">

<h2 style="font-size:36px;margin-bottom:6px">Real example: publish loop on debbie.codes</h2>
<p class="lede" style="margin-bottom:14px">Content PR in. Live site checked. Humans only for the irreversible bits.</p>

<div class="pub-flow">
  <div class="pub-step" style="border-color:var(--blue)"><span>1</span><b>Eligibility</b><small>Safe for the bot lane?</small></div>
  <div class="pub-arrow">→</div>
  <div class="pub-step" style="border-color:var(--purple)"><span>2</span><b>Preview QA</b><small>Run checks on the preview</small></div>
  <div class="pub-arrow">→</div>
  <div class="pub-step" style="border-color:var(--accent)"><span>3</span><b>Bot merge</b><small>Pinned to the commit SHA</small></div>
  <div class="pub-arrow">→</div>
  <div class="pub-step" style="border-color:var(--orange)"><span>4</span><b>Live check</b><small>Prove it on production</small></div>
</div>

<div class="task-card pub-fail" style="margin-top:18px;border-left:4px solid var(--red)">
  <span class="task-id" style="color:var(--red)">On fail ×2</span>
  <h3 style="font-size:24px">Open a revert PR and wait for me</h3>
  <p style="font-size:20px">The loop stops. It does not keep guessing.</p>
</div>

</div>

<style>
.pub-flow,
.pub-fail {
  max-width: 1040px;
  width: 100%;
  margin-left: auto;
  margin-right: auto;
}
.pub-flow {
  display: flex;
  align-items: stretch;
  gap: 8px;
}
.pub-step {
  flex: 1;
  min-width: 0;
  background: var(--surface);
  border: 2px solid var(--code-border);
  border-radius: 14px;
  padding: 16px 12px;
  text-align: center;
  display: flex;
  flex-direction: column;
  gap: 6px;
  min-height: 150px;
  justify-content: center;
}
.pub-step span {
  font-size: 16px;
  font-weight: 800;
  letter-spacing: 1px;
  color: var(--accent);
}
.pub-step b {
  font-size: 22px;
  line-height: 1.1;
  color: var(--text);
}
.pub-step small {
  font-size: 16px;
  line-height: 1.3;
  color: var(--text-dim);
}
.pub-arrow {
  display: flex;
  align-items: center;
  color: var(--accent);
  font-size: 28px;
  font-weight: 900;
}
</style>

<!--
PRESENTER NOTES, PUBLISH LOOP
- Rough timing: 16:00 to 18:00.
- Walk the four boxes. Then the fail path.
- No PR numbers on the slide. If I need them for myself: they live in notes only.
- Bot merge is pinned to the exact commit SHA so the merge path cannot quietly drift.
-->
