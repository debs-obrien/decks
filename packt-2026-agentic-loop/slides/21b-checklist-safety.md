---
layout: default
class: devsum-slide
---

<div class="slide-inner">

<h2 style="font-size:36px;margin-bottom:16px">Checklist: safety</h2>

<div class="check-grid">
  <div class="check-item"><span>☐</span> A person approves risky steps</div>
  <div class="check-item"><span>☐</span> Second agent review</div>
  <div class="check-item"><span>☐</span> No secrets where PR code runs</div>
  <div class="check-item"><span>☐</span> Merge the exact commit you tested</div>
  <div class="check-item"><span>☐</span> One required check and a branch ruleset</div>
  <div class="check-item"><span>☐</span> Secrets only for main's workflows</div>
  <div class="check-item"><span>☐</span> Bot can only add allowed files</div>
  <div class="check-item"><span>☐</span> Alert when a run doesn't start</div>
</div>

</div>

<style>
.check-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px 24px;
  max-width: 1040px;
  margin-left: auto;
  margin-right: auto;
}
.check-item {
  background: var(--surface);
  border: 1px solid var(--code-border);
  border-radius: 12px;
  padding: 12px 16px;
  font-size: 18px;
  font-weight: 700;
  color: var(--dark-navy);
  display: flex;
  align-items: center;
  gap: 12px;
  line-height: 1.25;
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
PRESENTER NOTES, CHECKLIST 2
- Rough timing: 21:00 to 21:30.
- These are the safety rules from the publish design.
- Secrets only for main's workflows. No secrets where PR code runs.
-->
