---
layout: default
class: devsum-slide
---

<div class="slide-inner step-slide">

<h2 style="font-size:28px;margin-bottom:2px">Step 1: Preview and tests</h2>
<p style="font-size:18px;font-weight:700;color:#091a28;margin:0 0 2px;max-width:1040px">Every pull request gets a preview of the site, and Playwright tests run against it.</p>
<p style="font-size:16px;color:#4a6a82;margin:0 0 6px;max-width:1040px">One check, <code>preview-gate</code>, is what I require before main accepts the change.</p>

<div class="step1-row">
  <div class="shot-wrap shot-main">
    <img src="../public/proof/step1-pr757-checks.png" alt="Pull request 757 checks: Playwright on Netlify Preview and preview-gate green" />
  </div>
  <div class="shot-wrap shot-side">
    <img src="../public/proof/step1-preview-757-coffee-with-debbie.png" alt="Deploy preview of Coffee with Debbie for pull request 757" />
  </div>
</div>

</div>

<style>
.step1-row {
  display: grid;
  grid-template-columns: 1.55fr 1fr;
  gap: 10px;
  max-width: 1060px;
  margin: 0 auto;
  align-items: stretch;
}
.step-slide .shot-wrap {
  border: 1px solid var(--code-border);
  border-radius: 10px;
  overflow: hidden;
  background: #fff;
  height: 420px;
}
.step-slide .shot-wrap img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: top left;
  display: block;
}
.step-slide .shot-side img {
  object-position: top center;
}
</style>

<!--
PRESENTER NOTES, STEP 1
- Rough timing: 12:40 to 13:20.
- What: every pull request gets a Netlify preview. Playwright runs on that preview.
- Why: preview-gate is the check I require on main.
- Visual: real pull request 757 checks, green. Side: the Coffee with Debbie preview for that change.
-->
