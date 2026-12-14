---
layout: default
class: devsum-slide
---

<div class="slide-inner">

<h2 style="font-size:36px;margin-bottom:8px">Checklist · 2</h2>
<p class="lede" style="margin-bottom:12px;font-size:22px">The bits that keep green honest.</p>

<div class="check-grid">
  <div class="check-item"><span>☐</span> Human gate</div>
  <div class="check-item"><span>☐</span> Second agent review</div>
  <div class="check-item"><span>☐</span> No PR code with secrets</div>
  <div class="check-item"><span>☐</span> Merge pinned to commit</div>
  <div class="check-item"><span>☐</span> Required check + ruleset</div>
  <div class="check-item"><span>☐</span> Secrets in a main-only environment</div>
  <div class="check-item"><span>☐</span> Allowlist added files only</div>
  <div class="check-item"><span>☐</span> Heartbeat for missing runs</div>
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
  color: var(--text);
  display: flex;
  align-items: center;
  gap: 12px;
  line-height: 1.25;
}
.check-item span {
  color: var(--accent);
  font-size: 24px;
  font-weight: 900;
  width: 28px;
  flex-shrink: 0;
}
</style>

<!--
PRESENTER NOTES, CHECKLIST 2
- Rough timing: 26:40 to 27:20.
- These are the trust-boundary rules from the publish design.
- SHA = commit fingerprint. "Merge pinned to commit" means that SHA.
- Never run PR code where secrets live = the untrusted / trusted split.
-->
