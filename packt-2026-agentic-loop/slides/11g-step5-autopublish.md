---
layout: default
class: devsum-slide
---

<div class="slide-inner step-slide">

<h2 style="font-size:28px;margin-bottom:2px">Step 5: Auto-publish new content</h2>
<p style="font-size:17px;font-weight:700;color:#091a28;margin:0 0 2px;max-width:1040px;line-height:1.3">Auto-publish is for new content only. It reruns the checks with main's code, merges only the exact change it tested, then checks the live site.</p>
<p style="font-size:16px;color:#4a6a82;margin:0 0 6px;max-width:1040px">If the live check fails twice, it opens a revert pull request and waits for my yes.</p>

<div class="shot-wrap">
  <img src="../public/proof/step5-publish-merge-workflow-merge-gate.png" alt="publish-merge.yml merge job gates: eligible, trusted_qa, main checkout only" />
</div>

<p style="text-align:center;font-size:16px;font-weight:700;color:#b45309;margin:8px 0 0">Not run yet: the publish merge step is being fixed, then the first real video goes through it.</p>

</div>

<style>
.step-slide .shot-wrap {
  max-width: 1040px;
  margin: 0 auto;
  border: 1px solid var(--code-border);
  border-radius: 10px;
  overflow: hidden;
  background: #fff;
  height: 400px;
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
PRESENTER NOTES, STEP 5
- Rough timing: 15:20 to 16:00.
- What: publish-check, then publish-merge from main, then publish-smoke. New video or podcast files only.
- Visual: the merge job gates in publish-merge.yml. eligible, trusted_qa, checkout main only.
- Not run yet: the publish merge step is being fixed, then the first real video goes through it. Nothing has published on its own yet.
-->
