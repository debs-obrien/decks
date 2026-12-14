---
layout: default
class: devsum-slide
---

<div class="slide-inner center">

<h2 style="margin-bottom:8px">What is a loop?</h2>
<p class="lede" style="margin-bottom:18px">Do a job. Check it worked. Decide what next. Do it again.</p>

<div class="loop-ring" aria-hidden="true">
  <div class="loop-node n1"><span class="num">1</span><span class="lab">Trigger</span></div>
  <div class="loop-node n2"><span class="num">2</span><span class="lab">Act</span></div>
  <div class="loop-node n3"><span class="num">3</span><span class="lab">Check</span></div>
  <div class="loop-node n4"><span class="num">4</span><span class="lab">Decide</span></div>
  <div class="loop-node n5"><span class="num">5</span><span class="lab">Repeat</span></div>
  <div class="loop-center">Loop</div>
  <div class="loop-arrow a12">→</div>
  <div class="loop-arrow a23">→</div>
  <div class="loop-arrow a34">→</div>
  <div class="loop-arrow a45">→</div>
  <div class="loop-arrow a51">→</div>
</div>

</div>

<style>
.loop-ring {
  position: relative;
  width: 520px;
  height: 520px;
  margin: 0 auto;
}
.loop-center {
  position: absolute;
  left: 50%;
  top: 50%;
  transform: translate(-50%, -50%);
  width: 120px;
  height: 120px;
  border-radius: 50%;
  background: rgba(46,173,51,.12);
  border: 2px solid rgba(46,173,51,.45);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 28px;
  font-weight: 850;
  color: var(--accent);
  z-index: 2;
}
.loop-node {
  position: absolute;
  width: 150px;
  height: 88px;
  background: var(--surface);
  border: 2px solid var(--code-border);
  border-radius: 16px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 4px;
  z-index: 2;
}
.loop-node .num {
  font-size: 16px;
  font-weight: 800;
  letter-spacing: 1px;
  color: var(--accent);
  text-transform: uppercase;
}
.loop-node .lab {
  font-size: 26px;
  font-weight: 850;
  line-height: 1;
}
.loop-node.n1 { left: 185px; top: 18px; border-color: var(--blue); }
.loop-node.n2 { right: 8px; top: 160px; border-color: var(--purple); }
.loop-node.n3 { right: 60px; bottom: 48px; border-color: var(--accent); }
.loop-node.n4 { left: 60px; bottom: 48px; border-color: var(--orange); }
.loop-node.n5 { left: 8px; top: 160px; border-color: var(--pink); }
.loop-node.n1 .num { color: var(--blue); }
.loop-node.n2 .num { color: var(--purple-text); }
.loop-node.n3 .num { color: var(--accent); }
.loop-node.n4 .num { color: var(--orange); }
.loop-node.n5 .num { color: var(--pink); }
.loop-arrow {
  position: absolute;
  color: var(--brand);
  font-size: 64px;
  font-weight: 900;
  z-index: 3;
  line-height: 1;
  -webkit-text-stroke: 1.5px var(--brand);
  text-shadow: none;
}
.loop-arrow.a12 { right: 70px; top: 82px; transform: rotate(55deg); }
.loop-arrow.a23 { right: 40px; bottom: 145px; transform: rotate(125deg); }
.loop-arrow.a34 { left: 236px; bottom: 22px; transform: rotate(180deg); }
.loop-arrow.a45 { left: 40px; bottom: 145px; transform: rotate(235deg); }
.loop-arrow.a51 { left: 70px; top: 82px; transform: rotate(305deg); }
</style>

<!--
PRESENTER NOTES, WHAT IS A LOOP
- Rough timing: 2:30 to 4:00.
- Plain version: do a job, check it worked, decide what next, do it again.
- Simon Willison: an LLM agent runs tools in a loop to achieve a goal. Keep that light.
- Five steps. One idea each. Walk the circle clockwise.
- I say "check" on stage, not "verify". Same idea.
- Canary (when it comes up later) = a planted bug that proves the hunter can hunt.
-->
