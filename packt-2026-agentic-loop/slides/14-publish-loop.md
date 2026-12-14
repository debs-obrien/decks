---
layout: default
class: devsum-slide
---

<div class="slide-inner">

<h2 style="font-size:32px;margin-bottom:6px">How a change gets to my site</h2>
<p class="lede" style="margin-bottom:12px;font-size:20px">Built and merged today. Not live until its first run passes.</p>

<div class="card-stack" style="max-width:980px;margin:0 auto 14px;gap:10px">
  <div class="task-card" style="padding:12px 16px">
    <h3 style="margin:0;font-size:20px">A pull request is a proposed change. Nothing goes live until it's merged.</h3>
  </div>
  <div class="task-card" style="padding:12px 16px">
    <h3 style="margin:0;font-size:20px">A preview is a temporary copy of the site with the change, so I can test it first.</h3>
  </div>
  <div class="task-card" style="padding:12px 16px">
    <h3 style="margin:0;font-size:20px">The bot's change is treated like code from a stranger. It can't see any secrets.</h3>
  </div>
</div>

<div class="pub-wrap">
  <p class="trust-top">No secrets here</p>
  <div class="pub-row">
    <div class="pub-step" style="border-color:var(--blue)"><span>1</span><b>Is this change allowed?</b><small>New files only</small></div>
    <div class="pub-arrow">→</div>
    <div class="pub-step" style="border-color:var(--purple)"><span>2</span><b>Preview QA</b></div>
  </div>
</div>

</div>

<style>
.pub-wrap { max-width: 1040px; margin: 0 auto; }
.pub-row { display: flex; align-items: stretch; gap: 10px; }
.pub-step {
  flex: 1; min-width: 0; background: var(--surface);
  border: 2px solid var(--code-border); border-radius: 12px;
  padding: 14px 16px; text-align: left; display: flex; flex-direction: column;
  gap: 4px; min-height: 88px; justify-content: center;
  box-shadow: 0 2px 4px -1px rgba(9, 26, 40, 0.06);
}
.pub-step span { font-size: 16px; font-weight: 800; letter-spacing: 1px; color: var(--brand); }
.pub-step b { font-size: 22px; line-height: 1.15; color: var(--dark-navy); }
.pub-step small { font-size: 17px; line-height: 1.3; color: var(--text-dim); }
.pub-arrow { display: flex; align-items: center; color: var(--brand); font-size: 26px; font-weight: 900; }
.trust-top { margin: 0 0 8px; font-size: 16px; font-weight: 700; text-align: center; color: var(--orange); }
</style>

<!--
PRESENTER NOTES, HOW A CHANGE GETS TO MY SITE
- Rough timing: 17:45 to 19:15.
- Built and merged today. Not live until its first run passes.
- A pull request is a proposed change. Nothing goes live until it's merged.
- A preview is a temporary copy of the site with the change.
- The bot's change is treated like code from a stranger. It can't see any secrets.
- Step 1: Is this change allowed? New video or podcast files only.
- Step 2: Preview QA on that change.
- Next slide: what happens only with main's code.
-->
