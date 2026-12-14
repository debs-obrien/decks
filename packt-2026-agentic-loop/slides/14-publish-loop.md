---
layout: default
class: devsum-slide
---

<div class="slide-inner">

<h2 style="font-size:32px;margin-bottom:4px">A publish loop for debbie.codes</h2>
<p class="lede" style="margin-bottom:10px;font-size:20px">Built today. Not merged yet. Final review still running.</p>

<div class="pub-wrap">
  <div class="pub-row">
    <div class="pub-step" style="border-color:var(--blue)"><span>1</span><b>Eligibility</b></div>
    <div class="pub-arrow">→</div>
    <div class="pub-step" style="border-color:var(--purple)"><span>2</span><b>Preview QA</b></div>
  </div>

  <div class="trust-band">
    <div class="trust-dash"></div>
    <div class="trust-labels">
      <span class="trust-left">Untrusted: no secrets</span>
      <span class="trust-right">Trusted: main's code</span>
    </div>
  </div>

  <div class="pub-row">
    <div class="pub-step" style="border-color:var(--accent)"><span>3</span><b>Bot merge</b><small>Pinned to that commit</small></div>
    <div class="pub-arrow">→</div>
    <div class="pub-step" style="border-color:var(--orange)"><span>4</span><b>Live check</b><small>After production serves it</small></div>
  </div>

  <div class="task-card pub-fail" style="margin-top:12px;border-left:4px solid var(--red);padding:12px 16px">
    <span class="task-id" style="color:var(--red)">On fail ×2</span>
    <h3 style="font-size:20px;margin:4px 0 0">Revert PR, alert me, wait for my yes</h3>
  </div>
</div>

</div>

<style>
.pub-wrap {
  max-width: 1040px;
  margin: 0 auto;
}
.pub-row {
  display: flex;
  align-items: stretch;
  gap: 10px;
}
.pub-step {
  flex: 1;
  min-width: 0;
  background: var(--surface);
  border: 2px solid var(--code-border);
  border-radius: 12px;
  padding: 14px 16px;
  text-align: left;
  display: flex;
  flex-direction: column;
  gap: 4px;
  min-height: 96px;
  justify-content: center;
}
.pub-step span {
  font-size: 16px;
  font-weight: 800;
  letter-spacing: 1px;
  color: var(--accent);
}
.pub-step b {
  font-size: 24px;
  line-height: 1.1;
  color: var(--text);
}
.pub-step small {
  font-size: 16px;
  line-height: 1.3;
  color: var(--text-dim);
}
.pub-arrow {
  display: flex;
  align-items: center;
  color: var(--accent);
  font-size: 26px;
  font-weight: 900;
}
.trust-band {
  margin: 10px 0;
  padding: 4px 0;
}
.trust-dash {
  border-top: 2px dashed rgba(245, 158, 11, 0.75);
  margin-bottom: 6px;
}
.trust-labels {
  display: flex;
  justify-content: space-between;
  gap: 16px;
}
.trust-left,
.trust-right {
  flex: 1;
  font-size: 16px;
  font-weight: 700;
  line-height: 1.25;
}
.trust-left { color: var(--orange); text-align: left; }
.trust-right { color: var(--accent); text-align: right; }
</style>

<!--
PRESENTER NOTES, PUBLISH LOOP
- Rough timing: 16:00 to 18:00.
- Title meaning: the design for a publish loop on debbie.codes. Built today. Not merged yet. Final review still running. Nothing has published through it.
- It is designed to run the lane below (say "is designed to", not "does"). Never claim it has shipped or gone live.
- Trust boundary: Untrusted = PR check, no secrets. Trusted = main's code, App key in a protected environment. Short labels on stage; full wording here.
- Box 3: Only if QA passed for this exact commit. Merge pinned to that SHA.
- Box 4: Designed to wait for production to serve the merge (or later). Step name is "Live check"; that is the plan, not a result.
- Fail: After 2 real smoke failures: revert PR plus alert issue, then it waits for my yes. A deploy timeout only alerts.
- Only new video or podcast files from me. Anything else waits for a human.
- SHA = a commit fingerprint.
- Smoke test = a short live check that the key pages still work after deploy.
- Deploy preview = the Netlify preview for that PR commit before merge.
- Bot lane = the changes the bot is allowed to handle without me.
- Worked example (future first run): A new video PR adds one video file and a thumbnail. It's eligible. Preview QA checks the YouTube ID is real, images load and accessibility passes. The bot would merge that exact commit, then a smoke test would run on the live site.
-->
