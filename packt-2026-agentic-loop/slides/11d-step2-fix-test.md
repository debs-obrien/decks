---
layout: default
class: devsum-slide
---

<div class="slide-inner step-slide">

<h2 style="font-size:28px;margin-bottom:2px">Step 2: A fix with a test</h2>
<p style="font-size:18px;font-weight:700;color:#091a28;margin:0 0 2px;max-width:1040px">Every bug fix comes with a test that fails before the fix and passes after.</p>
<p style="font-size:16px;color:#4a6a82;margin:0 0 6px;max-width:1040px">That way a later check catches it if the bug returns.</p>

<div class="shot-wrap">
  <img src="../public/proof/step2-pr742-regression-test.png" alt="Pull request 742 adding regression test in tests/webmcp.spec.ts" />
</div>

</div>

<style>
.step-slide .shot-wrap {
  max-width: 1040px;
  margin: 0 auto;
  border: 1px solid var(--code-border);
  border-radius: 10px;
  overflow: hidden;
  background: #fff;
  height: 460px;
}
.step-slide .shot-wrap img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: top left;
  display: block;
}
</style>

<!--
PRESENTER NOTES, STEP 2
- Rough timing: 13:20 to 14:00.
- What: reproduce first, then fix, then leave a Playwright test.
- Why: the test fails before and passes after.
- Visual: pull request 742. Fix plus regression test in tests/webmcp.spec.ts for origin-trial metas.
-->
