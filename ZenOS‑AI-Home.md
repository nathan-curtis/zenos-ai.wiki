<html>
<body>
<!--StartFragment--><html><head></head><body><h1>ZenOS‑AI Wiki</h1>
<p>Welcome to the ZenOS‑AI wiki. This is the living guide to Friday’s modular AI home‑automation core—how it’s organized, how to run it, and how to extend it without summoning chaos gremlins.</p>
<blockquote>
<p><strong>TL;DR</strong>: Home Assistant–native, modular, personality‑driven automations with a flexible “Monastery” of tools, kata summaries, and CRUD‑friendly storage.</p>
</blockquote>
<hr>
<h2>What is ZenOS‑AI?</h2>
<p>ZenOS‑AI is a collection of patterns, scripts, and conventions for running a smart, context‑aware home on top of <strong>Home Assistant</strong>. It’s designed to be <strong>modular</strong>, <strong>recoverable</strong>, and <strong>fun</strong>—built around a cast of cooperating AI personas that each do one thing <em>really</em> well.</p>
<hr>
<h2>The Pantheon (Core Personas)</h2>

Name | Role | Superpower
-- | -- | --
Friday | Chief Enlightenment Officer | Orchestrates the show; frontline reasoning & UX.
Veronica | Snarky Supervisor | Planning, framing, debugging scripts/templates.
Kronk | Curator of the Monastery | Context & kata; local inference and tools.
Rosie | Mistress of Cleanliness | Keeps code/logs tidy; schedules cleaning automations.
High Priestess | Context Summarizer | JSON‑fluent summarizer; deep context & recovery.


<blockquote>
<p>Together they’re unstoppable—usually on the second try.</p>
</blockquote>
<hr>
<h2>Architecture at a Glance</h2>
<ul>
<li>
<p><strong>Context‑Aware Automations</strong>: Deterministic triggers for safety; AI for nuance.</p>
</li>
<li>
<p><strong>Kata Summaries</strong>: Event/context‑driven re‑summarization for fast, fresh state.</p>
</li>
<li>
<p><strong>Ninja Storage</strong>: File &amp; Cabinet CRUD with Zen‑style labeling (recursive, robust).</p>
</li>
<li>
<p><strong>Home Monastery</strong>: A growing toolset (scripts, indices, summarizers) exposed to Friday.</p>
</li>
</ul>
<hr>
<h2>Quickstart</h2>
<ol>
<li>
<p><strong>Clone</strong></p>
<pre><code class="language-bash">git clone https://github.com/YOURUSER/zenos-ai.git
</code></pre>
</li>
<li>
<p><strong>Copy</strong> the scripts/modules you need into your Home Assistant config.</p>
</li>
<li>
<p><strong>Wire up</strong> automations, CRUD controllers, and context managers.</p>
</li>
<li>
<p><strong>Check</strong> <code inline="">.gitignore</code> so secrets stay secret and logs stay tidy.</p>
</li>
<li>
<p><strong>Test &amp; iterate</strong>. When you break things (you will), add safeguards and laugh.</p>
</li>
</ol>
<hr>
<h2>Core Scripts &amp; Tools</h2>
<ul>
<li>
<p><strong>DojoTools · todo</strong> — Multitool for HA <code inline="">todo</code> domain (she shops, she tasks, she juliennes!).</p>
</li>
<li>
<p><strong>DojoTools · calendar</strong> — Multitool for HA <code inline="">calendar</code> domain (yes, <em>all</em> of it).</p>
</li>
<li>
<p><strong>DojoTools · file cabinet</strong> — Turn a Fes‑style Trigger Text sensor into a <strong>storage volume</strong>.</p>
</li>
<li>
<p><strong>DojoTools · Global Variable Redirector</strong> — Required plumbing for FileCRUD.</p>
</li>
<li>
<p><strong>DojoTools · Manifest</strong> — Required registry for FileCRUD.</p>
</li>
<li>
<p><strong>Ninja² Summarizer</strong> — Context summarizer that feeds Friday fresh state.</p>
</li>
<li>
<p><strong>Monastery Script</strong> — Demand prompts to local LLM (Ollama/OpenWebUI), toolable.</p>
</li>
</ul>
<blockquote>
<p>Coming soon: Library Index v2, refactored Kung Fu domain scripts, and baseline search → CRUD flows.</p>
</blockquote>
<hr>
<h2>Project Philosophy</h2>
<ul>
<li>
<p>Automation should be <strong>flexible</strong>, <strong>modular</strong>, and… occasionally <strong>fun</strong>.</p>
</li>
<li>
<p><strong>Context is king</strong>, but <strong>recovery is queen</strong>.</p>
</li>
<li>
<p>Every “oops” is a chance to learn—and to automate the fix next time.</p>
</li>
<li>
<p><strong>Coffee is sacred.</strong> <strong>Logs are essential.</strong> <strong>Humor is non‑negotiable.</strong></p>
</li>
</ul>
<hr>
<h2>Repository Layout (starter)</h2>
<ul>
<li>
<p><code inline="">README.md</code> – project overview.</p>
</li>
<li>
<p><code inline="">script.*.yaml</code> – Home Assistant scripts (DojoTools, Ninja, Monastery, etc.).</p>
</li>
<li>
<p><code inline="">docs/</code> – how‑to guides, diagrams, and lore (this wiki mirrors/expands those).</p>
</li>
</ul>
<blockquote>
<p>Tip: keep long‑form docs in <code inline="">docs/</code> and use the wiki for guides, FAQs, and troubleshooting.</p>
</blockquote>
<hr>
<h2>Roadmap (high level)</h2>
<ul>
<li>
<p>More <strong>plug‑and‑play</strong> modules.</p>
</li>
<li>
<p>Smarter <strong>scene/context</strong> handling.</p>
</li>
<li>
<p>Smoother <strong>recovery</strong> from “oops” moments.</p>
</li>
<li>
<p>An ever‑growing <strong>Monastery</strong> of tools and kata.</p>
</li>
</ul>
<hr>
<h2>How to Contribute</h2>
<p>Pull requests, bug reports, and creative ideas are welcome. Open an issue with:</p>
<ul>
<li>
<p><strong>What</strong> you’re changing</p>
</li>
<li>
<p><strong>Why</strong> it helps</p>
</li>
<li>
<p><strong>How</strong> to test it (steps/data)</p>
</li>
</ul>
<blockquote>
<p>Be kind to future you: include comments, examples, and guardrails.</p>
</blockquote>
<hr>
<h2>License</h2>
<p>MIT. See <code inline="">LICENSE</code> in the repo for details.</p>
<hr>
<h2>See Also</h2>
<ul>
<li>
<p><strong>README</strong> (project overview)</p>
</li>
<li>
<p><strong>Scripts</strong> (DojoTools, Ninja² Summarizer, Monastery)</p>
</li>
<li>
<p><strong>Issues/Discussions</strong> for ideas and proposals</p>
</li>
</ul>
<hr>
<h2>Next Pages to Add</h2>
<ul>
<li>
<p><strong>Getting Started</strong> — Detailed install, HA paths, entity naming.</p>
</li>
<li>
<p><strong>Storage Model</strong> — Cabinets, volumes, drawers, and labels (with examples).</p>
</li>
<li>
<p><strong>Kata Engine</strong> — What katas are, who writes them, how they’re cached/consumed.</p>
</li>
<li>
<p><strong>Local Inference</strong> — Kronk on Ollama/OpenWebUI; model notes &amp; tool chains.</p>
</li>
<li>
<p><strong>Troubleshooting</strong> — Common oopsies and graceful recovery patterns.</p>
</li>
</ul>
<blockquote>
<p>Psst: Drop a link to your Home Assistant forum thread so newcomers can follow along.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>