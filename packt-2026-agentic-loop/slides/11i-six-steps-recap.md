---
layout: default
class: devsum-slide
---

<div class="slide-inner">

<h2 style="font-size:34px;margin-bottom:12px">The six steps</h2>

<div class="six-check">
  <div class="check-item"><span>☐</span> Preview and Playwright on every pull request</div>
  <div class="check-item"><span>☐</span> A fix comes with a test</div>
  <div class="check-item"><span>☐</span> QA against written rules</div>
  <div class="check-item"><span>☐</span> Alerts when scheduled jobs fail</div>
  <div class="check-item"><span>☐</span> Auto-publish for new content only (built, not run yet)</div>
  <div class="check-item"><span>☐</span> A person says yes to risk</div>
</div>

<p style="text-align:center;margin:16px 0 0;font-size:20px;font-weight:700;color:var(--dark-navy)">
  Follow along: <span style="color:var(--brand)">github.com/debs-obrien/debbie.codes</span>
</p>
<p style="text-align:center;margin:8px 0 0;font-size:17px;font-weight:700;color:var(--orange)">
  Still to add: an alert when a scheduled job never starts.
</p>

</div>

<style>
.six-check {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px 18px;
  max-width: 1040px;
  margin: 0 auto;
}
.check-item {
  background: var(--surface);
  border: 1px solid var(--code-border);
  border-radius: 12px;
  padding: 12px 14px;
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
  font-size: 22px;
  font-weight: 900;
  width: 26px;
  flex-shrink: 0;
}
</style>

<!--
PRESENTER NOTES, THE SIX STEPS
- Rough timing: 16:35 to 17:20.
- Walk the checklist once. This replaces the old build and safety checklist slides.
- Link: https://github.com/debs-obrien/debbie.codes (public workflows under .github/workflows).
- Still to add: missed-start alert. Failure alerts already exist.
- Safety folded in: main's code merges, secrets only from main, person for risk, exact commit, new content only.
-->
