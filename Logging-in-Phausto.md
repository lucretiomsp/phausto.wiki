<html><head></head><body><h1>Logging in Phausto and Coypu</h1>
<h2>Why not Transcript</h2>
<ul>
<li>Couples emitting code to one output.</li>
<li>Strings only: nothing to inspect, filter or test.</li>
<li>UI-bound and slow; writing from Coypu's scheduler processes can stall timing.</li>
</ul>
<h2>Design</h2>
<ul>
<li><strong>Emitters</strong> (Phausto, Coypu) emit Beacon events. Beacon ships with Pharo, so no external dependency.</li>
<li><strong>Listeners</strong> decide where events go: Transcript, memory, the CoypuIDE log view, or nowhere.</li>
<li>Phausto and Coypu never depend on each other or on CoypuIDE.</li>
<li>Phausto keeps <code>traceAllParams</code> (Transcript) as a zero-dependency helper. IDE views live in CoypuIDE as extension methods.</li>
</ul>

Package | Contains
-- | --
Phausto | PhaustoEvent, PhaustoParametersEvent, PhaustoDSPNotInitialized
Coypu | CoypuEvent
CoypuIDE | CoypuBlocLogger, CoypuLogElement (Toplo), DSP >> displayParameters, DSP >> openLog


<h2>CoypuIDE log view internals</h2>
<ul>
<li><code>CoypuBlocLogger</code> is a <code>SignalLogger</code> whose <code>nextPut:</code> forwards to the view.</li>
<li><code>CoypuLogElement</code> wraps a Toplo <code>ToListElement</code> (virtualized, only visible rows are built).</li>
<li>UI updates go through <code>enqueueTask:</code>, since events can arrive from non-UI processes.</li>
<li>Entries are capped (<code>maxEntries</code>, default 5000).</li>
<li>Loggers are stopped when the space closes.</li>
<li>Toplo list API (<code>nodeBuilder:</code>, <code>dataAccessor</code>) has changed across versions; check against the loaded Toplo.</li>
</ul>
<h2>Testing</h2>
<ul>
<li>Phausto tests: tag <code>Tests</code>, package <code>Phausto</code>.</li>
<li>Tests touching CoypuIDE classes live in <code>CoypuIDE</code>, so Phausto stays loadable alone.</li>
<li>Test view content through <code>basicAddEntry:</code> and <code>parametersElement</code>; <code>enqueueTask:</code> only runs in a live space.</li>
</ul>
<h2>Next</h2>
<ul>
<li>Filter field (<code>ToTextField</code>) above the log: by signal class or text.</li>
<li>Migrate remaining <code>Transcript</code> calls in Phausto to <code>PhaustoEvent emit:</code>.</li>
</ul></body></html>