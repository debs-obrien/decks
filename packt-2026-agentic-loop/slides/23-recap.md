---
layout: default
class: devsum-slide
---

<div class="slide-inner center">

<h2 style="margin-bottom:8px">Recap</h2>
<p class="lede" style="margin-bottom:16px">Build the loop. Then make green mean something.</p>

<div class="loop-ring small" aria-hidden="true">
  <div class="loop-node n1"><span class="num">1</span><span class="lab">Trigger</span></div>
  <div class="loop-node n2"><span class="num">2</span><span class="lab">Act</span></div>
  <div class="loop-node n3"><span class="num">3</span><span class="lab">Verify</span></div>
  <div class="loop-node n4"><span class="num">4</span><span class="lab">Decide</span></div>
  <div class="loop-node n5"><span class="num">5</span><span class="lab">Repeat</span></div>
  <div class="loop-center">Loop</div>
</div>

<p style="font-size:28px;font-weight:800;margin-top:8px;max-width:900px;margin-left:auto;margin-right:auto">
  Green means it finished. <span class="orange">Not that it happened.</span>
</p>

</div>

<style>
.loop-ring {
  position: relative;
  width: 420px;
  height: 420px;
  margin: 0 auto;
}
.loop-ring.small { width: 400px; height: 400px; }
.loop-center {
  position: absolute;
  left: 50%;
  top: 50%;
  transform: translate(-50%, -50%);
  width: 100px;
  height: 100px;
  border-radius: 50%;
  background: rgba(46,173,51,.12);
  border: 2px solid rgba(46,173,51,.45);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  font-weight: 850;
  color: var(--accent);
}
.loop-node {
  position: absolute;
  width: 130px;
  height: 76px;
  background: var(--surface);
  border: 2px solid var(--code-border);
  border-radius: 14px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 2px;
}
.loop-node .num {
  font-size: 12px;
  font-weight: 800;
  letter-spacing: 1px;
  color: var(--accent);
  text-transform: uppercase;
}
.loop-node .lab {
  font-size: 22px;
  font-weight: 850;
  line-height: 1;
}
.loop-node.n1 { left: 135px; top: 10px; border-color: var(--blue); }
.loop-node.n2 { right: 4px; top: 120px; border-color: var(--purple); }
.loop-node.n3 { right: 40px; bottom: 36px; border-color: var(--accent); }
.loop-node.n4 { left: 40px; bottom: 36px; border-color: var(--orange); }
.loop-node.n5 { left: 4px; top: 120px; border-color: var(--pink); }
.loop-node.n1 .num { color: var(--blue); }
.loop-node.n2 .num { color: var(--purple); }
.loop-node.n3 .num { color: var(--accent); }
.loop-node.n4 .num { color: var(--orange); }
.loop-node.n5 .num { color: var(--pink); }
</style>

<!--
PRESENTER NOTES, RECAP
- Rough timing: 28:00 to 28:45.
- Circle once more. Land the one-liner.
- Always-on = this loop without you there, with inbox, timers, memory, permissions, outbox.
-->
