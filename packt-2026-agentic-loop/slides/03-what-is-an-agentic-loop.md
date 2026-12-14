---
layout: default
class: devsum-slide
---

<div class="slide-inner center">

<h2 style="margin-bottom:8px">What is an agentic loop?</h2>
<p class="lede" style="margin-bottom:10px">An agent does a task, checks the result, and decides what to do next.</p>
<p style="font-size:22px;color:var(--text-dim);margin:0 auto 14px;max-width:920px">
  An agent is an AI that can use tools, like a browser or GitHub, not just chat.
</p>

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
  width: 480px;
  height: 440px;
  margin: 0 auto;
}
.loop-center {
  position: absolute;
  left: 50%;
  top: 50%;
  transform: translate(-50%, -50%);
  width: 100px;
  height: 100px;
  border-radius: 50%;
  background: rgba(15, 122, 58, 0.1);
  border: 2px solid rgba(15, 122, 58, 0.4);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  font-weight: 850;
  color: var(--accent);
  z-index: 2;
}
.loop-node {
  position: absolute;
  width: 130px;
  height: 74px;
  background: var(--surface);
  border: 2px solid var(--code-border);
  border-radius: 12px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 2px;
  z-index: 2;
  box-shadow: 0 2px 4px -1px rgba(9, 26, 40, 0.06);
}
.loop-node .num {
  font-size: 15px;
  font-weight: 800;
  letter-spacing: 1px;
  text-transform: uppercase;
}
.loop-node .lab {
  font-size: 22px;
  font-weight: 850;
  line-height: 1;
  color: var(--dark-navy);
}
.loop-node.n1 { left: 175px; top: 8px; border-color: var(--blue); }
.loop-node.n2 { right: 8px; top: 120px; border-color: var(--purple); }
.loop-node.n3 { right: 48px; bottom: 36px; border-color: var(--accent); }
.loop-node.n4 { left: 48px; bottom: 36px; border-color: var(--orange); }
.loop-node.n5 { left: 8px; top: 120px; border-color: var(--pink); }
.loop-node.n1 .num { color: var(--blue); }
.loop-node.n2 .num { color: var(--purple-text); }
.loop-node.n3 .num { color: var(--accent); }
.loop-node.n4 .num { color: var(--orange); }
.loop-node.n5 .num { color: var(--pink); }
.loop-arrow {
  position: absolute;
  color: var(--brand);
  font-size: 56px;
  font-weight: 900;
  z-index: 3;
  line-height: 1;
  -webkit-text-stroke: 1.5px var(--brand);
}
.loop-arrow.a12 { right: 58px; top: 62px; transform: rotate(55deg); }
.loop-arrow.a23 { right: 32px; bottom: 118px; transform: rotate(125deg); }
.loop-arrow.a34 { left: 210px; bottom: 14px; transform: rotate(180deg); }
.loop-arrow.a45 { left: 32px; bottom: 118px; transform: rotate(235deg); }
.loop-arrow.a51 { left: 58px; top: 62px; transform: rotate(305deg); }
</style>

<!--
PRESENTER NOTES, WHAT IS AN AGENTIC LOOP
- Rough timing: 3:00 to 5:00.
- An agent is an AI that can use tools, like a browser or GitHub, not just chat.
- An agentic loop: the agent does a task, checks the result, and decides what to do next.
- Walk the ring: trigger, act, check, decide, repeat.
-->
