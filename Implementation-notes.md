<html><head></head><body><h1>🎛️ Phausto — Field Notes</h1>
<blockquote>
<p><strong>Phausto</strong> = Pharo Smalltalk bindings to <strong><a href="https://faust.grame.fr/">Faust</a></strong> (Functional Audio Stream).
One package — <code>Package { #name : 'Phausto' }</code> — ~300 classes in Tonel format (<code>.class.st</code>, <code>.extension.st</code>, <code>.trait.st</code>).
Build Faust DSP graphs as Smalltalk objects → JIT-compile them at runtime via <strong>libfaust</strong> → play them through a dynamic audio engine.</p>
</blockquote>
<p><code>Pharo</code> · <code>Faust</code> · <code>uFFI</code> · <code>live coding</code> · <code>ChucK-inspired</code> · <code>~10 MB total deps</code></p>
<p><strong>🧠 Mental model in one line:</strong> <em>UGens are Faust-code-string builders with slider objects in their instVars; <code>asBox</code> compiles strings → FFI Box pointers and wires params with <code>,</code> + <code>connectTo:</code>; <code>asDsp</code> JIT-compiles the Box into a playable DSP (killing the box context); parameters are then addressed <strong>by label string</strong> at runtime.</em></p>
<hr>
<h2>📑 Contents</h2>

§ | Section | § | Section
-- | -- | -- | --
1 | Architecture | 8 | Export targets
2 | UnitGenerator | 9 | The UGen zoo
3 | Composition algebra | 10 | Live coding
4 | ParamsSetter magic | 11 | Pharo extensions
5 | UI primitives | 12 | Session handling
6 | libContext gotcha | 13 | Warts & dragons
7 | DSP lifecycle | 14 | Hello-world snippets


<blockquote>
<p>📄 <strong>Paper-vs-code drift — trust the code:</strong></p>
<ul>
<li>IFC-24 says <em>"UnitGenerator is a subclass of PhBox"</em> — in this codebase <code>UnitGenerator</code> subclasses <strong>Object</strong> (+ ParamsSetter trait); only <code>asBox</code> links them. The PhBox class comment repeating the inheritance claim is equally stale.</li>
<li>IFC-24's <code>LFOTriPos</code> listing contains <code>os.lf_squarewavepos</code> inside the <em>triangle</em> class. 🙃</li>
<li>IWST2024's <code>#lfoFreq init: 2</code> sugar and <code>Note</code>/<code>Gate</code> naming in <code>playNote:</code> don't match current code (see §7, §11).</li>
</ul>
<p>🔮 <strong>Future work from the papers</strong> (may or may not have landed): PortMIDI-based MIDI handler (FFI bindings in Pharo-Sound), polyphony, SVG block-diagram export, more export architectures.</p>
</blockquote>
<hr>
<h2>14. 🚀 Canonical snippets</h2>
<pre><code class="language-smalltalk">"🔔 tone"
dsp := (SineOsc new * 0.3) asDsp. dsp init. dsp start. dsp stop. dsp destroy.

"🌀 modulation: LFO into pulse width"
(PulseOsc new duty: LFOTriPos new) stereo asDsp.

"🥁 instrument + trigger pulses"
djembe := Djembe new trigger: (Pulsen new period: 0.35).
dsp := djembe stereo asDsp. dsp init; start.

"⛓ effect chaining with =&gt;"
dsp := (guitar =&gt; DelayMonoFB new =&gt; FreeverbMono new) stereo asDsp.

"📜 raw Faust"
dsp := DSP create: 'import("stdfaust.lib"); process = os.osc(400);'.

"🔁 feedback delay core (recursive ~)"
delayWithFB := (input + (delayBox * feedback)) asBox ~ delayBox.
</code></pre>
<hr>
<p><em>Sources: full source read of the Phausto package (600 Tonel files) · Cipriani, Palumbo, Jordan Montaño, Polito — IWST 2024 · Cipriani, Anatrini, Jordan Montaño — IFC-24, Turin · user correction on audio backends (July 2026).</em></p></body></html># 🎛️ Phausto — Field Notes

> **Phausto** = Pharo Smalltalk bindings to **[[Faust](https://faust.grame.fr/)](https://faust.grame.fr)** (Functional Audio Stream).
> One package — `Package { #name : 'Phausto' }` — ~300 classes in Tonel format (`.class.st`, `.extension.st`, `.trait.st`).
> Build Faust DSP graphs as Smalltalk objects → JIT-compile them at runtime via **libfaust** → play them through a dynamic audio engine.

`Pharo` · `Faust` · `uFFI` · `live coding` · `ChucK-inspired` · `~10 MB total deps`

**🧠 Mental model in one line:** *UGens are Faust-code-string builders with slider objects in their instVars; `asBox` compiles strings → FFI Box pointers and wires params with `,` + `connectTo:`; `asDsp` JIT-compiles the Box into a playable DSP (killing the box context); parameters are then addressed **by label string** at runtime.*

---

## 📑 Contents

| § | Section | § | Section |
|---|---|---|---|
| 1 | [[Architecture](https://claude.ai/chat/d8ac85c2-1300-450d-afb7-04c35b9606cc#1--architecture--the-layer-cake)](#1--architecture--the-layer-cake) | 8 | [[Export targets](https://claude.ai/chat/d8ac85c2-1300-450d-afb7-04c35b9606cc#8--export-targets)](#8--export-targets) |
| 2 | [[UnitGenerator](https://claude.ai/chat/d8ac85c2-1300-450d-afb7-04c35b9606cc#2--unitgenerator--the-heart)](#2--unitgenerator--the-heart) | 9 | [[The UGen zoo](https://claude.ai/chat/d8ac85c2-1300-450d-afb7-04c35b9606cc#9--the-ugen-zoo)](#9--the-ugen-zoo) |
| 3 | [[Composition algebra](https://claude.ai/chat/d8ac85c2-1300-450d-afb7-04c35b9606cc#3--operators--composition-algebra)](#3--operators--composition-algebra) | 10 | [[Live coding](https://claude.ai/chat/d8ac85c2-1300-450d-afb7-04c35b9606cc#10--live-coding-turbophausto--coypu)](#10--live-coding-turbophausto--coypu) |
| 4 | [[ParamsSetter magic](https://claude.ai/chat/d8ac85c2-1300-450d-afb7-04c35b9606cc#4--parameters--the-paramssetter-magic)](#4--parameters--the-paramssetter-magic) | 11 | [[Pharo extensions](https://claude.ai/chat/d8ac85c2-1300-450d-afb7-04c35b9606cc#11--pharo-core-extensions)](#11--pharo-core-extensions) |
| 5 | [[UI primitives](https://claude.ai/chat/d8ac85c2-1300-450d-afb7-04c35b9606cc#5--ui-primitives)](#5--ui-primitives) | 12 | [[Session handling](https://claude.ai/chat/d8ac85c2-1300-450d-afb7-04c35b9606cc#12--sessionstartup-handling)](#12--sessionstartup-handling) |
| 6 | [[libContext gotcha](https://claude.ai/chat/d8ac85c2-1300-450d-afb7-04c35b9606cc#6--libcontext-lifecycle--critical-gotcha)](#6--libcontext-lifecycle--critical-gotcha) | 13 | [[Warts & dragons](https://claude.ai/chat/d8ac85c2-1300-450d-afb7-04c35b9606cc#13--known-warts--dragons)](#13--known-warts--dragons) |
| 7 | [[DSP lifecycle](https://claude.ai/chat/d8ac85c2-1300-450d-afb7-04c35b9606cc#7--dsp-lifecycle--api)](#7--dsp-lifecycle--api) | 14 | [[Hello-world snippets](https://claude.ai/chat/d8ac85c2-1300-450d-afb7-04c35b9606cc#14--canonical-snippets)](#14--canonical-snippets) |

---

## 1. 🏗 Architecture — the layer cake

```
┌──────────────────────────────────────────────────────────┐
│  UnitGenerator     Smalltalk objects, hold Faust strings │
└──────────────┬───────────────────────────────────────────┘
               │  asBox
┌──────────────▼───────────────────────────────────────────┐
│  PhBox             FFIOpaqueObject → libfaust Box ptr    │
└──────────────┬───────────────────────────────────────────┘
               │  asDsp / asDspWithName: / asDspMIDI
┌──────────────▼───────────────────────────────────────────┐
│  DSP               compiled, runnable audio object       │
└──────────────┬───────────────────────────────────────────┘
               │  init → start → stop → destroy
┌──────────────▼───────────────────────────────────────────┐
│  PhaustoDynamicEngine   FFILibrary → libdynamic-engine   │
└──────────────────────────────────────────────────────────┘
```

**The three FFI libraries**

| Class | Binds to | Key functions |
|---|---|---|
| `BoxAPI` | `libfaust.2.dylib` / `.so` / `.dll` | `CboxAdd` `CboxSeq` `CboxPar` `CboxRec` `CboxHSlider` `CDSPToBoxes` `createLibContext` / `destroyLibContext` … |
| `PhaustoDynamicEngine` | `libdynamic-engine.*` | `createDspFromBoxes` `initDsp` `startDsp` `setParamValueDsp` `getBuffer` `getLastError` … |
| `LibFaust` | aux exports | Bela C++ generation; `ensurePathInDLLSearch` (Windows) |

> 📦 **Install invariant:** native libs live in a **`librariesBundle/` folder next to the Pharo image** (Faust libs at `librariesBundle/faustLibs`, passed as the `-I` include arg). *"BE SURE YOU HAVE COPIED THE LIBRARIESBUNDLE FOLDER CLOSE TO YOUR PHARO IMAGE."* On Windows, `LibFaust ensurePathInDLLSearch` prepends the bundle to `PATH` before loading DLLs.

### 1.1 Full audio chain & design rationale *(IWST2024 + IFC-24 papers, corrected to current code)*

```
Phausto objects ──string or Box──► Dynamic Engine (libfaust) ──samples──► platform renderer ──► audio driver ──► 🔊
```

- The DSP is *"a Faust program that computes floats between **−1.0 and 1.0**"*, filling audio stream buffers via callback. Deps stay lightweight (**~10 MB** including all Faust libraries).

> ⚠️ **Audio backend — the papers are outdated.** Both papers describe **PortAudio** as the I/O layer; current Phausto renders through **CoreAudio on macOS, PulseAudio on Linux, ASIO on Windows**.

| Platform | `DSP class>>rendererType` | Effective backend |
|---|:---:|---|
| macOS (arm64) | `3` | **CoreAudio** (direct) |
| Windows | `1` | RtAudio → **ASIO** |
| Linux / Unix | `1` | RtAudio → **PulseAudio** |
| macOS (Intel) | `0` | PortAudio *(legacy fallback)* |

Full `RendererType` enum (from `dynamic-engine.h`): `0 kPortAudio · 1 kRtAudio · 2 kJack · 3 kCoreAudio · 4 kiOS · 5 kAlsa · 6 kAndroid`. Override via `initializeDSP:withRenderer:bufferSize:` (e.g. `2` = JACK, which then imposes its own SR/buffer).

- The dynamic engine is **Stéphane Letz's `faust-dynamic-engine.h`** architecture. Phausto packages the **interpreter backend + a basic WaveReader** for audio files (Faust Imperative Representation → bytecode on a stack VM): slower than the LLVM backend but **zero external dependencies** — a deliberate choice for the target audience. All of `faust-dynamic-engine.h` is bound via Pharo **uFFI**; headers: `faust-dynamic-engine.h`, `libfaust-c.h`, `libfaust-box-c.h`.
- The Box API is a public entry point into the **Semantic Phase** of Faust's compilation chain (Faust code → signals in Normal Form → Code Generation Phase → C++/LLVM IR/WASM). Faust has exactly **five binary composition operations** — *Recursive, Parallel, Sequential, Split, Merge* — and the whole Phausto operator algebra maps onto them. **45 Box-API functions** bound as of IFC-24 (the five ops, most C-equivalent primitives, Wire, Cut, all UI primitives); ≈25% of `stdfaust.lib` ported as classes.
- On creation failure both createDsp paths return a **null pointer**; `const char* getLastError()` retrieves the compiler error.

<details>
<summary>📜 <b>Reference C signatures</b> (click to expand)</summary>

```c
dsp* createDsp(const char* name_app, const char* dsp_content, int argc,
               const char* argv[], const char* target, int opt_level);
dsp* createDspFromBoxes(const char* name_app, Box box, int argc,
               const char* argv[], const char* target, int opt_level);
bool initDsp(dsp*, RendererType renderer, int sr, int bsize);  // e.g. initDsp(d, 0, 44100, 512)
bool startDsp(dsp*);
FAUSTFLOAT getParamValueDsp(dsp*, int p);
FAUSTFLOAT setParamValueDsp(dsp*, int p, FAUSTFLOAT val);
Box  CDSPToBoxes(name, code, argc, argv, int* inputs, int* outputs, char* error_msg);
```
</details>

**Lineage & philosophy 🧬**
- UGen concept: **ChucK ← MUSIC-N** (Max Mathews & Joan Miller, Music III, 1960). Faust itself has no UGen hierarchy (it's functional); Phausto adds the OO hierarchy on top — deliberately spread across ~200+ subclasses instead of bloating one class, mirroring Faust's library environments. Like ChucK, there is **no audio-rate vs control-rate distinction**.
- Tributes: `=>` is a **ChucK** homage · **ToolKit** honors Cook & Scavone's **STK** · **TurboPhausto** is modeled on SuperCollider's **SuperDirt**.
- **Porting recipe** for every stdlib UGen: take the Faust definition (e.g. `pm.djembe(freq, strikePosition, strikeSharpness, gain, trigger) : _`) → each argument becomes an instVar with an empirically-chosen default — **initialized to an `hslider`/`button` primitive whenever the arg isn't a constant/function**, so every param is settable *and* UI-ready → `asBox` = params in parallel `connectTo:` the intermediate box (LFO variant: `finalBox * amount + offset`). ToolKit classes (no stdlib counterpart: DelayMonoFB, SamplePlayer, PhIncrementer…) instead **splice instVars as strings into custom Faust code**.
- 🏷️ **Parameter naming contract:** UI labels = **class-name prefix + Capitalized param** unless relabeled — `PulseOscFreq`, `PulseOscDuty`, `DjembeGate`… That exact string is what you pass to `setValue:parameter:` / `openSliderFor:` / `trig:`.
- Three audiences: Pharo devs adding sound to apps · artists with little programming background · students exporting plugins via **Cmajor** (Faust2CMajor → VST/AU/AAX). Pharo chosen for its 7-reserved-word "pidgin" syntax + live IDE; runs on latest Pharo, back-compatible to Pharo 10. 🏆 *3rd place, ESUG 2024 Innovation Technology Awards.*

---

## 2. ❤️ UnitGenerator — the heart

- Superclass of nearly everything audible; uses the **`ParamsSetter` trait**. InstVars: `importStatement` · `processExpression` · `code` · `uLevel` · `label` · `attachedDSP` · `numberOfInputs/Outputs` · `controlParameters`.
- **Every UGen is just two strings:** `importStatement` (default `import("stdfaust.lib");`) + `processExpression` (default `process = 0;`). `code` = their concatenation. `checkProcessExpression` errors if it doesn't end with `;`.
- Subclasses override `initialize` to set the process expression (`SineOsc` → `'process = os.osc;'`) and override **`asBox`** in the canonical pattern:

```smalltalk
asBox
    | intermediateBox finalBox |
    intermediateBox := super asBox.        "compiles code string to Box"
    finalBox := self p1 asBox , self p2 asBox , self gate asBox
                  connectTo: intermediateBox.   "params in parallel : process"
    ^ finalBox * self uLevel
```

| Behaviour | Detail |
|---|---|
| 🔢 **Instance counting** | Class-side `instancesInDSPContext`; 1st instance → label = class name, later → `ClassName2`, `ClassName3`… Counters reset on image startup **and after every `asDsp`**. Hence param names like `SineOsc2Freq`. |
| 🎚 **`uLevel`** | Every UGen has one — PhHSlider 0–1, init 0.5, label `<label>uLevel` — acts as output gain. |
| 🏷 **`label:`** | Renames the UGen **and** relabels all its UI parameters (`aString , paramName capitalized`). |
| 🔍 **`uiParameters`** | Reflective dictionary of all instVars that are `UIPrimitive`s. |
| 🔈→🔊 **`mono` / `stereo`** | merge-to-one-Wire / split-to-Wire,Wire — **`stereo` before `asDsp` is the standard output idiom**. |

---

## 3. 🔗 Operators / composition algebra

*On UGens, UIPrimitives and PhBoxes — everything converges on `asBox`.*

| Smalltalk | Faust | Meaning |
|:---:|:---:|---|
| `a , b` | `A , B` | **parallel** (PhZeroList / boxPar) |
| `connectTo:` | `A : B` | **sequential** — outputs(A) = inputs(B) |
| `a => b` | — | **"ChucK operator"**: patch a into b ⇒ `b patchedWith: a` |
| `splitTo:` | `A <: B` | **split** |
| `mergeWith:` | `A :> B` | **merge** |
| `~` *(on PhBox)* | `A ~ B` | **recursive** / feedback composition |
| `+ − * / %` | `+ − * / rem` | arithmetic (PhAdder, PhSubtractor, PhMultiplicator, PhDivider) |
| `< <= > >=` … | comparisons | via boxLT/LE/GT/GE/EQ/NE |

- Arithmetic on UGens builds `PhBinaryOperation` nodes (`inputL`, `inputR`, default 1) whose `asBox` = `inputL , inputR connectTo:` a `'process = +;'`-style box.
- 🎯 **`=>` semantics = double dispatch on `patchedWith:`** — meaning depends on the receiver: with an **envelope** → signal **multiplication**; with a **filter/reverb/delay** → sequential **connection into its input(s)** (e.g. `DelayMonoFB>>patchedWith:` sets `input` and rebuilds its internal graph). Idiomatic chain:
  ```smalltalk
  synth := SawOsc new => ADSREnv new => ResonLp new => SatRev new.
  ```
  Default `PhBox>>patchedWith:` raises *"You cannot connect X with Y"*; `Cut` reverses (`aBox connectTo: self`).
- `Wire` = Faust `_` (identity) · `Cut` = Faust `!` (terminate). Used for mono/stereo plumbing and channel discarding (see TpSampler's `Cut, Cut, Cut, Wire` keeping only the audio channel of a soundfile block).
- 🧮 Math on boxes: `sin cos aTan abs floor ceil round exp log log10 sqrt min: max: fMod: pow` · conversion helpers via inline Faust strings: `midikey2hz` (`ba.midikey2hz`), `db2linear`, `linear2db`, `smoo` (`si.smoo` ≈ 7 Hz one-pole — smooth your control signals/sliders!).

---

## 4. ✨ Parameters — the ParamsSetter magic

- `ParamsSetter` is a giant trait (~150 methods: `freq:` `gate:` `cutoff:` `attack:` `decay:` `trigger:` `drive:` `dryWet:` …) — **all with the identical body** `self paramSetter value: arg`.
- `paramSetter` grabs the param name via **`thisContext sender method selector allButLast`** (drops the `:`), then calls `value asParam: paramName forUGen: self`.
- `asParam:forUGen:` is **dispatched by argument type**:

| Argument type | Effect | Example |
|---|---|---|
| 🔢 **Number** | keeps existing UIPrimitive, sets its `init:` value | `osc freq: 220` |
| 🏷 **Symbol/String** | **relabels** the UI element (how TurboPhausto names params) | `osc freq: #myFreq` |
| 📦 **PhBox / UGen / UIPrimitive** | **replaces** the instVar → param modulation | `PulseOsc new duty: LFOTriPos new` |
| 📐 **Array (4)** `#(init min max step)` | reconfigures slider range | `osc freq: #(440 20 4000 1)` |
| 📐 **Array (5)** `#(label init min max step)` | brand-new slider | — |

> 💡 One selector, three superpowers: **number = set value · symbol = rename param · object = patch a modulation source.**

---

## 5. 🎚 UI primitives

- `UIPrimitive` superclass (`label` `init` `min` `max` `step` `widgetType`); subclasses: `PhHSlider` · `PhVSlider` · `PhButton` (gate 1/0) · `PhCheckbox` · `PhNumEntry` · `PhHBarGraph`/`PhVBarGraph`. In Faust they are **signal generators**, mapping to `CboxHSlider`, `CboxButton`, etc.
- Oscillator default: `freq` = PhHSlider labeled `<label>Freq`, init **440**, min 20, max 4086, step 1.
- `asControlParameterOfWidgetType:description:` → `PhControlParameter` (metadata for higher-level UIs / CmajorView).
- Sugar: `'name' asPhFader` · `#name asPhButton`.

---

## 6. 💣 libContext lifecycle — critical gotcha

> 🚨 **`asDspWithName:` destroys the libContext when it finishes.** All live Boxes become stale after a DSP is created — Boxes **cannot** be reused across DSP compilations. Recreate UGens fresh per DSP.
> Errors you'll see: `'Invalid Box - please (re)create one'` · `'LibContext does not exist'`.

- All Box construction must happen inside a **libfaust context**: `BoxAPI uniqueInstance createLibContext` (guarded by class-side boolean `PhBox libContext`).
- `createLibContext` is called defensively everywhere (PhBox initialize, `asBox`, `Number>>asBox`…).
- After DSP creation, Phausto also resets all UGen instance counters and calls `removePlaygroundBindings` → informs *"! All Unit Generators have been removed from this Playground bindings !"*.

---

## 7. 🔄 DSP lifecycle & API

```smalltalk
dsp := (SineOsc new * 0.3) stereo asDsp.   "or: DSP create: aFaustString"
dsp init.      "platform renderer (CoreAudio/ASIO/PulseAudio), sr 44100, platform buffer"
dsp start.
dsp stop.
dsp destroy.
```

- `DSP create: faustCode` / `create:withName:` — compile a raw Faust string directly (bypasses boxes). Default name `'MyApp'`.
- ☝️ **Only one playing DSP is tracked** (`PhaustoDynamicEngine dspPlaying:`) — `dsp play` inits+starts if none is active, else stops+destroys the active one. Buffer: Mac **128**, Win/Linux **512**; SR fixed **44100**.
- 🎹 MIDI variant: `asDspMIDI` / `asDspMIDIWithName:` (passes `isMIDI: 1` int flag — bools don't survive that FFI call).

**Parameter control** *(params addressed by string name, e.g. `/MyApp/...`)*

| Message | What it does |
|---|---|
| `setValue: f parameter: 'name'` | set by name (or `parameterIndex:`) |
| `getParamValue:` `getParamIndex:` `getParamMin:/Max:` | read access |
| `allParameters` / `parameters` | list / name→index dict |
| `traceAllParams` | dump to Transcript |
| `trig: 'name'` | 1 → wait **10 ms** → 0, forked at priority 70 (gates & percussion) |
| `trig: 'name' for: secs` | custom-length gate |
| `playNote: nn prefix: 'Synth' dur: d` | `midiNNToFreq` (A4 = 440, `440·2^((n−69)/12)`) → `<prefix>Freq`, + `trig: <prefix>Trigger for: d` — simulates a MIDI key |
| `sweepToValue:parameter:in:` | timed parameter glide |

> ⚠️ **Naming drift:** IWST2024 documents `<prefix>Note` + `<prefix>Gate` (and `keyBoardFor:` still checks Gate/Note), but current `playNote:` targets `<prefix>Freq` + `<prefix>Trigger`.
> ➡️ Wiring for `playNote:` → name params **Freq/Trigger**; for `keyBoardFor:` → **Note/Gate**.

- Runtime introspection via `getJSON` (STONJSON) → `getUIItems`, `soundfiles`.
- Instant widgets: `dsp sliderFor: 'param'` · `buttonFor:` · `openSliderFor:` · `keyBoardFor: aSynthName`.
- `playFor: aDuration` forks start → wait → stop.

---

## 8. 📤 Export targets

*A DSP is also a code generator.*

| Target | Entry points | Notes |
|---|---|---|
| 🎛 **JUCE C++** | `export2JuceWithName:type:`, APVTS variants (`createCppAPVTSFilesNamed:for:`, `createJucerFileNamed:for:` …) | plugin types `'Effect'` `'MonoSynth'` `'PolySynth'` |
| 🎹 **Cmajor** | `createCmajorPatchNamed:` / `…FXPatchNamed:` / `…MIDIPatchNamed:` | writes `~/Documents/cmajorPatches/<name>/<name>.cmajorpatch`; `CmajorView`/`CmajorKnob`/`CmajorFader` generate web-UI HTML |
| 🔌 **Bela** | `createBelaCppFileNamed:` | via LibFaust |
| 📄 **Faust source** | `createFaustHeaderFileNamed:`, `createFaustSynthFileNamed:` … | plain `.dsp`/headers |

---

## 9. 🦁 The UGen zoo

**Naming convention:** `Ph…` prefix = thin wrappers of Faust stdlib · no prefix = higher-level instruments/effects.

| Family | Members |
|---|---|
| 🌊 Oscillators | `SineOsc TriOsc SawOsc SquareOsc PulseOsc` · Casio `CZ*` family · `Dx7Op / Dx7Algo / Dx7Env` (FM) |
| 📈 Envelopes | `AREnv ASREnv ADSRExpEnv AHDSR*` — `attack:` `release:` `trigger:` … |
| 🌫 Noise | `Noise PinkNoise ColoredNoise SparseNoise` |
| 🎚 Filters | `Lowpass HighPass MoogLadder MoogVcf DiodeLadder Korg35LPF/HPF Oberheim* ButterworthLPHP ResonatorFilter` |
| 🏛 Reverbs | `FreeverbMono DattorroRev GreyHole JpVerb ZitaRev* SpringReverb SatRev` |
| 🎸 Effects | `DelayMonoFB PhEcho FlangerMono AutoWah CryBaby Wavefold CubicNl PhBitCrusher Exciter` |
| 🥁 Physical models | `Guitar ElecGuitar PhNylonGuitar Djembe Marimba Kick Hat Clap FluteModel PhClarinetModel ViolinModel EnglishBell/FrenchBell/…` · `PhKarplusStrong` · bi-directional `PhChain / PhStringSegment / PhTerminations` (from `pm.chain` — blocks need **3 ins / 3 outs**) |
| 🧰 `Ph…` wrappers | basics, math, routing, `PhCompressor*` `PhLimiter*`, counters, UI, conversions (`PhMidiKey2Hz` `PhSamp2Sec` `PhTau2Pole` …) |
| 🎹 `*MIDI` | `BrassMIDI ClarinetMIDI …` — MIDI-ready instrument wrappers |
| 🧪 Others | `*_Demo` = runnable demos · `*Test` = SUnit tests |

- ⚙️ **`PhChain` gotcha:** Faust *structural* parameters must be compile-time constants → PhChain builds its process expression by **string concatenation** of printed sub-boxes (`betweenParenthesis`), not box composition.
- 🌀 `LFOForModulation`, `LFOTriPos/SawPos/SquarePos/RandomPos` = positive-range LFOs with `offset:`/`amount:` — ideal param modulators.

---

## 10. 🎧 Live coding (TurboPhausto / Coypu)

- `PhaustoEngine` *(abstract)* → **`TurboPhausto`** (full rig: samplers from `~/Documents/TurboSamples` + synths djembe/marimba/guitar/acid/hoover/chordy… + LPF/HPF + reverb rack) · **`EcoPhausto`** (light, no fx) · **`MooPhausto`** (MOOFLOD visualization) · `CustomPhausto`.
- `TurboPhausto start` → loads everything, builds
  ```smalltalk
  rack := allInstruments asSumOfUGen => lpf => hpf => reverb.
  ```
  → `rack stereo asDsp`, forked init/start, bound to Coypu `Performance uniqueInstance`.

**Core roster (IFC-24)** 🎛️

| Unit | What it is |
|---|---|
| `TpSampler` | mono multisample player — max **256 files**/folder |
| `Fm2Op` | 2-operator FM mono synth |
| `PsgPlus` | chirpy synth à la **Sega Master System PSG** |
| `Chordy` | pseudo-polyphonic VA synth — chord via `mode:` |
| `DelayMonoFB` | smoothed mono delay, resonant feedback, dry/wet |
| `GreyHoleDW` | mono GreyHole reverb with dry/wet |

*All Tp synths ship with AR/ADSR envelopes; all effects have dry/wet.*

```smalltalk
"Coypu session shape"
dsp := (TpSampler new + PsgPlus new + Fm2Op new) stereo asDsp.
p := PerformanceRecorder uniqueInstance.
p performer: PerformerPhaust new; freq: 143 bpm; activeDSP: dsp.
16 downbeats index: '1' to: #TpSample.
p playFor: 32 bars.
```

- Everyday usage: `tp := TurboPhausto new. tp bpm: 140. 16 downbeats to: #snare. tp playFor: 8 bars.` plus `mute:` / `solo:` / `trig:` / `loop:`. Requires the **Coypu** package (Performance + rhythm DSL: `downbeats` `hexBeat` `euclidean` `rumba` …).
- 🎵 **`TpSampler` internals:** `pathToFolder:` / `pathToFile:` (wav/aif/aiff) · `index` selects file 0–255 · pitch **261.625 Hz = normal speed** via `PhReaderWithSpeed` · always mono → send `stereo`. Built on Faust's `soundfile` primitive (`boxSoundFile:numChannels:part:readIndex:` — soundfile blocks output *length + SR first*, hence the `Cut, Cut, Cut, Wire`).
- Sugar: `String>>asTpSampler` · `changeParamsPrefix` → `<name>Trigger` / `<name>Freq`.
- 📚 `DSPCode` = library of ready Faust program strings (`basicKickWithADSR`, `basicHiHatFM`, `drumMachine7/8` — the latter need the custom `phaustoStandard.lib` with `psynth.*`).

---

## 11. 🧩 Pharo core extensions

| Class | Additions |
|---|---|
| `Number` | `asBox` (int→boxInt, float→boxReal) · `asConst` · `midiNNToFreq` |
| `Array` | `asPhList` / `asPhZeroList` (Faust pseudo-lists) · `asParam:forUGen:` (range config) · direct `setValue:parameter:forDsp:` via cached param array (**index − 1**!) |
| `String` | `betweenParenthesis` · `surroundedByQuotes` · `afterLastSlash(OfPath)` · `isAudioFilePath` · `asChainBlockString` (strip up to `=` + trailing `;`) · `asPhFader` |
| `ByteSymbol` | 🔥 **live-control sugar:** `#param <- 8` (sets param on `DSP allInstances last`) · `#param setValue: 8` (searches **all** non-null DSPs owning that param) · `#name asPhHSlider` / `asPhButton` |
| misc | `Dictionary`, `SequenceableCollection` (`asSumOfUGen`), `ExternalAddress arrayOfStringsFrom:` / `freeArrayOfStrings` (argv marshalling — **always paired in `ensure:`**), `DefaultExternalDropHandler`, `FileReference`, `SpRubScrolledTextMorph` |

> ⚠️ The IWST2024 paper shows `#lfoFreq init: 2` creating a labeled PhHSlider — **that method does not exist in this code**; the surviving equivalents are the ByteSymbol ones above (paper/code drift).

---

## 12. 🔁 Session/startup handling

- `UnitGenerator`, `PhBox`, `RendererType` register a `ClassSessionHandler` with `SessionManager` → on image startup: reset instance counters, `libContext := false`. Prevents stale FFI pointers after image restart.
- `printOn:`: PhBox calls the `boxPrint` FFI (only if handle non-nil); DSP prints `'a Valid DSP'` / `'an Invalid DSP'`.

---

## 13. 🐉 Known warts & dragons

| 🐛 | Detail |
|---|---|
| No-op guard | `PhBox>>ifNotNullDo:` is `false ifTrue: …` — **never** raises nullBoxException |
| Trap code | 2-arg `createDspMIDIFromBoxes:withName:` opens with `Error new signal: 'CANE PROBLEMI'` — the real path is the 3-arg `…isMIDI:` int version |
| Missing carets | `boxHslider:…` / `boxVslider:…` don't `^` the ffiCall; `UIPrimitive>>init:` is an empty stub (real sliders implement it) |
| Typos | `BasiConvertersTest` · `UIPrimitvesTest` · `InterpolatorssTest` · *'semicolomn'* · `String>>terminatesWithSemiColon` compares to `$ ` (a **space**!) — broken |
| Dead code | `DSP>>source:` empty setter; `asDspWithName:source:` ignores its source arg |
| Duplication | some setters use the trait, others hand-roll `thisContext selector` inline (`uLevel:`, `DelayMonoFB>>dryWet:`) |
| Debug noise | `traceCr` everywhere (*'INIT EXECUTED'*, *'create DSp WitName:'*) |
| Hardcoded paths | MooPhausto: `/Users/domenicocipriani/...` |
| Odd logic | `DSP play` does `isInitialized ifNil:` on the **active** dsp |
| Format note | `.st` here = **Tonel Smalltalk class format**, not Structured Text |

> 📄 **Paper-vs-code drift — trust the code:**
> - IFC-24 says *"UnitGenerator is a subclass of PhBox"* — in this codebase `UnitGenerator` subclasses **Object** (+ ParamsSetter trait); only `asBox` links them. The PhBox class comment repeating the inheritance claim is equally stale.
> - IFC-24's `LFOTriPos` listing contains `os.lf_squarewavepos` inside the *triangle* class. 🙃
> - IWST2024's `#lfoFreq init: 2` sugar and `Note`/`Gate` naming in `playNote:` don't match current code (see §7, §11).
>
> 🔮 **Future work from the papers** (may or may not have landed): PortMIDI-based MIDI handler (FFI bindings in Pharo-Sound), polyphony, SVG block-diagram export, more export architectures.

---

## 14. 🚀 Canonical snippets

```smalltalk
"🔔 tone"
dsp := (SineOsc new * 0.3) asDsp. dsp init. dsp start. dsp stop. dsp destroy.

"🌀 modulation: LFO into pulse width"
(PulseOsc new duty: LFOTriPos new) stereo asDsp.

"🥁 instrument + trigger pulses"
djembe := Djembe new trigger: (Pulsen new period: 0.35).
dsp := djembe stereo asDsp. dsp init; start.

"⛓ effect chaining with =>"
dsp := (guitar => DelayMonoFB new => FreeverbMono new) stereo asDsp.

"📜 raw Faust"
dsp := DSP create: 'import("stdfaust.lib"); process = os.osc(400);'.

"🔁 feedback delay core (recursive ~)"
delayWithFB := (input + (delayBox * feedback)) asBox ~ delayBox.
```

---

*Sources: full source read of the Phausto package (600 Tonel files) · Cipriani, Palumbo, Jordan Montaño, Polito — IWST 2024 · Cipriani, Anatrini, Jordan Montaño — IFC-24, Turin · user correction on audio backends (July 2026).*