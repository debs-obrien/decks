---
layout: default
class: devsum-slide
---

<div class="slide-inner">

<h2 style="font-size:32px;margin-bottom:10px">Only main's code gets the keys</h2>

<div class="pub-wrap">
  <p class="trust-bottom">Main's code only</p>
  <div class="pub-row">
    <div class="pub-step" style="border-color:var(--accent)"><span>3</span><b>Bot merge</b><small>Pinned to that commit</small></div>
    <div class="pub-arrow">→</div>
    <div class="pub-step" style="border-color:var(--orange)"><span>4</span><b>Live check</b><small>After production serves it</small></div>
  </div>

  <div class="card-stack" style="margin-top:16px;gap:10px">
    <div class="task-card" style="padding:12px 16px">
      <h3 style="margin:0;font-size:20px">It merges exactly the change I tested.</h3>
    </div>
    <div class="task-card" style="padding:12px 16px">
      <h3 style="margin:0;font-size:20px">Live check: one quick test on the real site after it goes out.</h3>
    </div>
    <div class="task-card" style="padding:12px 16px;border-left:4px solid var(--red)">
      <h3 style="margin:0;font-size:20px">If it fails twice, the bot opens a pull request that undoes the change and waits for my yes.</h3>
    </div>
  </div>

  <p class="footer-note" style="margin-top:14px;text-align:center">Built, not yet run on real content.</p>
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
.pub-step b { font-size: 24px; line-height: 1.1; color: var(--dark-navy); }
.pub-step small { font-size: 17px; line-height: 1.3; color: var(--text-dim); }
.pub-arrow { display: flex; align-items: center; color: var(--brand); font-size: 26px; font-weight: 900; }
.trust-bottom { margin: 0 0 8px; font-size: 16px; font-weight: 700; text-align: center; color: var(--accent); }
</style>

<!--
PRESENTER NOTES, ONLY MAIN'S CODE GETS THE KEYS
- Rough timing: 19:15 to 20:30.
- Merge and live check run from main's code. Secrets stay there.
- It merges exactly the change I tested (pinned to that commit).
- Live check: one quick Playwright smoke on the real site after it goes out.
- If it fails twice: open a revert pull request and wait for my yes. The bot does not merge the revert.
- Built, not yet run on real content.
-->
