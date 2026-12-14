---
layout: default
class: devsum-slide
---

<div class="slide-inner">

<h2 style="font-size:32px;margin-bottom:4px">My factory for debbie.codes</h2>
<p class="lede" style="margin-bottom:10px;font-size:18px">The factory works and has safety checks. Publishing on its own goes live this week.</p>

<div class="factory-grid">
  <div class="task-card" style="border-top:3px solid var(--red)">
    <span class="task-id" style="color:var(--red)">Hunt</span>
    <h3>Opens my site every week and files an issue for any bug.</h3>
  </div>
  <div class="task-card" style="border-top:3px solid var(--blue)">
    <span class="task-id" style="color:var(--blue)">Fix</span>
    <h3>Picks up an issue each day and opens a pull request.</h3>
  </div>
  <div class="task-card" style="border-top:3px solid var(--purple)">
    <span class="task-id" style="color:var(--purple-text)">Review</span>
    <h3>A second agent reads the work.</h3>
  </div>
  <div class="task-card" style="border-top:3px solid var(--orange)">
    <span class="task-id" style="color:var(--orange)">QA</span>
    <h3>Runs tests on a preview of the site.</h3>
  </div>
  <div class="task-card" style="border-top:3px solid var(--accent)">
    <span class="task-id" style="color:var(--accent)">Publish</span>
    <h3>Merges and checks the live site.</h3>
  </div>
</div>

<p class="footer-note" style="margin-top:12px;text-align:center">Each one is its own loop.</p>

</div>

<style>
.factory-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
  max-width: 1040px;
  margin: 8px auto 0;
}
.factory-grid .task-card:last-child {
  grid-column: 1 / -1;
}
.factory-grid .task-card h3 {
  font-size: 18px;
  margin-top: 4px;
  line-height: 1.25;
}
.factory-grid .task-card {
  padding: 10px 14px;
}
</style>

<!--
PRESENTER NOTES, MY FACTORY
- Rough timing: 11:30 to 12:40.
- Status line: the factory works and has safety checks. Publishing on its own goes live this week. Do not say it has published end to end.
- Hunt: Agent bug hunt, Sundays 06:00 UTC.
- Fix: Agent bug fix, daily 07:00 UTC.
- Review: a second agent reads the work. Not a weekly cron.
- QA: Playwright on the preview, and publish QA for content.
- Publish: publish-check, publish-merge, publish-smoke. Code is in. First real content publish is still ahead.
- Each one is its own loop. Next slides walk the six steps people can copy.
-->
