---
theme: default
title: One railway knowledge graph, many uses
info: |
  ## One railway knowledge graph, many uses
  Asset management, RINF with the ERA ontology, and open-source tools that help.
  ERA webinar "Don't miss the ontology train!" · 3 December 2026.
base: /
routerMode: hash
colorSchema: light
layout: cover
class: cdl-cover
transition: slide-left
mdc: true
highlighter: shiki
lineNumbers: false
seoMeta:
  ogTitle: One railway knowledge graph, many uses
  ogDescription: Bane NOR's journey with the ERA ontology as producer and consumer of RINF, and open-source tools for other railway users.
drawings:
  persist: false
---

<div class="cv-bg" />
<div class="cv-fade" />
<svg class="cv-stars" viewBox="0 0 980 552">
<polygon points="669.0,142.0 671.0,148.2 677.6,148.2 672.3,152.1 674.3,158.3 669.0,154.4 663.7,158.3 665.7,152.1 660.4,148.2 667.0,148.2" />
<polygon points="744.0,162.1 746.0,168.3 752.6,168.3 747.3,172.2 749.3,178.4 744.0,174.5 738.7,178.4 740.7,172.2 735.4,168.3 742.0,168.3" />
<polygon points="798.9,217.0 800.9,223.2 807.5,223.2 802.2,227.1 804.2,233.3 798.9,229.4 793.6,233.3 795.6,227.1 790.3,223.2 796.9,223.2" />
<polygon points="819.0,292.0 821.0,298.2 827.6,298.2 822.3,302.1 824.3,308.3 819.0,304.4 813.7,308.3 815.7,302.1 810.4,298.2 817.0,298.2" />
<polygon points="798.9,367.0 800.9,373.2 807.5,373.2 802.2,377.1 804.2,383.3 798.9,379.4 793.6,383.3 795.6,377.1 790.3,373.2 796.9,373.2" />
<polygon points="744.0,421.9 746.0,428.1 752.6,428.1 747.3,432.0 749.3,438.2 744.0,434.3 738.7,438.2 740.7,432.0 735.4,428.1 742.0,428.1" />
<polygon points="669.0,442.0 671.0,448.2 677.6,448.2 672.3,452.1 674.3,458.3 669.0,454.4 663.7,458.3 665.7,452.1 660.4,448.2 667.0,448.2" />
<polygon points="594.0,421.9 596.0,428.1 602.6,428.1 597.3,432.0 599.3,438.2 594.0,434.3 588.7,438.2 590.7,432.0 585.4,428.1 592.0,428.1" />
<polygon points="539.1,367.0 541.1,373.2 547.7,373.2 542.4,377.1 544.4,383.3 539.1,379.4 533.8,383.3 535.8,377.1 530.5,373.2 537.1,373.2" />
<polygon points="519.0,292.0 521.0,298.2 527.6,298.2 522.3,302.1 524.3,308.3 519.0,304.4 513.7,308.3 515.7,302.1 510.4,298.2 517.0,298.2" />
<polygon points="539.1,217.0 541.1,223.2 547.7,223.2 542.4,227.1 544.4,233.3 539.1,229.4 533.8,233.3 535.8,227.1 530.5,223.2 537.1,223.2" />
<polygon points="594.0,162.1 596.0,168.3 602.6,168.3 597.3,172.2 599.3,178.4 594.0,174.5 588.7,178.4 590.7,172.2 585.4,168.3 592.0,168.3" />
</svg>

<div class="cv-panel">

<div class="flex items-center gap-3 mb-6">
  <img src="/assets/matdata.svg" class="h-9 w-9" style="filter: brightness(0) invert(1)" alt="Matdata logo" />
  <span class="text-lg font-bold">Matdata &</span>
  <img src="/assets/banenor-logo-inverted.svg" class="h-9" alt="Bane NOR logo" />
</div>

<div class="kicker">ERA webinar · Don't miss the ontology train!<br>3 December 2026</div>

# One railway knowledge graph, many uses

<div class="cdl-sub">asset management, RINF with the ERA ontology,<br>and open-source tools that help</div>

<div class="mt-8 opacity-90 text-sm">
Mathias Vanden Auweele · Matdata<br>
for Bane NOR's Digital Infrastructure Model (DIM)
</div>

</div>

<div class="cover-qr">
  <img src="/assets/qr/slides.svg" alt="QR code for these slides" />
  <div>Slides</div>
</div>

<style>
.cv-bg { position: absolute; inset: 0; background: url(/assets/dim-background.png) -66px -204px / 1470px auto no-repeat; }
.cv-fade { position: absolute; inset: 0; background: linear-gradient(90deg, rgba(0,38,92,.96) 0%, rgba(0,38,92,.88) 38%, rgba(0,38,92,.25) 62%, rgba(0,38,92,0) 100%); }
.cv-stars { position: absolute; inset: 0; width: 100%; height: 100%; fill: #FFD617; }
.cv-panel { position: absolute; inset: 0 46% 0 0; padding: 0 0 0 56px; display: flex; flex-direction: column; justify-content: center; color: #fff; z-index: 2; }
.cv-panel h1 { color: #fff !important; font-size: 2.6rem !important; line-height: 1.08 !important; margin: 10px 0 0; }
.cv-panel h1::after { margin-inline: 0 !important; margin-top: 16px; }
.cv-panel .kicker { color: var(--c-yellow); }
.cv-panel .cdl-sub { font-size: 1.15rem; }
.cv-panel p { margin: 0; }
.cover-qr { position: absolute; right: 40px; bottom: 36px; z-index: 6; text-align: center; color: #fff; font-size: 12px; opacity: .95; }
.cover-qr img { width: 88px; height: 88px; background: #fff; padding: 4px; border-radius: 8px; margin-bottom: 4px; }
</style>

<!--
[0:15] Thank you. I'm Mathias, from Matdata, and I work with Bane NOR, the Norwegian infrastructure manager, on their Digital Infrastructure Model. In the next fifteen minutes: what a knowledge graph does for an infrastructure manager, how RINF comes out of it with the ERA ontology, and some open-source tools that can help you.
-->

---
station: Start
---

# Two parts, fifteen minutes

<div class="grid grid-cols-2 gap-6 mt-8">

<div class="glass p-5 part" style="border-top:4px solid var(--c-sky)">
<div class="kicker">Part 1 · the infrastructure manager</div>
<h3>Bane NOR's journey</h3>
<ul>
<li>One asset knowledge graph for the whole railway</li>
<li>What it is <b>used for</b>, every day</li>
<li>RINF is <b>one of those use cases</b>, with the ERA ontology</li>
<li>Mapping challenges and data quality</li>
<li>Producer <b>and</b> consumer, lessons learnt</li>
</ul>
</div>

<div class="glass p-5 part" style="border-top:4px solid var(--c-pink)">
<div class="kicker">Part 2 · for every railway user</div>
<h3>Open-source tools on RINF</h3>
<ul>
<li><b>RINF Atlas</b>: all of RINF on a map</li>
<li><b>Routebook</b>: a route book from RINF data</li>
<li><b>TripleTrail</b>: a fast RDF database made for network data</li>
<li>What "free and open source" means for you</li>
</ul>
</div>

</div>

<style>
.part h3 { font-size: 1.35rem; margin: 8px 0 10px; color: var(--c-heading); }
.part ul { font-size: 1rem; line-height: 1.7; }
</style>

<!--
[0:20] Two parts. First the infrastructure manager's side: the knowledge graph Bane NOR manages its assets in, what it is used for, and how RINF comes out of it as one of those use cases. Then tools: three open-source applications built on RINF and the ERA ontology that anyone here can use tomorrow.
-->

---

<ShatteredRailway :step="$clicks" />

<div v-click="3" />

<!--
[1:00] Why did Bane NOR start this? A railway is one connected system: track, signals, energy, stations, trains, money.
(click) Then we put it into computers, and it broke into pieces.
(click) Every department picked up the pieces it needed and built its own system: maintenance, timetabling, finance, energy, projects. Each has its own copy of the track, each a little different, and a change in one never reaches the others.
(click) DIM, the Digital Infrastructure Model, puts the picture back together: one model of the railway, as a knowledge graph, and every use is a view on it. RINF is one of those views.
-->

---
station: DIM
---

# DIM, the Digital Infrastructure Model: in production

<ConsumersHub />

<!--
[0:50] DIM, the Digital Infrastructure Model, is one asset knowledge graph, and it is not a pilot. It is in production and others depend on it. The ERTMS programme uses it as the starting point to engineer ETCS. Traffic planners calculate run times on it. Train operators get platform lengths from it. Traffic management and timetabling are next.
And RINF, bottom left, is generated from the same graph. It is one use among several, not the reason the graph exists.
-->

---
station: Value
---

# Creating value through applications

<ValueTour />

<!--
[0:15] So what does one knowledge graph give an infrastructure manager, apart from RINF? Eight things run on the same graph today: a portal with files and datasets, a web page for every asset, key figures, a search you build by clicking, a map, the link to timetable planning, a quality portal and an interface for software developers. Three of them, quickly.
-->

---
layout: full
---

<Clip full src="/assets/02-key-figures.gif" caption="Key figures, computed from the graph" />

<!--
[0:15] Key figures: how many kilometres of track, how many switches, how many signals. Computed from the graph on every build. No spreadsheet, no manual count.
-->

---
layout: full
---

<Clip full src="/assets/08-dim-atlas.png" caption="DIM Atlas · every asset on the map, filtered by type, and a line profile of gradient and speed" />

<!--
[0:25] DIM Atlas puts every asset on a map: almost two hundred thousand objects, from stations to signals and balises. Pick a line and you get its profile: gradient and maximum speed along the route. Engineers and planners use this without knowing there is a knowledge graph underneath.
-->

---
layout: full
---

<Clip full src="/assets/07-data-validation-portal.gif" caption="Data quality portal · the checks of every run, a quality score and progress over time" />

<!--
[0:15] And data quality: every run is checked, there is a score, and you see how the findings evolve. The owners of the source systems can act on it. Remember this one, it comes back with RINF.
-->

---
station: RINF
---

# DIM is mapped to the ERA ontology, and RINF is generated from it

<div class="grid grid-cols-5 gap-6 mt-1">

<div class="col-span-2 text-sm leading-relaxed">

- DIM is described with the **railML ontology**: railML 3 and RailTopoModel as a knowledge graph.
- **Rules map it to the ERA ontology**, parameter by parameter.
- RINF is **generated on every build**: a correction in a source system reaches the next RINF export without anyone editing RINF.
- DIM holds the **topology**, so we can publish more than stations and lines.

<div v-click class="glass p-3 mt-4 glow-sky">
We are proud to be able to say that Norway sent the <b class="hl-sky">first micro-level submission</b>: tracks, switches, signals and platforms, positioned on the topology.
</div>

</div>

<div class="col-span-3">
  <div class="flex gap-2 mb-1 text-xs">
    <span class="lvl" :class="{ on: $clicks < 1 }">Macro: operational points + sections of line</span>
    <span class="lvl" :class="{ on: $clicks >= 1 }">Micro: the topology</span>
  </div>
  <RinfMacroMicro :step="$clicks" />
  <div class="text-xs muted text-right">schematic</div>
</div>

</div>

<style>
.lvl { padding: 2px 10px; border-radius: 99px; border: 1px solid var(--c-stroke); color: var(--c-ink-mod); transition: all .4s; }
.lvl.on { border-color: var(--c-sky); color: var(--c-sky); background: var(--c-blue-bg); }
</style>

<!--
[0:50] Now RINF. DIM is described with the railML ontology: railML 3 and RailTopoModel, as a knowledge graph. Rules map it to the ERA ontology, parameter by parameter, and RINF is generated through that mapping on every build. When someone corrects a platform length in the source system, RINF follows; nobody edits RINF.
Most countries publish RINF at macro level: operational points connected by sections of line.
(click) Because DIM holds the topology, how every track connects to the next through the switches, we are proud to say that Norway sent the first submission at micro level: the real tracks, switches, signals and platforms, each positioned on that topology.
-->

---

# How the conversion works

<div class="flow mt-6">
  <div class="fbox src"><b>Source systems</b><span>network database, asset registers, timetable planning</span></div>
  <div class="arr">→</div>
  <div class="fbox dim"><b>DIM</b><span>Bane NOR's own model, described with the railML ontology</span></div>
  <div class="arr">→</div>
  <div class="fbox rules"><b>Mapping rules</b><span>from the railML ontology to the ERA ontology, parameter by parameter</span></div>
  <div class="arr">→</div>
  <div class="fbox era"><b>RINF in the ERA ontology</b><span>about 1.5 million facts</span></div>
  <div class="arr">→</div>
  <div class="fbox check"><b>ERA's own checks</b><span>the published validation shapes, before upload</span></div>
</div>

<div class="back"><span>findings go back to the rules, to DIM, or to the owner of the source</span></div>

<div class="grid grid-cols-3 gap-4 mt-6 text-sm">
<div class="glass p-3"><b class="hl-sky">We build from our own model and enriched it with the ERA ontology.</b> The ERA ontology is the shared language we publish in.</div>
<div class="glass p-3"><b class="hl-purple">Rules, not a program.</b> Each rule says: when DIM has this, RINF gets that. They can be read, reviewed and versioned.</div>
<div class="glass p-3"><b class="hl-green">Checked like ERA checks it.</b> Same ontology, same validation shapes, every run.</div>
</div>

<style>
.flow { display: flex; align-items: stretch; gap: 6px; }
.fbox { flex: 1; background: var(--c-surface); border: 1px solid var(--c-stroke); border-radius: 12px; padding: 10px 10px; display: flex; flex-direction: column; gap: 4px; border-top: 4px solid var(--c-ink-subtle); }
.fbox b { font-family: var(--bn-font); font-size: 14px; color: var(--c-heading); line-height: 1.2; }
.fbox span { font-size: 11.5px; line-height: 1.35; color: var(--c-ink-mod); }
.fbox.dim { border-top-color: var(--c-sky); }
.fbox.rules { border-top-color: var(--c-purple); }
.fbox.era { border-top-color: var(--c-amber); }
.fbox.check { border-top-color: var(--c-green); }
.arr { align-self: center; color: var(--c-sky); font-size: 20px; font-weight: 700; }
.back { margin: 8px 0 0 20%; border: 1.5px dashed var(--c-ink-subtle); border-top: 0; border-radius: 0 0 12px 12px; height: 26px; position: relative; }
.back::before { content: '▲'; position: absolute; left: -7px; top: -12px; font-size: 11px; color: var(--c-ink-subtle); }
.back span { position: absolute; left: 50%; bottom: -9px; transform: translateX(-50%); background: var(--c-bg); padding: 0 10px; font-size: 12px; color: var(--c-ink-mod); white-space: nowrap; }
</style>

<!--
[0:45] How does it work, without the technical detail? The source systems feed DIM, Bane NOR's own model, described with the railML ontology. The mapping rules, from the railML ontology to the ERA ontology, generate RINF from it, and the result is checked with ERA's own published validation shapes before anything is uploaded. Findings flow back.
Three choices. We build from our own model and enriched it with the ERA ontology: that is the shared language we publish in. The mapping is a set of rules people can read, one per parameter. And we check the way ERA checks, on every run.
-->

---

# Data quality: the checks tell you where to look

<div class="grid grid-cols-5 gap-6 mt-2">

<div class="col-span-2 text-sm leading-relaxed">

- Every run is validated with **ERA's validation shapes**, before upload.
- Each finding is one of four kinds, each with its own **owner**.
- Fixing the source fixes RINF **and** every other use of DIM.

<div class="glass p-3 mt-4" style="border-left:4px solid var(--c-green)">
Between two runs this week, the blocking findings went from <b class="hl-green">about 2,100 to under 300</b>: a handful of rule fixes, and one check that ERA had already corrected.
</div>

</div>

<div class="col-span-3 grid grid-cols-2 gap-3">
<div class="dq glass" style="border-top:3px solid var(--c-purple)"><div class="kicker">Our rules</div><p>The translation is wrong. Example: a date written in a form the ERA SHACL rules do not allow.</p><i>We fix the rule.</i></div>
<div class="dq glass" style="border-top:3px solid var(--c-sky)"><div class="kicker">Our data</div><p>The asset data is incomplete. Example: a switch with no position on the topology.</p><i>The source owner fixes it.</i></div>
<div class="dq glass" style="border-top:3px solid var(--c-amber)"><div class="kicker">Data we don't have</div><p>A parameter no system holds yet.</p><i>We are building a managed way to fill it in.</i></div>
<div class="dq glass" style="border-top:3px solid var(--c-pink)"><div class="kicker">The shared rules</div><p>A check that does not fit reality, or two checks that contradict each other.</p><i>We raise it with ERA.</i></div>
</div>

</div>

<style>
.dq { padding: 10px 12px; }
.dq p { font-size: 12.5px; line-height: 1.4; margin: 6px 0 4px; }
.dq i { font-size: 12px; color: var(--c-ink-mod); }
</style>

<!--
[0:50] Data quality, the portal you saw. For RINF, every run is validated with ERA's shapes before we upload. Each finding is one of four kinds, each with its own owner.
Our rules: the translation is wrong, we fix the rule. Our data: the asset is incomplete, for example a switch without a position; that goes to the owner of the source system. Data we don't have: that goes to the system we are building to fill in those blanks. And the shared rules: sometimes a check doesn't fit reality, and then we raise it with ERA.
The important part: when the source is fixed, RINF is fixed, and so is every other use of DIM. RINF validation is a free quality check on our asset data.
-->

---
station: Challenges
---

# Where the mapping was hard

<div class="grid grid-cols-3 gap-3 mt-3">

<div v-click class="ch glass" style="border-left:4px solid var(--c-sky)">
<h3>1 · Similar words, different things</h3>
<p>DIM knows the Norwegian <b>"line sections"</b>, but not RINF's <b>"sections of line"</b>. No source system had them: we derive them from the operational points.</p>
</div>

<div v-click class="ch glass" style="border-left:4px solid var(--c-amber)">
<h3>2 · Parameters nobody keeps</h3>
<p>RINF asks for values no asset system holds, such as the maximum permitted train length per track. We are building a system to <b>fill in those blanks and manage them</b>, instead of hard-coding them in mapping rules or temporary GIS applications.</p>
</div>

<div v-click class="ch glass" style="border-left:4px solid var(--c-purple)">
<h3>3 · National words, European lists</h3>
<p>Our types of stations, signals and tracks must land on ERA's code lists. Some have no clean match: is a <b>block post</b> an operational point?</p>
</div>

<div v-click class="ch glass" style="border-left:4px solid var(--c-pink)">
<h3>4 · A moving target</h3>
<p>The ontology evolves: <b>version 4.0</b> is out. Other readers of RINF move later, so for a while we publish the old and the new form side by side, and must know which version each check uses.</p>
</div>

<div v-click class="ch glass" style="border-left:4px solid var(--c-green)">
<h3>5 · Agreeing on meaning</h3>
<p><b>Semantic alignment is hard</b>: what is a primary location, what does "part of" mean, what does validity mean? It is even harder when applications and legacy data are already built on inconsistent semantics.</p>
</div>

<div v-click class="ch glass" style="border-left:4px solid var(--c-teal)">
<h3>6 · The checks need checking too</h3>
<p>The shared validation rules are young. We raised <b>dozens of public issues</b>, most of them on checks that never fired or rejected valid data. Many were fixed within weeks.</p>
</div>

</div>

<style>
.ch { padding: 10px 13px; }
.ch h3 { font-size: .98rem; margin: 0 0 4px; color: var(--c-heading); }
.ch p { font-size: .8rem; line-height: 1.42; margin: 0; color: var(--c-ink-mod); }
.ch p b { color: var(--c-ink); }
</style>

<!--
[1:30] Where was it hard? Six things, quickly.
(click) One: similar words, different things. DIM knows the Norwegian line sections, but RINF asks for sections of line, and those are not the same. No system at Bane NOR had them. We derive them from the operational points.
(click) Two: parameters nobody keeps. RINF asks for values that no asset system holds, for example the maximum permitted train length per track. We are building a system to fill in those blanks in a way we can manage, instead of hard-coding them in the mapping rules or in temporary GIS applications.
(click) Three: national words on European lists. Our types of stations and signals must map to ERA's code lists, and some don't match cleanly. A block post: operational point or not? Infrastructure managers answer that differently today.
(click) Four: a moving target. The ontology improves, which is good; version 4.0 is out. But other readers of RINF move at their own pace, so for a while we publish the old form and the new one together, and we need to know which version of the checks an upload is validated against.
(click) Five, the biggest one: agreeing on meaning. What is a primary location? What does "part of" mean? What does validity mean? Finding semantic alignment is hard, and even harder when applications and legacy data are already built on inconsistent semantics.
(click) Six: the checks need checking too. The shared validation rules are young. We raised dozens of public issues, most on checks that never fired or that rejected valid data. Many were fixed within weeks, and that is how it should work.
-->

---

# Producer, and consumer

<div class="grid grid-cols-2 gap-6 mt-4">

<div class="glass p-4" style="border-top:4px solid var(--c-sky)">
<div class="kicker">What Bane NOR gives</div>
<ul class="pc">
<li>The Norwegian network in RINF, with its full <b>topology</b> (micro level)</li>
<li><b>Feedback</b> on the ontology and the validation shapes, as public issues</li>
<li>Experience shared with other infrastructure managers, in workshops like this one</li>
</ul>
</div>

<div class="glass p-4" style="border-top:4px solid var(--c-green)">
<div class="kicker">What Bane NOR gets back</div>
<ul class="pc">
<li><b>Shared reference data</b>: border points and code lists we don't have to invent</li>
<li>A <b>free quality check</b> on our own asset data</li>
<li>The <b>neighbours' networks</b> in the same language: a route from Oslo to Stockholm in one dataset</li>
<li><b>Tools</b> built by others on RINF work on our data from day one</li>
</ul>
</div>

</div>

<div v-click class="mt-5 text-center big-quote" style="font-size:1.25rem">
Publishing in a shared language turns a <span class="hl-amber">legal obligation</span> into something we <span class="hl-green">use ourselves</span>.
</div>

<style>
.pc { font-size: .95rem; line-height: 1.5; margin-top: 8px; }
.pc li { margin-bottom: 6px; }
</style>

<!--
[0:45] Bane NOR is a producer of RINF. But also a consumer.
What we give: the network with its full topology, the micro level, feedback on the ontology and the shapes as public issues, and experience.
What we get back: shared reference data, such as the border points and the code lists, that we don't have to invent. A free quality check on our own assets. The networks of our neighbours in the same language, so a route from Oslo to Stockholm is one question to one dataset. And tools that others build on RINF work on our data from day one. I'll show three in a minute.
(click) That changes RINF from a legal obligation into something we use ourselves.
-->

---

# Lessons learnt

<div class="mt-4 max-w-3xl mx-auto text-left space-y-3">
<div v-click class="tkw glass"><i class="num sky">1</i><b class="hl-sky">Build the graph for your own business, RINF follows.</b> Planning, ETCS, maps and RINF are views on one model.</div>
<div v-click class="tkw glass"><i class="num purple">2</i><b class="hl-purple">RDF lets several data models describe the same data.</b> We use our own, railML's and ERA's side by side on the same data.</div>
<div v-click class="tkw glass"><i class="num green">3</i><b class="hl-green">Validate on every run, and give every finding an owner.</b> A fixed source system improves every use.</div>
<div v-click class="tkw glass"><i class="num pink">4</i><b class="hl-pink">Talk back.</b> The ontology is developed in the open; issues get answered and it improves.</div>
</div>

<style>
.tkw { padding: 9px 14px; font-size: 1.05rem; line-height: 1.35; }
.num { margin-right: 10px; vertical-align: middle; width: 26px; height: 26px; border-radius: 50%; display: inline-flex; align-items: center; justify-content: center; font-style: normal; font-weight: 700; font-family: var(--bn-font); color: #fff; font-size: 14px; }
.num.sky { background: var(--c-sky); } .num.amber { background: var(--c-amber); } .num.green { background: var(--c-green); } .num.purple { background: var(--c-purple); } .num.pink { background: var(--c-pink); }
.hl-pink { color: var(--c-pink); }
</style>

<!--
[0:45] Four lessons.
(click) Build the graph for your own business, and RINF follows. Planning, ETCS, the maps and RINF are views on one model. Generate RINF, don't maintain it.
(click) RDF lets several data models describe the same data. We use our own model, railML's and ERA's side by side on the same data. You don't have to choose one.
(click) Validate on every run and give every finding an owner. A fixed source system improves every use.
(click) And talk back. The ontology is developed in the open. We filed issues, they were answered, and the ontology got better.
-->

---
layout: section
station: Open source
---

<div class="kicker">Part 2</div>

# Open-source tools on RINF

<div class="mt-4 text-sm muted">built on the ERA ontology and the public RINF data · free to use · the code is public</div>

<!--
[0:10] Part two. Once the data is in a shared language, tools become reusable. Three open-source applications, all running on the public RINF data.
-->

---

# RINF Atlas: all of RINF on one map

<div class="grid grid-cols-12 gap-5">

<div class="col-span-8">
<Fade :shots="[
  { src: '/assets/atlas/1-profile.png', caption: 'Line profile: speed, contact line and gauge between two stations' },
  { src: '/assets/atlas/2-europe.png', caption: 'Every country and infrastructure manager, production and test data' },
  { src: '/assets/atlas/3-datasets.png', caption: 'Every published dataset, with its status and date' },
  { src: '/assets/atlas/4-element.png', caption: 'Click any element: its properties and the result of the ERA checks' },
  { src: '/assets/atlas/5-profile-detail.png', caption: 'Oslo S to Lillestrøm: speed, contact line, voltage and gauge per section' },
]" />
</div>

<div class="col-span-4 app-list" style="font-size:13px">

- **Search and filter** on any parameter
- **Thematic maps**: colour by speed, electrification, …
- **Predefined views**: TEN-T corridors, ERTMS, …
- **Line profile** and **vehicle check**
- **Describe**: everything RINF knows about an element
- **Data quality**: ERA's checks, on the map
- **OGC Features endpoint** for GIS apps such as QGIS
- Version 2 will run on **TripleTrail**

<div class="app-foot">
  <img src="/assets/qr/rinf-atlas.svg" alt="QR code for RINF Atlas" />
  <div><b>rinf-atlas.matdata.eu</b><br><span>github.com/Matdata-eu/rinf-atlas<br>MIT licence</span></div>
</div>

</div>

</div>

<!--
[1:10] RINF Atlas puts all of RINF on one map: every country, every infrastructure manager, production and test data side by side. The screenshots change by themselves: a line profile from Oslo to Lillestrøm with speed, contact line and gauge along the route; the whole of Europe; the list of datasets; and the page of a single element. You can search and filter on any parameter, colour the map with it as a thematic map, or open a predefined view such as the TEN-T corridors. Describe shows everything RINF knows about one element.
There is a vehicle check: describe a train and see where it can run. GIS applications such as QGIS can read the data directly through a standard endpoint. And a data quality view: the result of ERA's checks, shown on the map, element by element. As an infrastructure manager you can look at your own data the way others see it, the day after you upload.
-->

---

# Routebook: a route book from RINF data

<div class="grid grid-cols-12 gap-5">

<div class="col-span-8">
<Fade :shots="[
  { src: '/assets/routebook/1-route.png', caption: 'Oslo to Drammen: the route and what a driver meets, in order' },
  { src: '/assets/routebook/2-schematic.png', caption: 'Schematic track diagram of the route' },
  { src: '/assets/routebook/3-drive.png', caption: 'Drive view: the next signal, speed change or station ahead' },
  { src: '/assets/routebook/4-strip.png', caption: 'Line strip, like a paper route book: speed, gradient, energy, train protection' },
  { src: '/assets/routebook/5-bergen.png', caption: 'Oslo to Bergen: 455 km and 3,800 items' },
]" />
</div>

<div class="col-span-4 app-list" style="font-size:13px">

- Pick **two stations**: the route follows the real tracks
- Speed, gradient, tunnels, signals, switches, **in order**
- Works **across borders**
- **Honest about gaps**: from RINF, derived, or missing
- Needs the micro level: a reason to publish it
- **Possible through collaboration**: managing train drivers' route knowledge, an interface with the telematics common interface (CI)

<div class="app-foot">
  <img src="/assets/qr/routebook.svg" alt="QR code for Routebook" />
  <div><b>routebook.matdata.eu</b><br><span>github.com/Matdata-eu/rinf-routebook<br>MIT licence</span></div>
</div>

</div>

</div>

<!--
[1:00] Routebook asks: what can you do with micro-level RINF data, the topology? Pick two stations. It computes the route over the tracks and lists what a driver meets along the way, in order: speed, gradient, tunnels, signals, switches, stations. Here Oslo to Drammen: forty kilometres, almost three hundred items. The other views: a schematic of the tracks, a drive view, and a strip like a paper route book.
It works across borders, and it is honest about gaps: every line says whether the value comes from RINF, is derived, or is missing. It is a demonstration, not an operational route book. But it shows what becomes possible when infrastructure managers publish the micro level. And more is possible through collaboration: managing the route knowledge of train drivers, or an interface with the telematics common interface.
-->

---
class: tt-slide
---

<BgVideo src="/assets/tripletrail-bg.mp4" poster="/assets/tripletrail-bg.png" />
<div class="tt-shade" />

<img src="/assets/tripletrail-logo-dark.svg" class="tt-logo" alt="TripleTrail" />

# A fast RDF database made for network data

<div class="grid grid-cols-2 gap-8 mt-2">

<div class="text-sm tt-list">

- Stores data in the **ERA ontology**, or any other
- Understands **where things are** and **how to get from A to B**: maps and routes are built in
- Runs **rules and validation** itself: the RINF conversion and ERA's checks
- A drop-in for triple stores many of us already use
- A drop-in for RDF libraries such as **Oxigraph**, **pySHACL** and **RDFLib**

<div class="app-foot">
  <img src="/assets/qr/tripletrail.svg" alt="QR code for TripleTrail" />
  <div><b>github.com/Matdata-eu/tripletrail</b><br><span>Apache 2.0 licence</span></div>
</div>

</div>

<div class="flex flex-col gap-3 justify-center">
<div v-click class="tt-card"><b>The engine for the coming RINF Atlas 2</b><span>the map, the search and the checks will all run on it: all of RINF, 101 datasets and 40 million facts, loads in 16 minutes on a small server</span></div>
</div>

</div>

<style>
.slidev-layout.tt-slide { background: url(/assets/tripletrail-bg.png) center / cover no-repeat, #060A12 !important; }
.tt-video { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; z-index: 0; }
.tt-shade { position: absolute; inset: 0; z-index: 0; background: linear-gradient(90deg, rgba(6, 10, 18, .82) 0%, rgba(6, 10, 18, .35) 55%, rgba(6, 10, 18, .1) 100%); }
.tt-slide > *:not(.tt-video):not(.tt-shade) { position: relative; z-index: 1; }
.slidev-layout.tt-slide { color: #E6EEF9; }
.tt-slide b, .tt-slide strong { color: #fff !important; }
.tt-slide .app-foot span { color: #B8C6DA; }
.tt-slide .app-foot img { border: 0; }
.tt-slide h1 { background: none !important; color: #fff !important; -webkit-text-fill-color: #fff; }
.tt-slide h1::after { background: #F5B700 !important; box-shadow: none !important; }
.tt-logo { height: 34px; margin-bottom: 14px; }
.tt-list li { margin-bottom: 6px; font-size: .95rem; line-height: 1.4; }
.tt-card { border: 1px solid rgba(120, 170, 230, .28); border-radius: 14px; background: rgba(8, 22, 42, .82); padding: 14px 16px; backdrop-filter: blur(4px); }
.tt-card b { display: block; color: #8CC4FF !important; font-size: 1rem; }
.tt-card span { font-size: .92rem; color: #DFE9F4; line-height: 1.4; }
</style>

<!--
[1:00] The third one sits underneath. TripleTrail is a fast RDF database for this kind of data. It stores data in the ERA ontology, or any other. What makes it different: it understands where things are and how to get from A to B. Maps and routes are built in, which is what railway questions need. And it runs the rules and the validation itself.
It is a drop-in for triple stores many of us already use, and for RDF libraries such as Oxigraph, pySHACL and RDFLib.
(click) It is the engine for the coming version 2 of RINF Atlas, which is not finished yet: the map, the search and the checks will all run on it. All of RINF, forty million facts, loads in sixteen minutes on a small server.
-->

---

# Free and open source, maintained by a company

<div class="grid grid-cols-4 gap-3 mt-6">
<div v-click class="foss glass" style="border-top:4px solid var(--c-sky)"><div class="ic">€0</div><b>Use them for free</b><p>The public sites, or your own copy. No licence fee, no account.</p></div>
<div v-click class="foss glass" style="border-top:4px solid var(--c-green)"><div class="ic">⎘</div><b>Copy and change them</b><p>The code is public under MIT and Apache 2.0 licences. Adapt it to your network and your rules.</p></div>
<div v-click class="foss glass" style="border-top:4px solid var(--c-amber)"><div class="ic">⇄</div><b>Ask anyone to run them</b><p>Your own IT, or any supplier you choose, can host, install or extend them. No lock-in.</p></div>
<div v-click class="foss glass" style="border-top:4px solid var(--c-pink)"><div class="ic">☎</div><b>Support exists</b><p>The tools are maintained by Matdata, which can also offer support if you want or need a contract behind them.</p></div>
</div>

<div v-click class="mt-8 text-center big-quote" style="font-size:1.2rem">
"Who do we call when it breaks?" has an answer. And it does not have to be the same company forever.
</div>

<style>
.foss { padding: 14px 14px; }
.foss .ic { font-family: var(--bn-font); font-size: 1.7rem; font-weight: 700; color: var(--c-heading); line-height: 1; margin-bottom: 8px; }
.foss b { display: block; font-size: 1.02rem; color: var(--c-heading); margin-bottom: 4px; }
.foss p { font-size: .82rem; line-height: 1.42; margin: 0; color: var(--c-ink-mod); }
</style>

<!--
[1:00] One thing to say plainly. These tools are maintained by a company, Matdata, my own. And they are free and open source. What does that mean for you?
(click) You can use them for free: the public sites, or your own copy.
(click) You can copy and change them. The code is public, under permissive licences.
(click) You can ask anyone to host, install or adapt them: your own IT department or a supplier of your choice.
(click) And if you want or need a contract behind them, support is available.
(click) Many organisations hesitate with open source because of one question: who do we call when it breaks? Here there is an answer, and it doesn't have to be the same company forever.
-->

---
station: Q&A
---

# Take it further

<div class="grid grid-cols-2 gap-5 mt-1">

<div>
<div class="kicker mb-2">More open-source tools</div>
<div class="lk glass"><b>RINF Describe</b> <i>a readable page for every RINF resource</i><span>github.com/Matdata-eu/rinf-describe</span></div>
<div class="lk glass"><b>ERA RINF example</b> <i>a small fictive RINF dataset, explained</i><span>matdata-eu.github.io/era-rinf-example</span></div>
<div class="lk glass"><b>SHACL Report</b> <i>validation results people can read</i><span>shacl-report.matdata.eu</span></div>
<div class="lk glass"><b>RDF Rules Playground</b> <i>try mapping rules in the browser</i><span>rdf-rules-playground.matdata.eu</span></div>
<div class="lk glass"><b>Ontology Explorer</b> <i>ontologies as diagrams</i><span>matdata-eu.github.io/ontology-explorer</span></div>
<div class="lk glass"><b>MatGUI</b> <i>query workbench with map and charts</i><span>matgui.matdata.eu</span></div>
</div>

<div>
<div class="kicker mb-2">Slide decks</div>
<div class="lk glass"><b>Building the Norwegian Railway Knowledge Graph</b><span>cdl2026.matdata.eu</span></div>
<div class="lk glass"><b>RINF data provisioning workshop</b><span>matdata-eu.github.io/slides-era-rinf-data-provisioning</span></div>
<div class="lk glass"><b>One network, one truth</b> <i>topology for RINF</i><span>matdata-eu.github.io/slides-railway-topology</span></div>
<div class="lk glass"><b>Dots and lines</b> <i>operational points and sections of line</i><span>matdata-eu.github.io/slides-railway-meso-macro-topology</span></div>
<div class="lk glass"><b>From XSD to ERA ontology</b> <i>telematics in ontology 4.0</i><span>matdata-eu.github.io/slides-telematics-xsd-to-era-ontology</span></div>

<div class="flex items-center gap-3 mt-2">
  <img src="/assets/qr/slides.svg" alt="QR code for these slides" class="rounded bg-white p-1" style="width:62px;height:62px" />
  <div class="text-xs leading-snug"><b class="text-sm">These slides, with every link</b><br><span class="muted">Everything else: github.com/Matdata-eu</span><br><span class="opacity-80">Mathias Vanden Auweele · mathias@matdata.eu</span></div>
</div>
</div>

</div>

<style>
.lk { padding: 4px 12px 5px; margin-bottom: 5px; border-left: 3px solid var(--c-sky); line-height: 1.25; }
.lk b { font-size: 13px; color: var(--c-heading); }
.lk i { font-style: normal; font-size: 11.5px; color: var(--c-ink-mod); margin-left: 4px; }
.lk span { display: block; font-family: ui-monospace, monospace; font-size: 10px; color: var(--c-sky); }
</style>

<!--
[0:20] Everything is linked from these slides: more open-source tools, from an example RINF dataset to a report for validation results, and other slide decks, including the technical story of DIM and the RINF data provisioning workshop. Thank you. I'm happy to take questions in the Q&A.
-->
