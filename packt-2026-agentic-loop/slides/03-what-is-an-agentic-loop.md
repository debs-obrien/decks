---
layout: default
class: devsum-slide
---

<div class="slide-inner center">

<h2 style="margin-bottom:8px">What is an agentic loop?</h2>
<p class="lede" style="margin-bottom:18px">Tools in a loop to reach a goal. Then check if the goal actually happened.</p>

<div class="loop-ring" aria-hidden="true">
  <div class="loop-node n1"><span class="num">1</span><span class="lab">Trigger</span></div>
  <div class="loop-node n2"><span class="num">2</span><span class="lab">Act</span></div>
  <div class="loop-node n3"><span class="num">3</span><span class="lab">Verify</span></div>
  <div class="loop-node n4"><span class="num">4</span><span class="lab">Decide</span></div>
  <div class="loop-node n5"><span class="num">5</span><span class="lab">Repeat</span></div>
  <div class="loop-center">Loop</div>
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
}
.loop-node .num {
  font-size: 14px;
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
.loop-node.n2 .num { color: var(--purple); }
.loop-node.n3 .num { color: var(--accent); }
.loop-node.n4 .num { color: var(--orange); }
.loop-node.n5 .num { color: var(--pink); }
</style>

<!--
PRESENTER NOTES, WHAT IS A LOOP
- Rough timing: 2:30 to 4:00.
- Simon Willison: an LLM agent runs tools in a loop to achieve a goal. Keep that light. Teaching, not a citation dump.
- Five steps. One idea each. Walk the circle clockwise.
-->
