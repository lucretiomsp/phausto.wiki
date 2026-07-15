<html><head></head><body><h1>Phausto — Key Things to Remember</h1>
<p>Phausto = Pharo Smalltalk bindings to <strong>Faust</strong> (Functional Audio Stream). One package (<code>Package { #name : 'Phausto' }</code>), ~300 classes in Tonel format (<code>.class.st</code>, <code>.extension.st</code>, <code>.trait.st</code>). It lets you build Faust DSP graphs as Smalltalk objects, compile them at runtime via libfaust, and play them through a dynamic audio engine.</p>
<h2>1. Architecture — the layer cake</h2>
<pre><code>UnitGenerator (Smalltalk objects, hold Faust code strings)
      │ asBox
      ▼
PhBox (FFIOpaqueObject → pointer into libfaust Box API)
      │ asDsp / asDspWithName: / asDspMIDI
      ▼
DSP (FFIOpaqueObject → compiled, runnable audio object)
      │ init → start → stop → destroy
      ▼
PhaustoDynamicEngine (FFILibrary → libdynamic-engine, audio I/O)
</code></pre>
<ul>
<li><strong>FFI libraries</strong> (3): <code>BoxAPI</code> (→ <code>libfaust.2.dylib</code> / <code>.so</code> / <code>.dll</code>, Box construction: <code>CboxAdd</code>, <code>CboxSeq</code>, <code>CboxPar</code>, <code>CboxRec</code>, <code>CboxHSlider</code>, <code>CDSPToBoxes</code>, <code>createLibContext</code>/<code>destroyLibContext</code>…), <code>PhaustoDynamicEngine</code> (→ <code>libdynamic-engine.*</code>: <code>createDspFromBoxes</code>, <code>initDsp</code>, <code>startDsp</code>, <code>setParamValueDsp</code>, <code>getBuffer</code>, <code>getLastError</code>…), <code>LibFaust</code> (aux exports, Bela C++ generation, and <code>ensurePathInDLLSearch</code> on Windows).</li>
<li>Native libs live in a <strong><code>librariesBundle/</code> folder next to the Pharo image</strong> (Faust libs at <code>librariesBundle/faustLibs</code>, passed as <code>-I</code> include arg). "BE SURE YOU HAVE COPIED THE LIBRARIESBUNDLE FOLDER CLOSE TO YOUR PHARO IMAGE."</li>
<li>Windows: <code>LibFaust ensurePathInDLLSearch</code> prepends <code>librariesBundle</code> to <code>PATH</code> before loading DLLs.</li>
</ul>
<h3>Full audio chain &amp; design rationale (IWST2024 + IFC-24 papers)</h3>
<pre><code>Phausto objects ──string or Box──► Dynamic Engine (libfaust embedded) ──samples──► PortAudio ──► platform audio driver ──► DAC
</code></pre>
<ul>
<li>The DSP is "a Faust program that computes floats between <strong>−1.0 and 1.0</strong>", filling PortAudio stream buffers via callback. PortAudio (Bencina &amp; Burk) keeps it cross-platform; <strong>total deps &lt; 10 MB</strong> including all Faust libraries.</li>
<li>The dynamic engine is <strong>Stéphane Letz's <code>faust-dynamic-engine.h</code></strong> architecture. libfaust can use an LLVM backend or interpreter backend; Phausto packages the <strong>interpreter backend + a basic WaveReader</strong> for audio files (Faust Imperative Representation → bytecode on a stack VM): slower than LLVM native code but <strong>zero external dependencies</strong> — a deliberate choice for the target audience. All of <code>faust-dynamic-engine.h</code> is bound via Pharo <strong>uFFI</strong>; headers involved: <code>faust-dynamic-engine.h</code>, <code>libfaust-c.h</code>, <code>libfaust-box-c.h</code>.</li>
<li>The Box API is a public entry point into the <strong>Semantic Phase</strong> of Faust's compilation chain (Faust code → list of signals in Normal Form → Code Generation Phase → C++/LLVM IR/WASM). Faust has exactly <strong>five binary composition operations: Recursive, Parallel, Sequential, Split, Merge</strong> — the whole Phausto operator algebra maps onto these. <strong>45 Box-API functions</strong> bound as of IFC-24 (five composition ops, most C-equivalent primitives, Wire, Cut, all UI primitives); ≈25% of stdfaust.lib ported as classes.</li>
<li>On creation failure both createDsp paths return a <strong>null pointer</strong>; <code>const char* getLastError()</code> retrieves the compiler error.</li>
<li>Reference C signatures:
<pre><code class="language-c">dsp* createDsp(const char* name_app, const char* dsp_content, int argc,               const char* argv[], const char* target, int opt_level);dsp* createDspFromBoxes(const char* name_app, Box box, int argc,               const char* argv[], const char* target, int opt_level);bool initDsp(dsp*, RendererType renderer, int sr, int bsize);  // e.g. initDsp(d, 0, 44100, 512)bool startDsp(dsp*);FAUSTFLOAT getParamValueDsp(dsp*, int p);  /  setParamValueDsp(dsp*, int p, FAUSTFLOAT val);Box CDSPToBoxes(name, code, argc, argv, int* inputs, int* outputs, char* error_msg);
</code></pre></li>
<li><strong>UGen concept lineage</strong>: ChucK ← MUSIC-N (Max Mathews &amp; Joan Miller, Music III, 1960). Faust itself has no UGen hierarchy (it's functional); Phausto adds the OO hierarchy on top — deliberately spread across ~200+ subclasses rather than bloating one class, mirroring how Faust organizes functions into library environments. In ChucK (and Phausto) there's <strong>no audio-rate vs control-rate distinction</strong>. The <code>=&gt;</code> operator is a ChucK tribute; <strong>ToolKit</strong> honors Cook &amp; Scavone's STK; <strong>TurboPhausto</strong> is modeled on SuperCollider's <strong>SuperDirt</strong>.</li>
<li><strong>Porting recipe</strong> (how every stdlib UGen was made): take the Faust definition (e.g. <code>pm.djembe(freq, strikePosition, strikeSharpness, gain, trigger) : _</code>), make each argument an instVar with an empirically-chosen default — <strong>initialized to an hslider or button primitive whenever the arg isn't a constant/function</strong>, so every param is both settable and UI-ready; <code>asBox</code> = params in parallel <code>connectTo:</code> the intermediate box (LFO variant: <code>finalBox * amount + offset</code>). ToolKit classes (no stdlib counterpart, e.g. DelayMonoFB, SamplePlayer, PhIncrementer) instead <strong>splice instVars as strings into custom Faust code</strong>.</li>
<li>Parameter naming contract: UI labels = <strong>class name prefix + capitalized param</strong> unless relabeled (<code>PulseOscFreq</code>, <code>PulseOscDuty</code>, <code>DjembeGate</code>…) — this is what you pass to <code>setValue:parameter:</code> / <code>openSliderFor:</code> / <code>trig:</code>.</li>
<li>Three target audiences: Pharo devs adding sound to apps, artists with little programming background, students exporting plugins via <strong>Cmajor</strong> (Faust2CMajor → VST/AU/AAX). Pharo chosen for its 7-reserved-word "pidgin" syntax + live IDE; works on latest Pharo, backward compatible to Pharo 10. (Phausto took 3rd place, ESUG 2024 Innovation Technology Awards.)</li>
</ul>
<h2>2. UnitGenerator — the heart</h2>
<ul>
<li>Superclass of nearly everything audible; uses the <strong><code>ParamsSetter</code> trait</strong>; instVars: <code>importStatement</code>, <code>processExpression</code>, <code>code</code>, <code>uLevel</code>, <code>label</code>, <code>attachedDSP</code>, <code>numberOfInputs/Outputs</code>, <code>controlParameters</code>.</li>
<li>Every UGen is just two strings: <code>importStatement</code> (default <code>import("stdfaust.lib");</code>) + <code>processExpression</code> (default <code>process = 0;</code>). <code>code</code> = concatenation. <code>checkProcessExpression</code> errors if it doesn't end with <code>;</code>.</li>
<li>Subclasses override <code>initialize</code> to set <code>processExpression</code> (e.g. <code>SineOsc</code> → <code>'process = os.osc;'</code>) and override <strong><code>asBox</code></strong> to wire parameter boxes into the process inputs, canonical pattern:
<pre><code class="language-smalltalk">asBox    | intermediateBox finalBox |    intermediateBox := super asBox.        "compiles code string to Box"    finalBox := self p1 asBox , self p2 asBox , self gate asBox                  connectTo: intermediateBox.   "params in parallel : process"    ^ finalBox * self uLevel
</code></pre></li>
<li><strong>Instance counting</strong>: class-side <code>instancesInDSPContext</code> counter; first instance gets label = class name, later ones get <code>ClassName2</code>, <code>ClassName3</code>… (<code>counterSuffix</code>). Counters reset on image startup and <strong>after every <code>asDsp</code></strong> (<code>UnitGenerator resetSelfAndAllSubClasses</code>). This is why parameter names like <code>SineOsc2Freq</code> appear.</li>
<li>Every UGen has a <strong><code>uLevel</code></strong> (PhHSlider 0–1, init 0.5, label <code>&lt;label&gt;uLevel</code>) acting as output gain.</li>
<li><code>label:</code> renames the UGen <strong>and</strong> relabels all its UI parameters (<code>aString , paramName capitalized</code>).</li>
<li><code>uiParameters</code> = reflective dictionary of all instVars that are <code>UIPrimitive</code>s.</li>
<li><code>mono</code> (merge into one Wire), <code>stereo</code> (split to Wire,Wire) — <strong><code>stereo</code> before <code>asDsp</code> is the standard idiom</strong> for output.</li>
</ul>
<h2>3. Operators / composition algebra</h2>
<p>On UGens, UIPrimitives and PhBoxes (all converge on <code>asBox</code>):</p>

Smalltalk | Faust | Meaning
-- | -- | --
a , b | A , B | parallel (PhZeroList / boxPar)
connectTo: | A : B | sequential — outputs(A)=inputs(B)
a => b | — | "ChucK operator": patch a into b, i.e. b patchedWith: a
splitTo: | A <: B | split
mergeWith: | A :> B | merge
~ (on PhBox) | A ~ B | recursive/feedback composition
+ - * / % | + - * / rem | arithmetic (PhAdder, PhSubtractor, PhMultiplicator, PhDivider)
< <= > >= etc. | comparisons | via boxLT/LE/GT/GE/EQ/NE


<ul>
<li>Arithmetic on UGens builds <code>PhBinaryOperation</code> nodes (<code>inputL</code>,<code>inputR</code>, default 1) whose <code>asBox</code> = <code>inputL , inputR connectTo: 'process = +;'</code>-style box.</li>
<li><strong><code>=&gt;</code> semantics come from double dispatch on <code>patchedWith:</code></strong> — its meaning depends on the receiver of <code>patchedWith:</code>: with an <strong>envelope</strong> it performs signal <strong>multiplication</strong>; with a <strong>filter/reverb/delay</strong> it performs sequential <strong>connection into its input(s)</strong> (e.g. <code>DelayMonoFB&gt;&gt;patchedWith:</code> sets <code>input</code> and rebuilds the internal graph). Idiomatic chain: <code>SawOsc new =&gt; ADSREnv new =&gt; ResonLp new =&gt; SatRev new</code>. Default <code>PhBox&gt;&gt;patchedWith:</code> raises "You cannot connect X with Y"; Cut reverses (<code>aBox connectTo: self</code>).</li>
<li><code>Wire</code> = Faust <code>_</code> (identity), <code>Cut</code> = Faust <code>!</code> (terminate signal). Used for mono/stereo plumbing and channel discarding (see TpSampler: <code>Cut, Cut, Cut, Wire</code> to keep only the audio channel of a soundfile block).</li>
<li>Math on boxes: <code>sin cos aTan abs floor ceil round exp log log10 sqrt min: max: fMod: pow</code>; conversion helpers via inline Faust strings: <code>midikey2hz</code> (<code>ba.midikey2hz</code>), <code>db2linear</code>, <code>linear2db</code>, <code>smoo</code> (<code>si.smoo</code> ≈ 7 Hz one-pole smoothing — use on control signals/sliders).</li>
</ul>
<h2>4. Parameters — ParamsSetter trait (the clever/magic part)</h2>
<ul>
<li><code>ParamsSetter</code> is a giant trait (~150 methods: <code>freq:</code>, <code>gate:</code>, <code>cutoff:</code>, <code>attack:</code>, <code>decay:</code>, <code>trigger:</code>, <code>drive:</code>, <code>dryWet:</code>, …) all with the same body: <code>self paramSetter value: arg</code>.</li>
<li><code>paramSetter</code> uses <strong><code>thisContext sender method selector allButLast</code></strong> to get the param name (drops the <code>:</code>), then <code>value asParam: paramName forUGen: self</code>.</li>
<li><code>asParam:forUGen:</code> is <strong>triple-dispatched by argument type</strong>:
<ul>
<li><strong>Number</strong> → keeps the existing UIPrimitive, sets its <code>init:</code> value.</li>
<li><strong>Symbol/String</strong> (ByteSymbol) → <strong>relabels</strong> the UI element (this is how TurboPhausto assigns names like <code>#djembeTrigger</code>).</li>
<li><strong>PhBox / UnitGenerator / UIPrimitive</strong> → <strong>replaces</strong> the instVar entirely (parameter modulation, e.g. <code>PulseOsc new duty: LFOTriPos new</code>).</li>
<li><strong>Array</strong> <code>#(init min max step)</code> (4 elems) → reconfigures slider range; 5 elems = <code>#(label init min max step)</code> new slider.</li>
</ul>
</li>
<li>So <code>osc freq: 220</code>, <code>osc freq: #myFreq</code>, <code>osc freq: lfo</code> all work — number = set value, symbol = rename param, object = patch modulation source.</li>
</ul>
<h2>5. UI primitives</h2>
<ul>
<li><code>UIPrimitive</code> superclass (label, init, min, max, step, widgetType); subclasses: <code>PhHSlider</code>, <code>PhVSlider</code>, <code>PhButton</code> (gate 1/0), <code>PhCheckbox</code>, <code>PhNumEntry</code>, <code>PhHBarGraph</code>/<code>PhVBarGraph</code>. They are <strong>signal generators</strong> in Faust; map to <code>CboxHSlider</code>, <code>CboxButton</code>, etc.</li>
<li>Oscillators default: <code>freq</code> = PhHSlider label <code>&lt;label&gt;Freq</code>, init <strong>440</strong>, min 20, max 4086, step 1.</li>
<li><code>asControlParameterOfWidgetType:description:</code> → <code>PhControlParameter</code> (metadata for higher-level UIs / CmajorView).</li>
<li>Sugar: <code>'name' asPhFader</code>, <code>#name asPhButton</code>.</li>
</ul>
<h2>6. libContext lifecycle — critical gotcha</h2>
<ul>
<li>All Box construction must happen inside a <strong>libfaust context</strong>: <code>BoxAPI uniqueInstance createLibContext</code> (guarded by class-side boolean <code>PhBox libContext</code>).</li>
<li><code>createLibContext</code> is called defensively everywhere (PhBox initialize, asBox, Number asBox…).</li>
<li><strong><code>asDspWithName:</code> destroys the libContext at the end</strong> — so all live Boxes become stale after a DSP is created. Boxes cannot be reused across DSP compilations; recreate UGens fresh per DSP. Errors: 'Invalid Box - please (re)create one', 'LibContext does not exist'.</li>
<li>After DSP creation it also resets all UGen instance counters and calls <code>removePlaygroundBindings</code> (informs '! All Unit Generators have been removed from this Playground bindings !').</li>
</ul>
<h2>7. DSP lifecycle &amp; API</h2>
<pre><code class="language-smalltalk">dsp := (SineOsc new * 0.3) stereo asDsp.   "or DSP create: aFaustString"
dsp init.      "compiles/inits: renderer type, sr 44100, platform buffer size"
dsp start.
dsp stop.
dsp destroy.
</code></pre>
<ul>
<li><code>DSP create: faustCode</code> / <code>create:withName:</code> compile a raw Faust string directly (bypasses boxes). Default name <code>'MyApp'</code>.</li>
<li><strong>Only one playing DSP is tracked</strong>: <code>PhaustoDynamicEngine dspPlaying:</code> — <code>dsp play</code> inits+starts if none active, else stops+destroys the active one. Buffer size: Mac 128, Win/Linux 512; SR fixed 44100.</li>
<li>MIDI variant: <code>asDspMIDI</code> / <code>asDspMIDIWithName:</code> (passes <code>isMIDI: 1</code> int flag — bools don't work over FFI there).</li>
<li><strong>Parameter control</strong> (params identified by string name, addresses like <code>/MyApp/...</code>):
<ul>
<li><code>setValue: aFloat parameter: 'name'</code> (or <code>parameterIndex:</code>)</li>
<li><code>getParamValue:</code>, <code>getParamIndex:</code>, <code>getParamMin:/Max:</code>, <code>allParameters</code>, <code>parameters</code> (name→index dict), <code>traceAllParams</code></li>
<li><code>trig: 'name'</code> — sets param to 1, waits <strong>10 ms</strong>, back to 0, forked at priority 70 (for gates/percussion). <code>trig:for:</code> = custom duration.</li>
<li><code>playNote: midiNN prefix: 'synthName' dur: d</code> → sets <code>&lt;prefix&gt;Freq</code> (via <code>midiNNToFreq</code>, A4=440, <code>440*2^((n-69)/12)</code>) + <code>trig: &lt;prefix&gt;Trigger for: d</code>. Simulates pressing a MIDI key. ⚠️ <strong>Drift</strong>: the IWST2024 paper documents the convention as <code>&lt;prefix&gt;Note</code> + <code>&lt;prefix&gt;Gate</code> (and <code>keyBoardFor:</code> still checks for Gate/Note), but the current <code>playNote:</code> code targets <code>&lt;prefix&gt;Freq</code> + <code>&lt;prefix&gt;Trigger</code> — when wiring a synth for <code>playNote:</code>, name params <code>Freq</code>/<code>Trigger</code>; for <code>keyBoardFor:</code>, name them <code>Note</code>/<code>Gate</code>.</li>
<li><code>sweepToValue:parameter:in:</code> — timed parameter glide.</li>
</ul>
</li>
<li>Runtime introspection via <code>getJSON</code> (STONJSON) → <code>getUIItems</code>, <code>soundfiles</code>.</li>
<li>Instant widgets: <code>dsp sliderFor: 'param'</code> / <code>buttonFor:</code> / <code>openSliderFor:</code> / <code>keyBoardFor: aSynthName</code> (needs <code>&lt;name&gt;Gate</code> + <code>&lt;name&gt;Note</code> params).</li>
<li><code>playFor: aDuration</code> forks start/wait/stop.</li>
</ul>
<h2>8. Export targets (DSP is also a code generator)</h2>
<ul>
<li><strong>JUCE C++</strong>: <code>export2JuceWithName:type:</code> and APVTS variants (<code>createCppAPVTSFilesNamed:for:</code>, <code>createJucerFileNamed:for:</code> …) — plugin types 'Effect', 'MonoSynth', 'PolySynth'.</li>
<li><strong>Cmajor patches</strong>: <code>createCmajorPatchNamed:</code>, <code>createCmajorFXPatchNamed:</code>, <code>createCmajorMIDIPatchNamed:</code> → writes <code>~/Documents/cmajorPatches/&lt;name&gt;/&lt;name&gt;.cmajorpatch</code>; <code>CmajorView</code>/<code>CmajorKnob</code>/<code>CmajorFader</code> generate web UI HTML.</li>
<li><strong>Bela</strong>: <code>createBelaCppFileNamed:</code> via LibFaust.</li>
<li>Faust source files: <code>createFaustHeaderFileNamed:</code>, <code>createFaustSynthFileNamed:</code>, etc.</li>
</ul>
<h2>9. The UGen zoo (naming conventions)</h2>
<ul>
<li><strong><code>Ph…</code> prefix</strong> = mostly thin wrappers of Faust stdlib functions (basics, math, routing, compressors <code>PhCompressor*</code>, <code>PhLimiter*</code>, physical-model elements <code>pm.*</code>, counters, UI, conversions <code>PhMidiKey2Hz</code>, <code>PhSamp2Sec</code>, <code>PhTau2Pole</code>…).</li>
<li><strong>No prefix</strong> = higher-level instruments/effects: Oscillators (<code>SineOsc TriOsc SawOsc SquareOsc PulseOsc</code>, Casio <code>CZ*</code> family, <code>Dx7Op/Dx7Algo/Dx7Env</code> FM), Envelopes (<code>AREnv ASREnv ADSRExpEnv AHDSR*</code> — params like <code>attack: release: trigger:</code>), Noise (<code>Noise PinkNoise ColoredNoise SparseNoise</code>), Filters (<code>Lowpass HighPass MoogLadder MoogVcf DiodeLadder Korg35LPF/HPF Oberheim* ButterworthLPHP ResonatorFilter</code>), Reverbs (<code>FreeverbMono DattorroRev GreyHole JpVerb ZitaRev* SpringReverb SatRev</code>), Effects (<code>DelayMonoFB PhEcho FlangerMono AutoWah CryBaby Wavefold CubicNl PhBitCrusher Exciter</code>), Physical models (<code>Guitar ElecGuitar PhNylonGuitar Djembe Marimba Kick Hat Clap FluteModel PhClarinetModel ViolinModel EnglishBell/FrenchBell/…</code>, <code>PhKarplusStrong</code>, bi-directional <code>PhChain</code>/<code>PhStringSegment</code>/<code>PhTerminations</code> from <code>pm.chain</code> — blocks need 3 ins/3 outs), <code>*MIDI</code> classes (BrassMIDI, ClarinetMIDI…) = MIDI-ready instrument wrappers.</li>
<li><code>_Demo</code> classes = runnable demo snippets; <code>*Test</code> classes = SUnit tests.</li>
<li><strong><code>PhChain</code> gotcha</strong>: Faust structural parameters must be compile-time constants → it builds the process expression by <strong>string concatenation</strong> of printed sub-boxes (<code>betweenParenthesis</code>), not box composition.</li>
<li><code>LFOForModulation</code>, <code>LFOTriPos/SawPos/SquarePos/RandomPos</code> = positive-range LFOs with <code>offset:</code>/<code>amount:</code> — ideal modulators for params.</li>
</ul>
<h2>10. Live-coding layer (TurboPhausto / Coypu)</h2>
<ul>
<li><code>PhaustoEngine</code> (abstract) — subclasses <strong><code>TurboPhausto</code></strong> (full: samplers from <code>~/Documents/TurboSamples</code> folder + synths djembe/marimba/guitar/acid/hoover/chordy… + LPF/HPF + reverb rack), <strong><code>EcoPhausto</code></strong> (light, no fx), <strong><code>MooPhausto</code></strong> (MOOFLOD visualization), <code>CustomPhausto</code>.</li>
<li><code>TurboPhausto start</code> → loads samplers/synths/filters/effects, builds <code>rack := allInstruments asSumOfUGen =&gt; lpf =&gt; hpf =&gt; reverb</code>, <code>rack stereo asDsp</code>, forked init/start, binds to Coypu <code>Performance uniqueInstance</code>.</li>
<li><strong>Core TurboPhausto roster (per IFC-24)</strong>: <code>TpSampler</code> (mono multisample player, max 256 files/folder), <code>Fm2Op</code> (2-op FM mono synth), <code>PsgPlus</code> (chirpy synth inspired by the Sega Master System PSG), <code>Chordy</code> (pseudo-polyphonic VA synth, chord selected via <code>mode:</code>), <code>DelayMonoFB</code>, <code>GreyHoleDW</code> (mono GreyHole with dry/wet). All Tp synths ship with AR/ADSR envelopes; all effects have dry/wet. Coypu session shape: <code>dsp := (TpSampler new + PsgPlus new + Fm2Op new) stereo asDsp</code> → <code>p := PerformanceRecorder uniqueInstance; performer: PerformerPhaust new; freq: 143 bpm; activeDSP: dsp</code> → <code>16 downbeats index: '1' to: #TpSample</code> → <code>p playFor: 32 bars</code>.</li>
<li>Usage: <code>tp := TurboPhausto new. tp bpm: 140. 16 downbeats to: #snare. tp playFor: 8 bars.</code> plus <code>mute:/solo:/trig:/loop:</code>. Requires <strong>Coypu</strong> package (Performance, rhythm DSL: <code>downbeats</code>, <code>hexBeat</code>, <code>euclidean</code>, <code>rumba</code>…).</li>
<li><code>TpSampler</code>: multi-sample folder player (<code>pathToFolder:</code>/<code>pathToFile:</code>, wav/aif/aiff, <code>index</code> selects file 0–255, pitch 261.625 Hz = normal speed via <code>PhReaderWithSpeed</code>, always mono → send <code>stereo</code>). Built on Faust <code>soundfile</code> primitive (<code>boxSoundFile:numChannels:part:readIndex:</code>; soundfile block outputs length + SR first — hence the <code>Cut,Cut,Cut,Wire</code>).</li>
<li><code>String&gt;&gt;asTpSampler</code> sugar; <code>changeParamsPrefix</code> renames params to <code>&lt;name&gt;Trigger</code>/<code>&lt;name&gt;Freq</code>.</li>
<li><code>DSPCode</code> class = library of ready Faust program strings (<code>basicKickWithADSR</code>, <code>basicHiHatFM</code>, <code>drumMachine7/8</code> — the latter need custom <code>phaustoStandard.lib</code> with <code>psynth.*</code>).</li>
</ul>
<h2>11. Pharo core extensions</h2>
<ul>
<li><code>Number&gt;&gt;asBox</code> (int→boxInt, float→boxReal), <code>asConst</code>, <code>midiNNToFreq</code>.</li>
<li><code>Array&gt;&gt;asPhList / asPhZeroList</code> (Faust pseudo-lists), <code>asParam:forUGen:</code> (range config), plus direct <code>setValue:parameter:forDsp:</code> by cached param array (index−1!).</li>
<li><code>String&gt;&gt;</code> <code>betweenParenthesis</code>, <code>surroundedByQuotes</code>, <code>afterLastSlash(OfPath)</code>, <code>isAudioFilePath</code>, <code>asChainBlockString</code> (strip up to <code>=</code> and trailing <code>;</code>), <code>asPhFader</code>.</li>
<li><strong>ByteSymbol live-control sugar</strong>: <code>#param &lt;- 8</code> (sets param on <code>DSP allInstances last</code>), <code>#param setValue: 8</code> (searches <em>all</em> non-null DSPs containing that param), <code>#name asPhHSlider</code> / <code>asPhButton</code> (0–1 slider/button box with symbol as label). ⚠️ The IWST2024 paper shows <code>#lfoFreq init: 2</code> creating a labeled PhHSlider — that method <strong>does not exist in this code</strong>; the surviving equivalents are the ones above (paper/code drift).</li>
<li><code>Dictionary</code>, <code>SequenceableCollection</code> (<code>asSumOfUGen</code>), <code>ExternalAddress arrayOfStringsFrom:</code> / <code>freeArrayOfStrings</code> (argv marshalling — always paired in <code>ensure:</code>), <code>DefaultExternalDropHandler</code>, <code>FileReference</code>, <code>SpRubScrolledTextMorph</code> extensions.</li>
</ul>
<h2>12. Session/startup handling</h2>
<ul>
<li><code>UnitGenerator</code>, <code>PhBox</code>, <code>RendererType</code> register <code>ClassSessionHandler</code> with <code>SessionManager</code> → on image startup: reset instance counters, <code>libContext := false</code>. Prevents stale FFI pointers after image restart.</li>
<li><code>printOn:</code> for PhBox calls <code>boxPrint</code> FFI (only if handle non-nil); DSP prints 'a Valid DSP'/'an Invalid DSP'.</li>
</ul>
<h2>13. Known warts / dragons in the code</h2>
<ul>
<li><code>PhBox&gt;&gt;ifNotNullDo:</code> is a <strong>no-op guard</strong> (<code>false ifTrue:…</code>) — never actually raises nullBoxException.</li>
<li><code>createDspMIDIFromBoxes:withName:</code> (2-arg version) starts with <code>Error new signal: 'CANE PROBLEMI'</code> — dead/trap code; the real path is the 3-arg <code>…isMIDI:</code> int version.</li>
<li><code>boxHslider:…</code> and <code>boxVslider:…</code> <strong>don't <code>^</code> return</strong> the ffiCall (works by Pharo returning… actually returns self — the value used is the ffiCall result in callers via other paths); several similar missing-caret quirks (<code>Oscillator&gt;&gt;freq</code> fine, <code>UIPrimitive&gt;&gt;init:</code> is an empty "syntactic sugar" stub — real slider classes implement it).</li>
<li>Typos everywhere: <code>BasiConvertersTest</code>, <code>UIPrimitvesTest</code>, <code>InterpolatorssTest</code>, 'semicolomn', <code>String&gt;&gt;terminatesWithSemiColon</code> compares to <code>$ </code> (space!) — broken.</li>
<li><code>DSP&gt;&gt;source:</code> is an empty setter; <code>asDspWithName:source:</code> ignores the source arg.</li>
<li>Duplicated param-setter pattern: some setters use the trait, others hand-roll <code>thisContext selector</code> inline (e.g. <code>uLevel:</code>, <code>DelayMonoFB&gt;&gt;dryWet:</code>).</li>
<li>Lots of <code>traceCr</code> debug logging left in ('INIT EXECUTED', 'create DSp WitName:').</li>
<li>MooPhausto has hardcoded <code>/Users/domenicocipriani/...</code> paths.</li>
<li><code>DSP play</code> logic inverted-looking (<code>isInitialized ifNil:</code> on the <em>active</em> dsp).</li>
<li><code>.st</code> here = <strong>Tonel Smalltalk class format</strong>, not Structured Text.</li>
<li><strong>Paper-vs-code drift</strong> (trust the code): IFC-24 states "UnitGenerator is a subclass of PhBox" — in this codebase <code>UnitGenerator</code> subclasses <strong>Object</strong> (with the ParamsSetter trait); only conversion via <code>asBox</code> links them (the PhBox class comment repeating the inheritance claim is also stale). IFC-24's LFOTriPos listing even contains <code>os.lf_squarewavepos</code> inside the <em>triangle</em> class. IWST2024's <code>#lfoFreq init: 2</code> sugar and the <code>Note</code>/<code>Gate</code> naming in <code>playNote:</code> likewise don't match current code (see §7 and §11).</li>
<li>Future work stated in papers (may or may not have landed): PortMIDI-based MIDI handler (FFI bindings in Pharo-Sound), polyphony, SVG block-diagram export, more export architectures.</li>
</ul>
<h2>14. Canonical hello-world snippets</h2>
<pre><code class="language-smalltalk">"tone"
dsp := (SineOsc new * 0.3) asDsp. dsp init. dsp start. dsp stop. dsp destroy.

"modulation: LFO into pulse width"
(PulseOsc new duty: LFOTriPos new) stereo asDsp.

"instrument + trigger pulses"
djembe := Djembe new trigger: (Pulsen new period: 0.35).
dsp := djembe stereo asDsp. dsp init; start.

"effect chaining with =&gt;"
dsp := (guitar =&gt; DelayMonoFB new =&gt; FreeverbMono new) stereo asDsp.

"raw Faust"
dsp := DSP create: 'import("stdfaust.lib"); process = os.osc(400);'.

"feedback delay core (recursive ~)"
delayWithFB := (input + (delayBox * feedback)) asBox ~ delayBox.
</code></pre>
<p><strong>Mental model in one line:</strong> UGens are Faust-code-string builders with slider objects in their instVars; <code>asBox</code> compiles strings→FFI Box pointers and wires params with <code>,</code> + <code>connectTo:</code>; <code>asDsp</code> JIT-compiles the Box into a playable DSP (killing the box context); parameters are then addressed <strong>by label string</strong> at runtime.</p></body></html>