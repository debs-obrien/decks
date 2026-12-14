---
layout: default
class: devsum-slide
---

<div class="slide-inner">

<h2 style="font-size:36px;margin-bottom:8px">Starter template</h2>
<p class="lede" style="margin-bottom:10px">Copy this and fill in your own values. Never put secrets in it.</p>
<p style="font-size:20px;color:var(--text-dim);margin:0 0 12px;text-align:center">Ask me for the template.</p>

<pre class="code-block" style="font-size:18px;line-height:1.55;max-width:980px;margin:0 auto">
<span class="cm"># loop.yml</span>
<span class="prop">trigger:</span>    schedule | label | pull_request
<span class="prop">action:</span>     <span class="str">"one clear job"</span>
<span class="prop">check:</span>      <span class="str">"proof it happened"</span>
<span class="prop">on_fail:</span>    retry | stop | revert_and_wait
<span class="prop">retries:</span>    <span class="num">2</span>
<span class="prop">human_gate:</span> merge | publish | delete
<span class="prop">alert:</span>      failure | silence
<span class="prop">identity:</span>   bot_app + short_lived_token
</pre>

</div>

<!--
PRESENTER NOTES, STARTER TEMPLATE
- Rough timing: 26:40 to 27:20.
- There is no public URL for this template yet. Say "Ask me for the template."
- Never put secrets in it.
-->
