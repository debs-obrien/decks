---
layout: default
class: devsum-slide
---

<div class="slide-inner">

<h2 style="margin-bottom:8px">What went wrong</h2>
<p class="lede" style="margin-bottom:14px">My bots said everything was fine.</p>

<p style="font-size:22px;color:var(--text-dim);margin:0 0 16px;max-width:1000px">
  My weekly bug hunt failed 9 Sundays in a row. A daily job stayed green and did nothing.
</p>

<div class="fail-runs">
  <div class="fail-head"><span>Date</span><span>Status</span></div>
  <div><span>18 Oct 2026</span><span class="bad">Failed</span></div>
  <div><span>25 Oct 2026</span><span class="bad">Failed</span></div>
  <div><span>1 Nov 2026</span><span class="bad">Failed</span></div>
  <div><span>8 Nov 2026</span><span class="bad">Failed</span></div>
  <div><span>15 Nov 2026</span><span class="bad">Failed</span></div>
  <div><span>22 Nov 2026</span><span class="bad">Failed</span></div>
  <div><span>29 Nov 2026</span><span class="bad">Failed</span></div>
  <div><span>6 Dec 2026</span><span class="bad">Failed</span></div>
  <div><span>13 Dec 2026</span><span class="bad">Failed</span></div>
</div>

</div>

<style>
.fail-runs {
  max-width: 520px;
  margin: 0 auto;
  border: 1px solid var(--color-border);
  border-radius: 12px;
  overflow: hidden;
  background: var(--surface);
}
.fail-runs > div {
  display: grid;
  grid-template-columns: 1fr 120px;
  padding: 7px 16px;
  font-size: 18px;
  font-weight: 600;
  color: var(--dark-navy);
  border-top: 1px solid var(--color-border);
}
.fail-runs > div:first-child { border-top: none; }
.fail-head {
  background: var(--bg3);
  font-size: 16px !important;
  color: var(--text-dim) !important;
  font-weight: 700 !important;
}
.bad { color: var(--brand); font-weight: 800; }
</style>

<!--
PRESENTER NOTES, WHAT WENT WRONG
- Rough timing: 0:50 to 3:00.
- My bots said everything was fine. That was wrong.
- Weekly bug hunt (Agent bug hunt workflow): failed on schedule 9 Sundays in a row, 18 Oct to 13 Dec 2026. Real runs from GitHub Actions.
- Bad credentials confirmed on the last run. The token had probably expired for the stretch before that.
- A daily fix job stayed green while doing nothing.
- This is why the check matters. Next: what a loop is.
-->
