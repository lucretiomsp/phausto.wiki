Phausto ports **every function of the Faust physical modeling library** (`physmodels.lib`, the `pm.` environment): 150 functions, one class each.
They range from ready-to-play instruments (marimba, guitar, clarinet, bells, voice...) down to the single pieces they are made of (strings, nuts, bridges, tubes, mouthpieces, exciters, bodies), which you can assemble into your own instruments.

All of them live in the package `Phausto`, tags `PhysModels*`, under the abstract class `PhPmFunction`.

---

## 1. First use

### Play an instrument

```smalltalk
dsp := Marimba new stereo asDsp.
dsp init.
dsp start.

dsp trig: 'MarimbaTrigger'.
dsp setValue: 220 parameter: 'MarimbaFreq'.
dsp trig: 'MarimbaTrigger'.

dsp stop.
```

Every argument of the Faust function is a parameter of the object. By default it is a UI widget, a slider or a button, whose label is the object label followed by the argument name: `MarimbaFreq`, `MarimbaStrikePosition`, `MarimbaTrigger`.
Give the object your own label to get your own parameter names:

```smalltalk
marimba := Marimba new label: 'mar'.      "-> marFreq, marStrikeCutoff, marTrigger..."
```

### Set the arguments

Every argument has a getter and a setter. What you pass decides what happens:

```smalltalk
marimba := Marimba new.
marimba freq: 330.                          "a Number sets the initial value of the slider"
marimba freq: #melody.                      "a Symbol relabels the slider"
marimba freq: #( 330 100 2000 1 ).          "4 numbers: init, min, max, step of the slider"
marimba trigger: (Pulsen new period: 0.4).  "a UnitGenerator (or a Box) replaces the widget: modulation"
marimba strikeCutoff: '5000 + os.osc(0.2) * 2000'.   "a String is raw Faust code"
```

A ready-to-play groove:

```smalltalk
djembe := Djembe new trigger: (Pulsen new period: 0.3).
marimba := Marimba new
	           trigger: (Pulsen new period: 0.35);
	           freq: (LFORandomPos new offset: 1; amount: 40; freq: 3).
dsp := (djembe + marimba) stereo asDsp.
dsp init.
dsp start.
dsp stop.
```

### Excite a model with `=>`

The *models* (`PhDjembeModel`, `PhMarimbaModel`, the bell models, `PhModeFilter`, `PhModalModel`...) are resonators: they wait for an excitation signal on their input.
The ChucK operator `=>` wires a signal into them:

```smalltalk
strike := PhStrike new gate: (Pulsen new period: 0.5).
bell := strike => (PhGermanBellModel new t60: 3).
dsp := bell stereo asDsp.
dsp init.
dsp start.
dsp stop.
```

Any UnitGenerator works as an excitation:

```smalltalk
resonator := (Pulsen new period: 0.25) => (PhModeFilter new freq: 660; t60: 1.5).
dsp := resonator stereo asDsp.
```

### Build your own instrument from parts: chains of bidirectional blocks

Strings and tubes are made of **bidirectional blocks**. Each block has 3 inputs and 3 outputs:

1. waves travelling to the **left**
2. waves travelling to the **right**
3. the **sound output**, carried along to the end

A pluck sends waves both ways along the string, they bounce on the terminations and come back.
Between two bidirectional blocks, `=>` builds a **chain** (Faust `pm.chain`), which wires the waves in both directions.
`endChain` closes the chain: it feeds zeros into the open inputs and keeps only the sound output (0 in / 1 out).

```smalltalk
"the acoustic guitar of physmodels.lib, piece by piece"
string := PhSteelString new label: 'str'; length: 0.65.
guitar := PhGuitarNuts new => string => PhGuitarBridge new => PhGuitarBody new => OutLeftRightWave new.
dsp := guitar endChain stereo asDsp.
dsp init.
dsp start.

dsp trig: 'strExcitationGate'.                       "pluck"
dsp setValue: 0.4 parameter: 'strLength'.            "shorter string, higher note"
dsp setValue: 0.8 parameter: 'strPluckPosition'.     "nearer the bridge, brighter"
dsp trig: 'strExcitationGate'.
dsp stop.
```

| Piece | Role |
|---|---|
| `PhGuitarNuts` | left termination: reflects the waves with some damping |
| `PhSteelString` | the string: two waveguides around the pluck point; `excitation` is its pluck (a `PhImpulseExcitation` by default) |
| `PhGuitarBridge` | right termination: reflects most of the energy, damps the highs, lets some through |
| `PhGuitarBody` | the body resonance |
| `OutLeftRightWave` | the pickup (Faust `pm.out`): adds the left and right waves into the sound output |

Then try changing the pieces:

```smalltalk
"self-plucking nylon string"
auto := PhNylonString new excitation: (PhImpulseExcitation new gate: (Pulsen new period: 0.5)).
(PhGuitarNuts new => auto => PhGuitarBridge new => PhGuitarBody new => OutLeftRightWave new) endChain stereo asDsp.

"electric guitar terminations ring longer, no body: dry string"
(PhElecGuitarNuts new => PhSteelString new => PhElecGuitarBridge new => OutLeftRightWave new) endChain stereo asDsp.

"a stiff generic string with nonlinear terminations"
(PhLStringRigidTermination new => (PhOpenString new stiffness: 0.9) => PhAllpassNL new => PhRStringRigidTermination new => OutLeftRightWave new) endChain stereo asDsp.

"a custom termination: raw Faust code for the reflection"
(PhLTermination new termination: '*(-0.95)') => PhSteelString new => PhRStringRigidTermination new
```

> Do not mix up `=>` with Faust's plain sequential operator `:` here. `nuts : string : bridge` would compile (each block is 3 in / 3 out), but the waves would only travel one way: a valid but physically wrong DSP. Between bidirectional blocks, `=>` always writes `pm.chain(nuts : string : bridge)`.

### Wind instruments

```smalltalk
"ready to play"
PhClarinetUI new stereo asDsp.          "with blower and UI"
ClarinetMIDI new asDspMIDI.             "polyphonic MIDI"

"the clarinet model, blown by a virtual blower (pressure is a button)"
clarinet := PhClarinetModel new label: 'cl'; pressure: (PhBlower new label: 'clBlow').
clarinet stereo asDsp.
```

### See the Faust code

```smalltalk
PhOpenString new faustExpression.
"pm.openString((hslider(""PhOpenStringLength"", 0.8f, 0.01f, 2, 0.01f)), ..., pm.impulseExcitation((button(""PhOpenStringExcitationGate""))))"

(PhGuitarNuts new => PhSteelString new => PhGuitarBridge new) faustExpression.
"pm.chain(pm.guitarNuts : pm.steelString(...) : pm.guitarBridge)"
```

Each class comment repeats the Faust documentation, the Faust signature with its number of inputs and outputs, the parameters and an example.

---

## 2. The three kinds of objects

The class comment tells you what kind of object a class is: `Faust: pm.xxx(...) (n in / m out)`.

| Kind | in / out | Examples | How to use it |
|---|---|---|---|
| **source** | 0 / 1 | instruments, exciters, `*_ui`, `*MIDI`, `PhKarplusStrong`, `PhClarinetModel` | `stereo asDsp`, or as the argument of another object |
| **processor** | 1 / 1 | `PhModeFilter`, `PhModalModel`, `*BellModel`, `PhDjembeModel`, `PhReedTable`, `PhFof`, formant filters | `aSignal => aProcessor` (it becomes its `input`) |
| **bidirectional block** | 3 / 3 | strings, nuts, bridges, bodies, tubes, mouthpieces, bells (`PhWBell`), `PhWaveguide`, `PhAllpassNL` | `blockA => blockB => blockC`, then `endChain` |

Some processors already have a default input so they make sound alone (`PhModeFilter` and `PhModalModel` a `Pulse`, the wind tables a `PhBlower`); `input: nil` opens it again.

Instruments named after the Faust `_ui` functions (`PhViolinUI`, `EnglishBellUI`...) and `_ui_MIDI` functions (`ViolinMIDI`, `MarimbaMIDI`...) carry their own Faust UI: they have no arguments.

---

## 3. Implementation details

### `PhPmFunction`

```
UnitGenerator
  PhPmFunction                 input; asFaustArgument, faustExpression, =>, paramSetter...
    PhPmElement                bidirectional blocks (3 in / 3 out), chainWith:
      PhPmOutElement           taps and closes (OutLeftWave..., CloseIns)
      PhStringAbstract         string sections (PhOpenString, PhSteelString...)
      PhTube                   PhOpenTube
      PhChain                  pm.chain
      ... nuts, bridges, bodies, terminations, mouthpieces, waveguides
    StringInstruments          complete string instruments
    WindInstruments            complete wind instruments
    Exciter                    impulse, strike, pluck, blower
    ModalPercussion            djembe, marimba, bells and their models
    FormantSynthesis           voice / FOF
    ... conversions (PhF2l...), PhBridgeFilter, PhModeFilter, PhModalModel, PhRkSolve
```

A concrete subclass is described by three class-side methods and its slots:

```smalltalk
PhOpenString class >> faustName
	^ 'openString'

PhOpenString class >> argumentNames
	"the slots holding the Faust arguments, in the order of the Faust signature"
	^ #( #length #stiffness #pluckPosition #excitation )

PhOpenString class >> argumentDescriptions
	^ Dictionary newFrom: { #length -> 'the length of the string in meters'. ... }

PhOpenString >> initializeArguments
	length := PhHSlider new label: self label , 'Length' values: #( 0.8 0.01 2 0.01 ).
	...
	excitation := PhImpulseExcitation new
```

plus a getter and a `<paramSetter>` setter per argument. `PhPmFunction class >> concreteClasses` lists them all; abstract classes answer `nil` to `faustName`.

### The Faust code is written as text

A physical model does not build its Box by connecting the Boxes of its arguments (the usual `args , ... connectTo: function` of Phausto). It **writes Faust code** and compiles it once:

```
faustCall          pm.openString(<arg1>, <arg2>, ...)        (pm.basicBlock when there are no arguments)
faustExpression    <input> : faustCall                       (when input is set)
processExpression  process = faustExpression;
asBox              (inherited) import("stdfaust.lib"); + processExpression, compiled by libfaust
```

There are three reasons for this:

1. **Constant (structural) arguments.** Many arguments must be known when the code is compiled: delay sizes (`nMax`), the number of modes (`nModes`, `n`), list sizes, `formantIndex`... A Box connected through a wire is a signal, not a constant, so Faust refuses it. Written as text, `nMax: 1024` really is `pm.waveguide(1024, ...)`.
2. **`pm.chain(A : B : C)` is pattern matched** by the Faust compiler on the code of its argument. It needs the blocks written with `:` inside the call, which only text can give.
3. **Argument order.** An unapplied Faust function (`pm.openString` alone) takes its arguments as its *first* inputs, followed by the inputs of the block itself. Wiring parameters in front of the bare function mixes them with the 3 wave inputs. With text there is no ambiguity.

Each argument writes itself with `asFaustArgument` (double dispatch):

| Argument | Faust code |
|---|---|
| `Integer` / `Number` | the literal (`512`, `0.5`) |
| `String` | itself: raw Faust code (`'*(-1)'`, `'pm.formantFilterBP'`, `'\(t,x).(0-x)'`) |
| `SequenceableCollection` | a Faust list `(220, 440, 550)`, its elements written recursively |
| `PhPmFunction` | its own `faustExpression` (nested physical models stay readable and can be chained) |
| anything else (UI primitive, UnitGenerator, `PhBox`) | `(self asBox asFaustCode)`: libfaust prints the Box back as Faust code |

Because of the last row, any Phausto UnitGenerator can drive any argument.

### `=>`

| Receiver | Argument | Result |
|---|---|---|
| bidirectional block | bidirectional block | `PhChain` of both (`pm.chain`); chains are flattened, `a => b => c` is one chain |
| anything | physical model | the argument, with the receiver as its `input` (`receiver : pm.xxx(...)`) |
| physical model | other UnitGenerator | as everywhere in Phausto: `self asBox => aUnitGenerator` |

`UnitGenerator >> =>` was extended for the second row. When the target is a physical model, it hands over the **UnitGenerator itself**, not its Box. A `PhBox` only lives in the libfaust context it was created in, and `asDsp` destroys that context. A Box stored inside an object and printed later, after an `asDsp`, crashes the VM. The UnitGenerator is turned into a Box only while the code is written, so the same object can make several DSPs.

> Rule of thumb: pass UnitGenerators, numbers or strings to physical models. If you pass a `PhBox` directly, use it for a single `asDsp`.

### Setters: `paramSetter`

`PhPmFunction >> paramSetter` keeps the contract of `UnitGenerator >> paramSetter`: the parameter name is taken from the selector of the calling setter, so a setter is always a one-liner:

```smalltalk
length: aNumberOrABoxOrASymbol
	<paramSetter>
	self paramSetter value: aNumberOrABoxOrASymbol
```

It is more forgiving, because a physical model argument is not always a widget:

| Current argument | Value | Effect |
|---|---|---|
| UI primitive | Number | `init:` of the widget |
| UI primitive | Symbol | relabels the widget |
| UI primitive | Array of 4 numbers | init, min, max, step |
| physical model | Symbol | relabels it (and its own arguments) |
| anything | anything else | replaces the argument (constants, UnitGenerators, Boxes, strings, lists) |

### Labels and control parameters

- Widgets are labelled `label , 'ArgumentName'` (`PhOpenStringPluckPosition`).
- Nested physical models are labelled after their parent and argument (`PhOpenString` → `excitation` → `PhOpenStringExcitation`, whose gate is `PhOpenStringExcitationGate`).
- `label:` relabels the whole tree: `PhOpenString new label: 'str'` → `strLength`, `strExcitationGate`.
- Every widget argument is added to `controlParameters`, with its widget type and the Faust description of the argument.

### Special classes

| Class | What is special |
|---|---|
| `PhChain` | `blocks` (an OrderedCollection) written as `pm.chain(b1 : b2 : ...)`; `=>` appends |
| `PhEndChain` | `block` (a chain by default); also `aBlock endChain` |
| `PhTerminations`, `PhLTermination`, `PhRTermination` | take a block and reflection functions, raw Faust code by default (`'*(-1)'`) |
| `Guitar`, `ElecGuitar` | keep a `freq` argument (Hz), converted with `pm.f2l` into the string length Faust wants |
| `PhWaveguideN` | `delayType` picks `pm.waveguideUd` / `Fd` / `Fd2` / `Fd4` |
| `PhModalModel` | `numberOfModes` (constant) and three Faust lists `freqs`, `t60s`, `gains` |
| `PhFormantValues` | `pm.formantValues` is an environment of lists: writes `ba.take(j + 1, pm.formantValues.f(i))` (`parameter` is `'f'`, `'g'` or `'bw'`) |
| `PhRkSolve` | `pm.rk_solve`: Butcher tableau lists, and the equations as raw Faust code (a lambda) |
| tables and models | `excitation` / `excitation:` are aliases of `input` / `input:` where the Faust documentation calls the input "excitation" |

### Naming

- `Ph` + the Faust name: `pm.violinBow` → `PhViolinBow`, `pm.fluteHead` → `PhFluteHead`.
- `_ui` → `UI` (`PhViolinUI`, `ChurchBellUI`), `_ui_MIDI` → `MIDI` (`ViolinMIDI`, `SFFormantModelBPMIDI`).
- Classes that existed before the port keep their name and their public selectors (`Marimba`, `Djembe`, `Guitar`, `InLeftWave`, `CloseIns`, `PhKarplusStrong` for `pm.ks`, `PhOpenStringPickup` for `pm.openStringPickUp`...).
- Slots follow the Faust argument names, except where an older Phausto name existed (`gate` of the exciters for Faust `trigger`, `strikeSharpness` for `sharpness`, `nonLinearity`...) or the Faust name is a bare letter (`shape`/`scale` for `x`/`y`, `numberOfModes` for `n`).

### Adding or updating a function

1. Subclass the right abstract class with fluid syntax:
   ```smalltalk
   PhPmElement << #PhMyBlock slots: { #brightness }; tag: 'PhysModels'; package: 'Phausto'
   ```
2. Class side: `faustName`, `argumentNames` (Faust order), `argumentDescriptions`.
3. `initializeArguments`: defaults; a slider for each run-time argument, a Number for each constant.
4. A getter and a `<paramSetter>` setter per argument.
5. If the Faust call is not `pm.name(args)`, override `faustCall` (see `PhChain`, `PhFormantValues`) or `faustArguments` (see `Guitar`).
6. Add a `test<Class>AsDsp` in `PhysicalModelLibraryTest`.

### Tests

- `PhysicalModelLibraryTest`: one test per function. The default instance must give a valid DSP (not a null pointer) **with the same number of inputs and outputs as the Faust function** (counts measured with the Faust compiler on the same library).
- `PhPmFunctionTest`: the mechanism. It covers argument order, constants, lists, raw code, setters, labels, control parameters, `=>` (chains, flattening, inputs, oscillators into models, models into effects), a home-made guitar, and several DSPs from the same object.
- `PhysicalModelBiDirTest`, `PhysicalModelStringTest`, `PhysicalModelTest`, `PhysicalModelWindTest`, `PhysicalModelVocalTest`: the older tests, still green.

### Changes from the previous Phausto physical models

- Bidirectional blocks no longer have `inputBlock` / `outputBlock`: their 3 inputs stay open (chain them, or `endChain`).
- Fixed Faust order: `ViolinModel` (stringLength, **bowPressure, bowVelocity**, bowPosition), `PhClarinetMouthPiece` (`reedStiffness`, `pressure`).
- Fixed Faust functions: `PhL2f` (was `pm.f2l`), `InRightWave` (was `pm.in`), `InLeftRightWave` (was `pm.inRightWave`), `PhModalModel` (now the real `pm.modalModel`), `PhTerminations` (was not implemented).
- `PhBlower` gained `vibratoFreq` and `vibratoGain`; `PhNylonGuitar` is `pm.nylonGuitar(stringLength, pluckPosition, gain, trigger)`.
- Widget labels follow the slot names: `StrikePos` → `StrikePosition`, `PluckPos` → `PluckPosition`, `Note` → `Freq`, the exciters' `Trigger` → `Gate`. Code that relabels with `label:` or symbols (TurboPhausto) is not affected.

---

## 4. Catalog

All 150 functions. *in/out* are those of the default instance, *const* marks the compile-time constants, *+ input* the processors whose signal comes through `input` (`=>`).

### Conversion tools, basic elements, misc (12)

| Class | Faust | in/out | Arguments |
|---|---|---|---|
| `PhSpeedOfSound` | `pm.speedOfSound` | 0/1 | - |
| `PhMaxLength` | `pm.maxLength` | 0/1 | - |
| `PhF2l` | `pm.f2l` | 0/1 | `freq` |
| `PhL2f` | `pm.l2f` | 0/1 | `length` |
| `PhL2s` | `pm.l2s` | 0/1 | `length` |
| `PhWaveguideN` | `pm.waveguideN` | 3/3 | `delayType` (property), `nMax` (const), `n` |
| `PhWaveguide` | `pm.waveguide` | 3/3 | `nMax` (const), `n` |
| `PhBridgeFilter` | `pm.bridgeFilter` | 1/1 | `brightness`, `absorption` + `input` |
| `PhModeFilter` | `pm.modeFilter` | 0/1 | `freq`, `t60`, `gain` + `input` |
| `PhAllpassNL` | `pm.allpassNL` | 3/3 | `nonLinearity` |
| `PhModalModel` | `pm.modalModel` | 0/1 | `numberOfModes` (const), `freqs`, `t60s`, `gains` + `input` |
| `PhRkSolve` | `pm.rk_solve` | 0/1 | `ts`, `ks`, `iterations` (const), `timeStep`, `equations`, `initialValues` |

### BiDir Utilities (14)

| Class | Faust | in/out | Arguments |
|---|---|---|---|
| `PhBasicBlock` | `pm.basicBlock` | 3/3 | - |
| `PhChain` | `pm.chain` | 3/3 | `blocks` |
| `InLeftWave` | `pm.inLeftWave` | 3/3 | `signal` (const) |
| `InRightWave` | `pm.inRightWave` | 3/3 | `signal` (const) |
| `InLeftRightWave` | `pm.in` | 3/3 | `signal` (const) |
| `OutLeftWave` | `pm.outLeftWave` | 3/3 | - |
| `OutRightWave` | `pm.outRightWave` | 3/3 | - |
| `OutLeftRightWave` | `pm.out` | 3/3 | - |
| `PhTerminations` | `pm.terminations` | 3/3 | `leftTermination`, `block`, `rightTermination` |
| `PhLTermination` | `pm.lTermination` | 3/3 | `termination`, `block` |
| `PhRTermination` | `pm.rTermination` | 3/3 | `block`, `termination` |
| `CloseIns` | `pm.closeIns` | 0/3 | - |
| `CloseOuts` | `pm.closeOuts` | 3/1 | - |
| `PhEndChain` | `pm.endChain` | 0/1 | `block` |

### String Instruments (43)

| Class | Faust | in/out | Arguments |
|---|---|---|---|
| `PhStringSegment` | `pm.stringSegment` | 3/3 | `maxLength` (const), `length` |
| `PhOpenString` | `pm.openString` | 3/3 | `length`, `stiffness`, `pluckPosition`, `excitation` |
| `PhNylonString` | `pm.nylonString` | 3/3 | `length`, `pluckPosition`, `excitation` |
| `PhSteelString` | `pm.steelString` | 3/3 | `length`, `pluckPosition`, `excitation` |
| `PhOpenStringPick` | `pm.openStringPick` | 3/3 | `length`, `stiffness`, `pluckPosition`, `excitation` |
| `PhOpenStringPickup` | `pm.openStringPickUp` | 3/3 | `length`, `stiffness`, `pluckPosition`, `pickupPosition`, `excitation` |
| `PhOpenStringPickdown` | `pm.openStringPickDown` | 3/3 | `length`, `stiffness`, `pluckPosition`, `pickupPosition`, `excitation` |
| `PhKsReflexionFilter` | `pm.ksReflexionFilter` | 1/1 | - + `input` |
| `PhRStringRigidTermination` | `pm.rStringRigidTermination` | 3/3 | - |
| `PhLStringRigidTermination` | `pm.lStringRigidTermination` | 3/3 | - |
| `PhElecGuitarBridge` | `pm.elecGuitarBridge` | 3/3 | - |
| `PhElecGuitarNuts` | `pm.elecGuitarNuts` | 3/3 | - |
| `PhGuitarBridge` | `pm.guitarBridge` | 3/3 | - |
| `PhGuitarNuts` | `pm.guitarNuts` | 3/3 | - |
| `PhIdealString` | `pm.idealString` | 3/3 | `length`, `pluckPosition`, `excitation` |
| `PhKarplusStrong` | `pm.ks` | 0/1 | `length`, `damping`, `excitation` |
| `KarplusStrongMIDI` | `pm.ks_ui_MIDI` | 0/1 | - |
| `PhElecGuitarModel` | `pm.elecGuitarModel` | 0/1 | `length`, `pluckPosition`, `mute`, `excitation` |
| `ElecGuitar` | `pm.elecGuitar` | 0/1 | `freq`, `pluckPosition`, `mute` (const), `gain`, `trigger` (button) |
| `ElecGuitarMIDI` | `pm.elecGuitar_ui_MIDI` | 0/1 | - |
| `PhGuitarBody` | `pm.guitarBody` | 3/3 | - |
| `PhGuitarModel` | `pm.guitarModel` | 0/1 | `length`, `pluckPosition`, `excitation` |
| `Guitar` | `pm.guitar` | 0/1 | `freq`, `pluckPosition`, `gain`, `trigger` (button) |
| `GuitarMIDI` | `pm.guitar_ui_MIDI` | 0/1 | - |
| `PhNylonGuitarModel` | `pm.nylonGuitarModel` | 0/1 | `length`, `pluckPosition`, `excitation` |
| `PhNylonGuitar` | `pm.nylonGuitar` | 0/1 | `length`, `pluckPosition`, `gain`, `trigger` (button) |
| `NylonGuitarMIDI` | `pm.nylonGuitar_ui_MIDI` | 0/1 | - |
| `PhModeInterpRes` | `pm.modeInterpRes` | 1/1 | `nModes` (const), `shape`, `scale` + `input` |
| `PhModularInterpBody` | `pm.modularInterpBody` | 3/3 | `nModes` (const), `shape`, `scale` |
| `PhModularInterpStringModel` | `pm.modularInterpStringModel` | 0/1 | `stringLength`, `pluckPosition`, `shape`, `scale`, `bodyExcitation`, `stringExcitation` |
| `PhModularInterpInstr` | `pm.modularInterpInstr` | 0/1 | `stringLength`, `pluckPosition`, `shape`, `scale`, `gain`, `tapBody` (button), `triggerString` (button) |
| `ModularInterpInstrMIDI` | `pm.modularInterpInstr_ui_MIDI` | 0/1 | - |
| `PhBowTable` | `pm.bowTable` | 1/1 | `offset`, `slope` + `input` |
| `PhViolinBowTable` | `pm.violinBowTable` | 1/1 | `bowPressure` + `input` |
| `PhBowInteraction` | `pm.bowInteraction` | 3/3 | `bowTable` |
| `PhViolinBow` | `pm.violinBow` | 3/3 | `bowPressure`, `bowVelocity` |
| `PhViolinBowedString` | `pm.violinBowedString` | 3/3 | `stringLength`, `bowPressure`, `bowVelocity`, `bowPosition` |
| `PhViolinNuts` | `pm.violinNuts` | 3/3 | - |
| `PhViolinBridge` | `pm.violinBridge` | 3/3 | - |
| `PhViolinBody` | `pm.violinBody` | 3/3 | - |
| `ViolinModel` | `pm.violinModel` | 0/1 | `stringLength`, `bowPressure`, `bowVelocity`, `bowPosition` |
| `PhViolinUI` | `pm.violin_ui` | 0/1 | - |
| `ViolinMIDI` | `pm.violin_ui_MIDI` | 0/1 | - |

### Wind Instruments (23)

| Class | Faust | in/out | Arguments |
|---|---|---|---|
| `PhOpenTube` | `pm.openTube` | 3/3 | `maxLength` (const), `length` |
| `PhReedTable` | `pm.reedTable` | 0/1 | `offset`, `slope` + `input` |
| `PhFluteJetTable` | `pm.fluteJetTable` | 0/1 | - + `input` |
| `PhBrassLipsTable` | `pm.brassLipsTable` | 0/1 | `tubeLength`, `lipsTension` + `input` |
| `PhClarinetReed` | `pm.clarinetReed` | 0/1 | `stiffness` + `input` |
| `PhClarinetMouthPiece` | `pm.clarinetMouthPiece` | 3/3 | `reedStiffness`, `pressure` |
| `PhBrassLips` | `pm.brassLips` | 3/3 | `tubeLength`, `lipsTension`, `pressure` |
| `PhFluteEmbouchure` | `pm.fluteEmbouchure` | 3/3 | `pressure` |
| `PhWBell` | `pm.wBell` | 3/3 | `opening` |
| `PhFluteHead` | `pm.fluteHead` | 3/3 | - |
| `PhFluteFoot` | `pm.fluteFoot` | 3/3 | - |
| `PhClarinetModel` | `pm.clarinetModel` | 0/1 | `tubeLength`, `pressure`, `reedStiffness`, `bellOpening` |
| `PhClarinetModelUI` | `pm.clarinetModel_ui` | 0/1 | `pressure` |
| `PhClarinetUI` | `pm.clarinet_ui` | 0/1 | - |
| `ClarinetMIDI` | `pm.clarinet_ui_MIDI` | 0/1 | - |
| `PhBrassModel` | `pm.brassModel` | 0/1 | `tubeLength`, `lipsTension`, `mute`, `pressure` |
| `PhBrassModelUI` | `pm.brassModel_ui` | 0/1 | `pressure` |
| `PhBrassUI` | `pm.brass_ui` | 0/1 | - |
| `BrassMIDI` | `pm.brass_ui_MIDI` | 0/1 | - |
| `FluteModel` | `pm.fluteModel` | 0/1 | `tubeLength`, `mouthPosition`, `pressure` |
| `PhFluteModelUI` | `pm.fluteModel_ui` | 0/1 | `pressure` |
| `PhFluteUI` | `pm.flute_ui` | 0/1 | - |
| `FluteMIDI` | `pm.flute_ui_MIDI` | 0/1 | - |

### Exciters (6)

| Class | Faust | in/out | Arguments |
|---|---|---|---|
| `PhImpulseExcitation` | `pm.impulseExcitation` | 0/1 | `gate` (button) |
| `PhStrikeModel` | `pm.strikeModel` | 0/1 | `hpCutoff`, `lpCutoff`, `strikeSharpness`, `gain`, `gate` (button) |
| `PhStrike` | `pm.strike` | 0/1 | `strikePosition`, `strikeSharpness`, `gain`, `gate` (button) |
| `PhPluckString` | `pm.pluckString` | 0/1 | `stringLength`, `cutoff`, `maxFreq`, `strikeSharpness`, `gain`, `gate` (button) |
| `PhBlower` | `pm.blower` | 0/1 | `pressure` (button), `breathGain`, `breathCutoff`, `vibratoFreq`, `vibratoGain` |
| `PhBlower_UI` | `pm.blower_ui` | 0/1 | - |

### Modal Percussions (26)

| Class | Faust | in/out | Arguments |
|---|---|---|---|
| `PhDjembeModel` | `pm.djembeModel` | 1/1 | `freq` + `input` |
| `Djembe` | `pm.djembe` | 0/1 | `freq`, `strikePosition`, `strikeSharpness`, `gain`, `trigger` (button) |
| `DjembeMIDI` | `pm.djembe_ui_MIDI` | 0/1 | - |
| `PhMarimbaBarModel` | `pm.marimbaBarModel` | 1/1 | `freq`, `exPos`, `t60`, `t60DecayRatio`, `t60DecaySlope` + `input` |
| `PhMarimbaResTube` | `pm.marimbaResTube` | 0/1 | `tubeLength`, `excitation` |
| `PhMarimbaModel` | `pm.marimbaModel` | 1/1 | `freq`, `exPos` + `input` |
| `Marimba` | `pm.marimba` | 0/1 | `freq`, `strikePosition`, `strikeCutoff`, `strikeSharpness`, `gain`, `trigger` (button) |
| `MarimbaMIDI` | `pm.marimba_ui_MIDI` | 0/1 | - |
| `PhChurchBellModel` | `pm.churchBellModel` | 1/1 | `nModes` (const), `exPos`, `t60`, `t60DecayRatio`, `t60DecaySlope` + `input` |
| `ChurchBell` | `pm.churchBell` | 0/1 | `strikePosition`, `strikeCutoff`, `strikeSharpness`, `gain`, `trigger` (button) |
| `ChurchBellUI` | `pm.churchBell_ui` | 0/1 | - |
| `PhEnglishBellModel` | `pm.englishBellModel` | 1/1 | `nModes` (const), `exPos`, `t60`, `t60DecayRatio`, `t60DecaySlope` + `input` |
| `EnglishBell` | `pm.englishBell` | 0/1 | `strikePosition`, `strikeCutoff`, `strikeSharpness`, `gain`, `trigger` (button) |
| `EnglishBellUI` | `pm.englishBell_ui` | 0/1 | - |
| `PhFrenchBellModel` | `pm.frenchBellModel` | 1/1 | `nModes` (const), `exPos`, `t60`, `t60DecayRatio`, `t60DecaySlope` + `input` |
| `FrenchBell` | `pm.frenchBell` | 0/1 | `strikePosition`, `strikeCutoff`, `strikeSharpness`, `gain`, `trigger` (button) |
| `FrenchBellUI` | `pm.frenchBell_ui` | 0/1 | - |
| `PhGermanBellModel` | `pm.germanBellModel` | 1/1 | `nModes` (const), `exPos`, `t60`, `t60DecayRatio`, `t60DecaySlope` + `input` |
| `GermanBell` | `pm.germanBell` | 0/1 | `strikePosition`, `strikeCutoff`, `strikeSharpness`, `gain`, `trigger` (button) |
| `GermanBellUI` | `pm.germanBell_ui` | 0/1 | - |
| `PhRussianBellModel` | `pm.russianBellModel` | 1/1 | `nModes` (const), `exPos`, `t60`, `t60DecayRatio`, `t60DecaySlope` + `input` |
| `RussianBell` | `pm.russianBell` | 0/1 | `strikePosition`, `strikeCutoff`, `strikeSharpness`, `gain`, `trigger` (button) |
| `RussianBellUI` | `pm.russianBell_ui` | 0/1 | - |
| `PhStandardBellModel` | `pm.standardBellModel` | 1/1 | `nModes` (const), `exPos`, `t60`, `t60DecayRatio`, `t60DecaySlope` + `input` |
| `StandardBell` | `pm.standardBell` | 0/1 | `strikePosition`, `strikeCutoff`, `strikeSharpness`, `gain`, `trigger` (button) |
| `StandardBellUI` | `pm.standardBell_ui` | 0/1 | - |

### Vocal Synthesis (26)

| Class | Faust | in/out | Arguments |
|---|---|---|---|
| `PhFormantValues` | `pm.formantValues` | 0/1 | `parameter`, `formant` (const), `index` (const) |
| `PhVoiceGender` | `pm.voiceGender` | 0/1 | `voiceType` |
| `PhSkirtWidthMultiplier` | `pm.skirtWidthMultiplier` | 0/1 | `vowel`, `freq`, `gender` |
| `PhAutobendFreq` | `pm.autobendFreq` | 1/1 | `n` (const), `freq`, `voiceType` + `input` |
| `PhVocalEffort` | `pm.vocalEffort` | 1/1 | `freq`, `gender` + `input` |
| `PhFof` | `pm.fof` | 1/1 | `fc`, `bw`, `sw`, `g` + `input` |
| `PhFofSH` | `pm.fofSH` | 1/1 | `fc`, `bw`, `sw`, `g` + `input` |
| `PhFofCycle` | `pm.fofCycle` | 1/1 | `fc`, `bw`, `sw`, `g`, `n` (const) + `input` |
| `PhFofSmooth` | `pm.fofSmooth` | 1/1 | `fc`, `bw`, `sw`, `g`, `tau` + `input` |
| `PhFormantFilterFofCycle` | `pm.formantFilterFofCycle` | 1/1 | `voiceType`, `vowel`, `nFormants` (const), `formantIndex` (const), `freq` + `input` |
| `PhFormantFilterFofSmooth` | `pm.formantFilterFofSmooth` | 1/1 | `voiceType`, `vowel`, `nFormants` (const), `formantIndex` (const), `freq` + `input` |
| `PhFormantFilterBP` | `pm.formantFilterBP` | 1/1 | `voiceType`, `vowel`, `nFormants` (const), `formantIndex` (const), `freq` + `input` |
| `PhFormantFilterbank` | `pm.formantFilterbank` | 1/1 | `voiceType`, `vowel`, `formantGen`, `freq` + `input` |
| `PhFormantFilterbankFofCycle` | `pm.formantFilterbankFofCycle` | 1/1 | `voiceType`, `vowel`, `freq` + `input` |
| `PhFormantFilterbankFofSmooth` | `pm.formantFilterbankFofSmooth` | 1/1 | `voiceType`, `vowel`, `freq` + `input` |
| `PhFormantFilterbankBP` | `pm.formantFilterbankBP` | 1/1 | `voiceType`, `vowel`, `freq` + `input` |
| `SFFormantModel` | `pm.SFFormantModel` | 0/1 | `voiceType`, `vowel`, `exType`, `freq`, `gain`, `source`, `filterbank`, `isFof` (const) |
| `SFFormantModelFofCycle` | `pm.SFFormantModelFofCycle` | 0/1 | `voiceType`, `vowel`, `freq`, `gain` |
| `SFFormantModelFofSmooth` | `pm.SFFormantModelFofSmooth` | 0/1 | `voiceType`, `vowel`, `freq`, `gain` |
| `SFFormantModelBP` | `pm.SFFormantModelBP` | 0/1 | `voiceType`, `vowel`, `exType`, `freq`, `gain` |
| `SFFormantModelFofCycle_UI` | `pm.SFFormantModelFofCycle_ui` | 0/1 | - |
| `SFFormantModelFofSmooth_UI` | `pm.SFFormantModelFofSmooth_ui` | 0/1 | - |
| `SFFormantModelBP_ui` | `pm.SFFormantModelBP_ui` | 0/1 | - |
| `SFFormantModelFofCycleMIDI` | `pm.SFFormantModelFofCycle_ui_MIDI` | 0/1 | - |
| `SFFormantModelFofSmoothMIDI` | `pm.SFFormantModelFofSmooth_ui_MIDI` | 0/1 | - |
| `SFFormantModelBPMIDI` | `pm.SFFormantModelBP_ui_MIDI` | 0/1 | - |

