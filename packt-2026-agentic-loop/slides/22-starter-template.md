---
layout: default
class: devsum-slide
---

<div class="slide-inner">

<h2 style="font-size:38px;margin-bottom:8px">Starter template</h2>
<p class="lede" style="margin-bottom:10px">Generic config. No secrets. Copy and fill in your own names.</p>

<pre class="code-block" style="font-size:18px;line-height:1.55;max-width:980px;margin:0 auto">
<span class="cm"># agentic-loop.yml  (pseudo-config)</span>
<span class="prop">trigger:</span>    schedule | label | pull_request
<span class="prop">action:</span>     <span class="str">"one clear job in plain language"</span>
<span class="prop">verify:</span>     <span class="str">"proof it happened, not just finished"</span>
<span class="prop">on_fail:</span>    retry | stop | open_revert_and_wait
<span class="prop">retries:</span>    <span class="num">2</span>
<span class="prop">human_gate:</span> <span class="str">"merge | publish | spend | delete"</span>
<span class="prop">alert:</span>      silence | failure | both
<span class="prop">identity:</span>   bot_app + short_lived_token + one_repo
</pre>

</div>

<!--
PRESENTER NOTES, STARTER TEMPLATE
- Rough timing: 27:00 to 28:00.
- Walk the fields quickly. Emphasize verify and human_gate.
- No real tokens, keys, or repo secrets on this slide.
-->
