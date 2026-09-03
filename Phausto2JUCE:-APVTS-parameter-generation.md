<html><head></head><body><h1>phausto2juce: APVTS parameter generation</h1>
<p>How Phausto turns a Faust DSP into a JUCE plugin with automatable parameters,
and why the generator emits a data table rather than C++ statements.</p>
<p><strong>Status:</strong> design settled, implementation in progress. See §8 for what is not
done yet.</p>
<hr>
<h2>1. What this is</h2>
<p>This is <strong>code generation from a metadata model</strong>. That phrase is worth
unpacking, because it names both what the pipeline does and what it deliberately
does not do.</p>
<p>Phausto does not translate the DSP. Faust does that. <code>faust -a faustMinimalInlined.h</code> takes a Faust program and emits C++ implementing the same
signal processing. That step is transpilation, and Phausto is not part of it.
DSP semantics never pass through Phausto's export code.</p>
<p>What Phausto consumes is one step removed: the <em>description</em> the Faust compiler
emits <strong>about</strong> the program. <code>getJSON()</code> returns a structured account of the
DSP's control surface: every slider and button, with its type, name, path and
range. That description is the <strong>model</strong>. Its shape, meaning what fields a
control has and what invariants hold between them, is the <strong>metamodel</strong>. Phausto
reads the model and generates the scaffolding that binds it to JUCE's
conventions: the parameter layout, the value-push loop, the editor widgets.</p>
<p>That places this pipeline in the same family as protobuf's <code>protoc</code> emitting
language stubs from a <code>.proto</code>, or SWIG generating FFI shims from a header.
Authoritative description in, framework-adapting boilerplate out. The
common name for the family is <strong>binding generation</strong>.</p>
<h3>Table-driven</h3>
<p>Phausto emits <strong>data, not statements</strong>: one descriptor row per parameter, in a
single C++ table. Everything downstream (the parameter layout, the value-push
loop, the editor) iterates that table. Nothing is generated per parameter beyond
its row.</p>
<p>§5 covers why.</p>
<hr>
<h2>2. The goal</h2>
<p><code>myDsp export2JuceAPVTSWithName: 'MyPlugin' type: 'Effect'</code> should produce a
CMake project that builds a VST3/AU in which every Faust <code>hslider</code>, <code>nentry</code>,
<code>button</code> and <code>checkbox</code> is a host-automatable parameter, saved and restored with
the session, with a working editor, and no hand-editing of the generated files.</p>
<hr>
<h2>3. What is generated and what is not</h2>
<p>This is the first thing to understand about the pipeline, because getting it
wrong loses work.</p>

File | Generated | By
-- | -- | --
Source/FaustEffect.h | every export | the Faust compiler (faust -a faustMinimalInlined.h)
Source/PhaustoParams.h | every export | Phausto
Source/PluginProcessor.{h,cpp} | every export | Phausto
Source/PluginEditor.{h,cpp} | every export | Phausto
CMakeLists.txt, .jucer | every export | Phausto


<p>Every emitter has a <code>…From: aJsonString</code> variant. That seam exists so the tests
run headless with no audio device, no initialized DSP and no FFI. The no-argument
versions are one-line wrappers that pass <code>self getJSON</code>:</p>
<pre><code class="language-smalltalk">DSP &gt;&gt; apvtsControlsFrom: aJsonString

	| controls |
	controls := OrderedCollection new.
	self apvtsCollectInto: controls from: ((STONJSON fromString: aJsonString) at: #ui).
	^ controls

DSP &gt;&gt; apvtsControls

	^ self apvtsControlsFrom: self getJSON
</code></pre>
<p><code>apvtsParameterControlsFrom:</code> is where the three rules from §7 are enforced, and
it is worth reading in full:</p>
<pre><code class="language-smalltalk">DSP &gt;&gt; apvtsParameterControlsFrom: aJsonString
	"Leaf controls that become RangedAudioParameters. Bargraphs are outputs and
	 soundfiles are not controls, so both are rejected. Sorted by address so the
	 emitted table is byte-stable across runs. Signals on duplicate shortnames:
	 APVTS keeps only the first, and every later lookup would silently miss."

	| kept names |
	kept := (self apvtsControlsFrom: aJsonString) reject: [ :c |
		        #( 'hbargraph' 'vbargraph' 'soundfile' ) includes:
			        (c at: #type ifAbsent: [ '' ]) ].
	kept := (kept asSortedCollection: [ :a :b | (a at: #address) &lt;= (b at: #address) ])
		        asArray.
	names := (kept collect: [ :c | c at: #shortname ]) asSet.
	names size = kept size ifFalse: [
		self error: 'Duplicate APVTS shortnames in ' , self name
			, ': the descriptor table would contain unreachable ids' ].
	^ kept
</code></pre>
<p>Three things it enforces, each guarding a failure that is otherwise silent.
Bargraphs are outputs, so writing to one via <code>setParamValue</code> is meaningless;
soundfiles carry no <code>shortname</code> or range and would fail on emission. Sorting by
address makes two exports of the same DSP byte-identical, so diffs show real
changes. And Faust derives <code>shortname</code> from the label, so <code>/fx/lfo/freq</code> and
<code>/fx/osc/freq</code> can both flatten to <code>freq</code>: the APVTS keeps the first and every
later lookup misses. Better to fail at generation than to ship a plugin with a
dead knob.</p>
<p>Emission is one row at a time. Note the <code>ifAbsent:</code> defaults, which are what
keep buttons from blowing up (§7, gotcha 1):</p>
<pre><code class="language-smalltalk">DSP &gt;&gt; apvtsDescriptorRowFor: aControl
	"One Descriptor row. Field order must match the struct in asPhaustoParamsHeader."

	| toggle |
	toggle := #( 'button' 'checkbox' ) includes: (aControl at: #type).
	^ String streamContents: [ :s |
		s nextPutAll: '        { "'; nextPutAll: (aControl at: #shortname);
		  nextPutAll: '", "'; nextPutAll: (aControl at: #address);
		  nextPutAll: '", "'; nextPutAll: (aControl at: #label);
		  nextPutAll: '", ';
		  nextPutAll: (self cppFloatAt: #min in: aControl default: 0); nextPutAll: ', ';
		  nextPutAll: (self cppFloatAt: #max in: aControl default: 1); nextPutAll: ', ';
		  nextPutAll: (self cppFloatAt: #init in: aControl default: 0); nextPutAll: ', ';
		  nextPutAll: (self cppFloatAt: #step in: aControl default: 0.01); nextPutAll: ', ';
		  nextPutAll: (toggle ifTrue: [ 'true' ] ifFalse: [ 'false' ]);
		  nextPutAll: ' },' ]

DSP &gt;&gt; cppFloatAt: aKey in: aControl default: aNumber
	"Faust JSON omits min/max/init/step on buttons and checkboxes."

	^ self cppFloat: (aControl at: aKey ifAbsent: [ aNumber ])
</code></pre>
<hr>
<h2>7. Gotchas</h2>
<ol>
<li>
<p><strong>Buttons and checkboxes carry no range keys.</strong> Faust's JSON omits
<code>min</code>/<code>max</code>/<code>init</code>/<code>step</code> for them entirely. Read every numeric field with
<code>ifAbsent:</code> or the emitter blows up on the first toggle.</p>
</li>
<li>
<p><strong>A wrong <code>id</code> and a wrong <code>faustPath</code> produce the same symptom.</strong> The knob
moves and controls nothing. A bad <code>id</code> means <code>getRawParameterValue</code> returns
<code>nullptr</code>; a bad <code>faustPath</code> means <code>setParamValue</code> is a no-op. Neither logs.
Both need a C++ test (§9); no amount of Pharo-side testing sees them.</p>
</li>
<li>
<p><strong>Labels are free text and go into a C++ string literal.</strong> A label containing
<code>"</code> or <code>\</code> breaks the header. Escape at the boundary; this is the same class
of hazard as SQL injection.</p>
</li>
<li>
<p><strong>A DSP with no controls emits <code>Descriptor table[] = {}</code>.</strong> Zero-length
arrays are a GCC extension and ill-formed in standard C++. Guard in the
emitter.</p>
</li>
<li>
<p><strong>The <code>#include</code> and the Faust output filename must agree.</strong>
<code>PluginProcessor.h</code> includes <code>Faust&lt;PluginType&gt;.h</code>; <code>LibFaust</code> writes
<code>Source/Faust&lt;type&gt;.h</code> from the <code>type:</code> argument. Pass the plugin type
through. Hardcoding <code>'Effect'</code> breaks every non-Effect export with a missing
header.</p>
</li>
<li>
<p><strong>Polyphonic DSPs have a different tree shape.</strong> <code>isMIDI</code> wraps controls in a
<code>Voices</code> group, and the wrapper's own <code>freq</code>/<code>gain</code>/<code>gate</code> are voice-allocator
inputs, not automatable parameters. The recursive collector picks them up
indiscriminately. Unresolved; see below.</p>
</li>
</ol>
<hr>
<h2>8. Open</h2>
<ul>
<li><strong>PolySynth tree shape</strong> (gotcha 6). Needs deciding before <code>'PolySynth'</code>
exports are usable.</li>
<li><strong>MIDI metadata.</strong> Faust's <code>[midi:ctrl 7]</code> declarations are visible in the
JSON but currently ignored by the generator. They could drive
<code>AudioProcessorParameter</code> MIDI-learn mapping.</li>
<li><strong>Bela as a second backend off the same table.</strong> The real test of whether
<code>Descriptor</code> is a metamodel or just a JUCE-shaped struct: if two backends can
share it, the abstraction is real.</li>
<li><strong><code>MapUI::getParamIndex</code> signature varies</strong> between Faust versions
(<code>const char*</code> vs <code>const std::string&amp;</code>). The <code>faustHasPath</code> test hook may need
a cast.</li>
</ul>
<hr>
<h2>9. Testing</h2>
<p>Two layers, because the interesting failures live in different places.</p>
<p><strong>Pharo</strong> (<code>PhJuceAPVTSExportTest</code>) runs headless against JSON string
fixtures. Covers: the recursive walk reaching nested groups; bargraph and
soundfile rejection; duplicate-shortname signalling; toggle rows surviving
absent range keys; label escaping; byte-stability across runs; and that the
generated <code>.cpp</code> no longer interpolates per-parameter statements. One
integration test with a live DSP asserts all six source files land on disk.</p>
<p><strong>C++.</strong> A test target in the generated project. Two cases carry the weight:</p>
<pre><code class="language-cpp">for (auto&amp; d : PhaustoParams::table)
    REQUIRE (p.apvts.getRawParameterValue (d.id) != nullptr);   // id end

for (auto&amp; d : PhaustoParams::table)
    REQUIRE (p.faustHasPath (d.faustPath));                     // faust end
</code></pre>
<p>These are gotcha 2 made visible. Nothing on the Pharo side can catch them,
because both strings look perfectly well-formed in the generated header.</p>
<p>Instantiate the C++ tests for both <code>'Effect'</code> and <code>'MonoSynth'</code>. The second
catches plugin-type hardcoding that the first cannot.</p>
<hr>
<h2>10. Further reading</h2>
<p>The pattern here has a literature, mostly under names that don't obviously
match. Useful entry points:</p>
<ul>
<li><strong>LLVM TableGen.</strong> The canonical industrial system with this exact shape:
declarative records, multiple backends iterating one table.</li>
<li><strong>Fowler, <em>Domain-Specific Languages</em></strong> (2010), code generation chapters. The
active/passive generator distinction (§3 above) comes from here.</li>
<li><strong>Vlissides, "Generation Gap"</strong> (C++ Report, 1996). How to separate generated
from hand-written code so regeneration is safe.</li>
<li><strong>Faust's own <code>architecture/</code> directory.</strong> You already live inside a
code-generation system; reading it as one is the highest-value hour available.</li>
</ul></body></html>