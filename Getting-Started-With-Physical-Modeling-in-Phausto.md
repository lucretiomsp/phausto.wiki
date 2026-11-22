> This tutorial is a Phausto adaptation of Romain Michon's *Getting Started With the Faust Physical Modeling Library*.
> Romain designed and wrote `physmodels.lib`, the Faust Physical Modeling Library, and the original tutorial that explains it.
> The structure, the explanations and the models below are his. We only translated them into Pharo.
> Thank you, Romain, for the library and for teaching us how to use it.

The Faust physical modeling library (`physmodels.lib`, the `pm.` environment) comes with Faust. Phausto ports **all of its 150 functions, one class each**, in the package `Phausto` (tags `PhysModels*`), under the abstract class `PhPmFunction`.
The library covers everything from simple conversion tools to ready-to-use instruments with a built-in UI. Every model in it uses either waveguide modeling or modal synthesis (no mass/spring models). It is completely modular, and its objects can easily be combined and connected to each other.

This tutorial shows how to use the library from Pharo to build models of existing instruments, or of completely new ones. It assumes some background in acoustics, digital signal processing and the basic ideas of physical modeling, and that Phausto is loaded in your image.

For the complete catalog (every class with its arguments in Faust order), see [`PhysicalModels.md`](PhysicalModels.md).

---

## 0. Phausto in thirty seconds

Every physical model is an object. Its Faust arguments are slots with a getter and a setter. Turning it into a running DSP always looks the same:

```smalltalk
dsp := Marimba new stereo asDsp.   "compile with libfaust"
dsp init.
dsp start.

dsp trig: 'MarimbaTrigger'.                     "press a button for 10 ms"
dsp setValue: 220 parameter: 'MarimbaFreq'.     "move a slider"
dsp trig: 'MarimbaTrigger'.
dsp traceAllParams.                             "list every parameter name"

dsp stop.
```

By default each argument is a UI widget (a slider or a button) named `label , 'ArgumentName'`. Give the object a label of your own to get your own names: `Marimba new label: 'mar'` gives `marFreq`, `marTrigger`, and so on.

What you pass to a setter decides what happens:

```smalltalk
m := Marimba new.
m freq: 330.                            "a Number sets the slider's initial value"
m freq: #( 330 100 2000 1 ).            "init, min, max, step"
m freq: #melody.                        "a Symbol relabels the slider"
m trigger: (Pulsen new period: 0.4).    "a UnitGenerator replaces the widget: modulation"
m strikeCutoff: '5000 + os.osc(0.2) * 2000'.   "a String is raw Faust code"
```

To see the Faust code an object generates, send it `faustExpression`.

---

## 1. Bidirectional block-diagram semantics

To be modular, the instrument parts in `physmodels.lib` (tubes, mouthpieces, strings, bridges...) must be **bidirectional**.
Take an acoustic guitar: the strings send their signal to the body through the bridge, but signals from the body also come back to the strings through the bridge. Sound waves don't travel in only one direction.

This is even more true of wind instruments, where the parts are very strongly coupled. On a clarinet, the pressure waves made by the player and the reed travel along the tube, reflect at its end and come back to the mouthpiece, and so on.

In Faust, `:` builds chains of blocks from left to right and `~` from right to left. But `~` creates a feedback signal, so it can't be used directly to build bidirectional blocks.

All the "high level" elements of the library rely on a small set of functions that implement algorithms as **bidirectional block diagrams**. Each block has **3 inputs and 3 outputs**:

1. the first input and output carry **left-going** waves;
2. the second input and output carry **right-going** waves;
3. the third input and output carry a signal **to the end of the algorithm** (the sound output).

The third channel is useful because sound is often picked up in the middle of a chain. The pickup of an electric guitar, for example, usually sits somewhere along the string. More advanced examples follow later.

In Phausto, the bidirectional blocks are the subclasses of **`PhPmElement`**.

| Faust | Phausto |
|---|---|
| `pm.basicBlock` (`_,_,_`) | `PhBasicBlock new` |
| `pm.chain(A : B : C)` | `A => B => C` (a `PhChain`) |
| `pm.endChain(c)` | `c endChain` |
| `pm.in(x)` | `InLeftRightWave new signal: x` |
| `pm.out` | `OutLeftRightWave new` |
| `pm.lTermination(a, b)` | `PhLTermination new termination: a; block: b` |
| `pm.rTermination(b, a)` | `PhRTermination new block: b; termination: a` |
| `pm.terminations(a, b, c)` | `PhTerminations new leftTermination: a; block: b; rightTermination: c` |

### Empty blocks and chains

The "empty" block of the original tutorial, `simpleBlock = _,_,_;`, is `pm.basicBlock`:

```smalltalk
PhBasicBlock new faustExpression.      "'pm.basicBlock'"
```

The ChucK operator **`=>` between two bidirectional blocks builds a chain**, which is Faust's `pm.chain`:

```smalltalk
(PhBasicBlock new => PhBasicBlock new => PhBasicBlock new) faustExpression.
"'pm.chain(pm.basicBlock : pm.basicBlock : pm.basicBlock)'"
```

Here `=>` is the *bidirectional* connector. `chain` reverses the direction of the second input and output of each block without "ending" the chain, so the result is again a bidirectional block (3 in / 3 out) that can be used inside another chain. Chains are flattened: `a => b => c` is a single `PhChain` of three blocks.

> **Don't use Faust's plain `:` here.** `nuts : string : bridge` compiles, because each block is 3 in / 3 out, but the waves then travel in only one direction. The DSP is valid but physically wrong. Between bidirectional blocks, always use `=>`. It writes `pm.chain(nuts : string : bridge)` for you.

### A home-made block: the gain block

The original tutorial defines a "gain scaling block" that multiplies both the left-going and the right-going waves by `g`:

```faust
gainBlock(g) = *(g),*(g),_;
```

Phausto has no class for an arbitrary 3 in / 3 out expression, but a `PhChain` writes each of its blocks with `asFaustArgument`, and a String is written as raw Faust code. So you can put a home-made block between Phausto blocks by building the `PhChain` yourself:

```smalltalk
gainBlock := '(*(0.9),*(0.9),_)'.       "raw Faust: 3 in / 3 out"
foo := PhChain new blocks: { PhBasicBlock new. gainBlock. PhBasicBlock new }.
foo faustExpression.
"'pm.chain(pm.basicBlock : (*(0.9),*(0.9),_) : pm.basicBlock)'"
```

A raw String can't sit on either side of `=>` (`=>` only chains `PhPmElement`s), which is why the chain is built with `blocks:` here.

### The one-sample delay

The main limitation of this system is that **every block in a chain adds a one-sample delay in both directions** (the output channel is not affected).
This comes from the implicit one-sample delay of the `~` operator applied to the left-going waves of each block. To keep the blocks balanced, a one-sample delay is also added to the right-going waves.

### Waveguides and string segments

Here is a "more useful" block, the waveguide:

```faust
waveguideFd4(nMax,n) = par(i,2,de.fdelay4(nMax,n)),_;
waveguide(nMax,n) = waveguideFd4(nMax,n);
```

A waveguide is just two delay lines in parallel, plus an "empty" channel for a possible output signal. By default it uses fourth-order Lagrange interpolated fractional delays. In Phausto:

```smalltalk
wg := PhWaveguide new nMax: 1024; n: 100.
wg faustExpression.     "'pm.waveguide(1024, (hslider(...)))'"
```

`nMax` is a **constant**: Faust needs the maximum size of a delay line at compile time, and Phausto writes it as a literal. `n` is a slider, so a Number only sets its initial value. To choose how the delays are interpolated, use `PhWaveguideN` and its `delayType` (`Ud`, `Fd`, `Fd2`, `Fd4`).

One level up, a **string segment** is a waveguide whose length is given in meters instead of samples:

```faust
stringSegment(maxLength,length) = waveguide(nMax,n)
with{ nMax = maxLength : l2s; n = length : l2s/2; };
```

```smalltalk
segment := PhStringSegment new label: 'seg'; maxLength: 3; length: #( 1 0.01 3 0.01 ).
```

As with delays in Faust, the maximum length (`maxLength`, a constant) must be given.

### Terminations

Any model has to resonate somehow. To make it resonate, right-going waves must be sent back as left-going waves, or the other way round. `lTermination` and `rTermination` do this:

- `pm.lTermination(a, b)`: block `b` with a reflection `a` on its **left** side;
- `pm.rTermination(b, a)`: block `b` with a reflection `a` on its **right** side.

`b` is a bidirectional block (possibly a chain) and `a` is a function with one input and one output, given as raw Faust code or as a 1 in / 1 out physical model.
An "ideal" rigid string termination (lossless) is a reflection with a phase inversion, `*(-1)`:

```faust
rStringRigidTermination = rTermination(basicBlock,*(-1));
lStringRigidTermination = lTermination(*(-1),basicBlock);
```

They are both part of the library and of Phausto:

```smalltalk
PhLStringRigidTermination new.     "pm.lStringRigidTermination"
PhRStringRigidTermination new.     "pm.rStringRigidTermination"

"the same, written by hand"
PhLTermination new termination: '*(-1)'; block: PhBasicBlock new.
PhRTermination new block: PhBasicBlock new; termination: '*(-1)'.

"a lossy termination: 5% of the energy is absorbed at each reflection"
PhLTermination new termination: '*(-0.95)'.
```

### Injecting and picking up signals

`in` **injects** a signal anywhere in a chain. In Phausto it is `InLeftRightWave`:

```smalltalk
pluck := PhImpulseExcitation new label: 'pluck'.        "button: pluckTrigger"
foo := PhStringSegment new => (InLeftRightWave new signal: pluck) => PhStringSegment new.
```

Here the pluck is inserted between the two string segments. Typically, the length of one segment would change with the length of the other, to move the point where the virtual string is excited.

`out` works like `in` the other way round: it **bridges** the left-going and right-going waves at a given place in the chain to the output channel. In Phausto it is `OutLeftRightWave`:

```smalltalk
foo := PhStringSegment new
	=> (InLeftRightWave new signal: pluck)
	=> PhStringSegment new
	=> OutLeftRightWave new
	=> PhStringSegment new.
```

Here `out` acts like the pickup of an electric guitar string, and its position can be set independently of the excitation position. (The single-direction versions are `InLeftWave`, `InRightWave`, `OutLeftWave` and `OutRightWave`.)

Finally, **`endChain`** terminates a chain. It blocks the 3 inputs of the block and its first 2 outputs, and keeps only the third output, which most likely carries the sound. The result has 0 inputs and 1 output, a source you can play:

```smalltalk
dsp := (blockA => blockB) endChain stereo asDsp.
```

---

## 2. A simple virtual string

We now have enough pieces to build an **ideal string** with lossless terminations. In other words, it will vibrate forever.

The Faust original:

```faust
idealString(length,pluckPosition,excitation) = endChain(wg)
with{
    maxStringLength = 3;
    lengthTuning = 0.08; // adjusted by hand
    tunedLength = length-lengthTuning;
    nUp = tunedLength*pluckPosition; // upper string segment length
    nDown = tunedLength*(1-pluckPosition); // lower string segment length
    wg = chain(lStringRigidTermination : stringSegment(maxStringLength,nUp) :
    in(excitation) : out : stringSegment(maxStringLength,nDown) :
    rStringRigidTermination); // waveguide chain
};
```

In Phausto, the two segment lengths are computed from the same two sliders. The computations are written as raw Faust code. Two Faust widgets with the same label and the same range are one and the same control, so `strLength` and `strPluckPosition` appear only once in the UI:

```smalltalk
| length pluck tunedLength nUp nDown excitation idealString dsp |
length := 'hslider("strLength", 1, 0.1, 3, 0.01)'.
pluck := 'hslider("strPluckPosition", 0.3, 0.01, 0.99, 0.01)'.
tunedLength := '(' , length , ' - 0.08)'.                  "lengthTuning, adjusted by hand"
nUp := tunedLength , ' * ' , pluck.                       "upper string segment"
nDown := tunedLength , ' * (1 - ' , pluck , ')'.          "lower string segment"

excitation := PhImpulseExcitation new label: 'str'.       "button: strTrigger"

idealString := PhLStringRigidTermination new
	=> (PhStringSegment new maxLength: 3; length: nUp)
	=> (InLeftRightWave new signal: excitation)
	=> OutLeftRightWave new
	=> (PhStringSegment new maxLength: 3; length: nDown)
	=> PhRStringRigidTermination new.

dsp := idealString endChain stereo asDsp.
dsp init.
dsp start.
dsp trig: 'strTrigger'.
dsp setValue: 0.5 parameter: 'strLength'.
dsp trig: 'strTrigger'.
dsp stop.
```

Each element of a chain adds a one-sample delay in both directions, so this string is out of tune and has to be adjusted **by hand** (`lengthTuning`, here 0.08 meters). This is a well-known issue of waveguide physical modeling and is not specific to `chain`. Adding a filter to a waveguide loop is enough to detune the string or tube it implements, because every filter delays the signal it processes.

`idealString` controls both the plucking position and the pickup position, by changing the lengths of the two string segments relative to each other.

This string won't sound very good, because the energy inside it is never dissipated. Normally the simple phase-inverting reflection of `PhLStringRigidTermination` and `PhRStringRigidTermination` would be replaced by some kind of lowpass filter. Try a slightly lossy termination first:

```smalltalk
(PhLTermination new termination: '*(-0.98)')
	=> (PhStringSegment new maxLength: 3; length: nUp)
	=> (InLeftRightWave new signal: excitation)
	=> OutLeftRightWave new
	=> (PhStringSegment new maxLength: 3; length: nDown)
	=> (PhRTermination new termination: '*(-0.98)').
```

The next section is an overview of the higher-level elements of the library and of how to use them.

---

## 3. Overview of the models

Besides the elements we've studied so far, `physmodels.lib` has many higher-level elements (clarinet mouthpiece, violin bridge...) and complete "ready-to-use" instrument models. This section gives an overview of how they are organized and how to use them from Phausto.

### Functions with UI and MIDI support

The highest-level functions of the library end with **`_ui_MIDI`**. They have a graphical interface that follows the Faust MIDI conventions (`freq`, `gain`, `gate`), so they can be played from a MIDI keyboard. In Phausto they are the classes ending in **`MIDI`**, and they take no arguments:

```smalltalk
"guitar_ui_MIDI, polyphonic, played from a MIDI keyboard"
GuitarMIDI new asDspMIDI.
```

One level below are the functions ending with just **`_ui`**, the Phausto classes ending in **`UI`**. They also carry their own UI, but they are not played with MIDI notes. Many physical models are better controlled entirely with continuous parameters.
The clarinet, for example, has both `ClarinetMIDI` (`clarinet_ui_MIDI`) and `PhClarinetUI` (`clarinet_ui`):

- in `PhClarinetUI`, the pressure, the reed stiffness, the length of the tube... are continuous parameters;
- in `ClarinetMIDI`, those parameters come from an envelope generator, itself driven by MIDI parameters (frequency, gain, note on/off).

```smalltalk
dsp := PhClarinetUI new stereo asDsp.
dsp init.
dsp start.
dsp traceAllParams.     "see the names of its built-in controls"
dsp stop.
```

The MIDI functions can be made polyphonic with `asDspMIDI`. This makes sense for some instruments, such as the clarinet (one key = one instrument), but it can break the **physical coherence** of others.
A violin, for example, is polyphonic because of its four strings. A simple model could be a one-string violin made polyphonic this way (`ViolinMIDI` is such a model). It works, but it loses some features of the instrument, such as the sympathetic resonances between the strings or the gestural limits of playing several strings with a single bow. An accurate four-string violin is much harder to control with MIDI than a one-string "polyphonic" one.
And just as in the real world, realistic sounds only come from adjusting the parameters of the model relative to each other while playing (the velocity of the bow, its pressure on the string...). The library doesn't implement such a control system: giving the model accurate parameter values is up to the programmer. For advanced models like this violin, only continuous control of every parameter gives satisfying results.
Controlling physical models is a wide topic, and this tutorial goes no further into it. In Pharo, you can drive the parameters with any UnitGenerator (LFOs, envelopes, Coypu sequences...) instead of sliders.

Some lower-level elements also have a built-in UI and can be combined. In Faust, `clarinet_ui` is a blower connected to a clarinet model:

```faust
clarinet_ui = hgroup("clarinet",blower_ui : clarinetModel_ui);
```

In Phausto the blower is the `pressure` argument of the model:

```smalltalk
(PhClarinetModelUI new pressure: PhBlower_UI new) stereo asDsp.

"or with the plain blower, whose pressure is a button you hold"
clarinet := PhClarinetModel new label: 'cl'; pressure: (PhBlower new label: 'clBlow').
dsp := clarinet stereo asDsp.
dsp init. dsp start.
dsp trig: 'clBlowPressure' for: 2.      "blow for two seconds"
dsp stop.
```

### The three kinds of objects

A class comment always shows the Faust signature, `Faust: pm.xxx(...) (n in / m out)`. It tells you which kind of object you have:

| Kind | in / out | Examples | How to use it |
|---|---|---|---|
| **source** | 0 / 1 | instruments, exciters, `*UI`, `*MIDI`, `PhKarplusStrong`, `PhClarinetModel` | `stereo asDsp`, or as the argument of another object |
| **processor** | 1 / 1 | `PhModeFilter`, `PhModalModel`, bell models, `PhDjembeModel` | `aSignal => aProcessor` |
| **bidirectional block** | 3 / 3 | strings, nuts, bridges, bodies, tubes, mouthpieces, `PhWBell`, `PhWaveguide` | `a => b => c`, then `endChain` |

For processors, `=>` wires the signal into the model's input:

```smalltalk
"a struck German bell"
bell := (PhStrike new trigger: (Pulsen new period: 0.5)) => (PhGermanBellModel new t60: 3).
dsp := bell stereo asDsp.
```

### Organization of the library

The classes follow the sections of `physmodels.lib`:

| Section | Contents | A few Phausto classes |
|---|---|---|
| **Global variables** | useful predefined values (speed of sound, maximum length...) | |
| **Conversion tools** | conversions specific to physical modeling | `PhF2l` (frequency to length), `PhL2f`, `PhL2s` |
| **Bidirectional utilities** | building bidirectional block diagrams | `PhChain`, `PhEndChain`, `InLeftRightWave`, `OutLeftRightWave`, `PhLTermination`, `PhRTermination`, `PhTerminations` |
| **Basic elements** | waveguides, special filters | `PhWaveguide`, `PhStringSegment`, `PhOpenTube`, `PhBridgeFilter`, `PhModeFilter` |
| **String instruments** | strings (steel, nylon...), bridges, guitars | `PhSteelString`, `PhNylonString`, `PhGuitarNuts`, `PhGuitarBridge`, `PhGuitarBody`, `Guitar` |
| **Bowed string instruments** | bows, bridges, violins | `PhViolinBowedString`, `PhViolinBridge`, `PhViolinBody`, `ViolinModel` |
| **Wind instruments** | reeds, mouthpieces, flutes, clarinets, brass | `PhClarinetMouthPiece`, `PhBrassLips`, `PhFluteEmbouchure`, `PhWBell` |
| **Exciters** | pluck generators, blowers | `PhImpulseExcitation`, `PhStrike`, `PhPluckString`, `PhBlower` |
| **Modal percussions** | modal percussion instruments | `Marimba`, `Djembe`, `ChurchBell`, `PhGermanBellModel`, `PhModalModel` |
| **Vocal synthesis** | FOF, source/filter, voice synthesizers | `PhFof` and the formant filters |
| **Misc functions** | everything else (nonlinear filters...) | `PhAllpassNL` |

Our advice for this point is the same as Romain's: explore the library and read how its functions are implemented, to understand how it works and to get ideas. In Phausto, browse the subclasses of `PhPmFunction` and use `faustExpression` to see the Faust code.

---

## 4. Investigating a few models

For each model below there are three parts: the Faust code, the ready-made Phausto class, and the same model **rebuilt from its parts** with `=>`.

### Karplus-Strong

The good old Karplus-Strong (KS) is `pm.ks`:

```faust
ks(length,damping,excitation) = endChain(ksChain)
with{
    maxStringLength = maxLength;
    lengthTuning = 0.05;
    tunedLength = length-lengthTuning;
    refCoef = (1-damping)*0.2+0.8;
    refFilter = ksReflexionFilter*refCoef;
    ksChain = terminations(_,chain(in(excitation) :
    stringSegment(maxStringLength,tunedLength) : out),refFilter);
};
```

This simple string model is one-dimensional, so a single reflection filter absorbs the energy at both terminations. `ksReflexionFilter` is a typical one-zero KS filter. Notice that the pickup is placed near the bridge.

Ready made:

```smalltalk
ks := PhKarplusStrong new label: 'ks'; damping: 0.2.
dsp := ks stereo asDsp.
dsp init. dsp start.
dsp trig: 'ksTrigger'.
dsp setValue: 0.4 parameter: 'ksLength'.
dsp trig: 'ksTrigger'.
dsp stop.
```

From its parts (here with damping 0.3, so `refCoef = 0.7 * 0.2 + 0.8 = 0.94`):

```smalltalk
| excitation ksChain |
excitation := PhImpulseExcitation new label: 'ks'.
ksChain := PhTerminations new
	leftTermination: '_';
	block: ((InLeftRightWave new signal: excitation)
		=> (PhStringSegment new label: 'ks'; maxLength: 3; length: '(hslider("ksLength", 0.8, 0.1, 3, 0.01) - 0.05)')
		=> OutLeftRightWave new);
	rightTermination: '(pm.ksReflexionFilter * 0.94)'.
dsp := ksChain endChain stereo asDsp.
```

The MIDI version is `KarplusStrongMIDI` (`ks_ui_MIDI`).

### Electric guitar

`elecGuitarModel` is a simple electric guitar, without the excitation generator or the audio effects:

```faust
elecGuitarModel(length,pluckPosition,excitation) = endChain(egChain)
with{
  maxStringLength = maxLength;
    lengthTuning = 0.11; // tuned "by hand"
    stringL = length-lengthTuning;
  egChain = chain(elecGuitarNuts :
    openStringPick(stringL,0.05,pluckPosition,excitation) : elecGuitarBridge);
};
```

The model has a single string and is easy to turn into a MIDI instrument. Here `openStringPick` is configured as a steel string and lets you choose the pickup position independently of the excitation position. `elecGuitarNuts` and `elecGuitarBridge` are just reflection filters. The pitch changes with the length of the string (there is no finger model).

Ready made, by length or by frequency:

```smalltalk
PhElecGuitarModel new label: 'eg'.                   "egLength, egPluckPosition, egMute, egTrigger"
ElecGuitar new label: 'eg'; freq: 110.               "freq in Hz, turned into a length by pm.f2l"
```

From its parts:

```smalltalk
string := PhOpenStringPick new label: 'eg'; stiffness: 0.05; length: 0.7.
dsp := (PhElecGuitarNuts new => string => PhElecGuitarBridge new) endChain stereo asDsp.
dsp init. dsp start.
dsp trig: 'egTrigger'.
dsp stop.
```

To play notes instead of lengths, let `PhF2l` turn a frequency slider into the string length:

```smalltalk
string length: (PhF2l new freq: #egFreq).            "slider egFreq, in Hz"
```

The MIDI version is `ElecGuitarMIDI` (`elecGuitar_ui_MIDI`).

### Acoustic guitar

`guitarModel` is an acoustic guitar with a single steel string (the nylon version is `nylonGuitarModel`):

```faust
guitarModel(length,pluckPosition,excitation) = endChain(egChain)
with{
  maxStringLength = maxLength;
    lengthTuning = 0.1; // tuned "by hand"
    stringL = length-lengthTuning;
  egChain = chain(guitarNuts : steelString(stringL,pluckPosition,excitation) :
    guitarBridge : guitarBody : out);
};
```

`guitarBridge` has both a reflectance and a transmittance model, which pass energy on to the body. The body here is a simple filter (`guitarBody`).

Ready made: `PhGuitarModel`, `PhNylonGuitarModel`, or `Guitar` (by frequency). From its parts:

```smalltalk
string := PhSteelString new label: 'str'; length: 0.65.
guitar := PhGuitarNuts new => string => PhGuitarBridge new => PhGuitarBody new => OutLeftRightWave new.
dsp := guitar endChain stereo asDsp.
dsp init. dsp start.

dsp trig: 'strTrigger'.                              "pluck"
dsp setValue: 0.4 parameter: 'strLength'.            "shorter string, higher note"
dsp setValue: 0.8 parameter: 'strPluckPosition'.     "nearer the bridge, brighter"
dsp trig: 'strTrigger'.
dsp stop.
```

Then swap the parts and listen to the difference:

```smalltalk
"nylon string that plucks itself twice a second"
auto := PhNylonString new excitation: (PhImpulseExcitation new trigger: (Pulsen new period: 0.5)).
(PhGuitarNuts new => auto => PhGuitarBridge new => PhGuitarBody new => OutLeftRightWave new) endChain stereo asDsp.

"the electric guitar's terminations on the same string, and no body"
(PhElecGuitarNuts new => PhSteelString new => PhElecGuitarBridge new => OutLeftRightWave new) endChain stereo asDsp.
```

The MIDI versions are `GuitarMIDI` (`guitar_ui_MIDI`) and `NylonGuitarMIDI`.

### Violin

`violinModel` is a single-string bowed string instrument that can be a violin, a cello, a viola...:

```faust
violinModel(stringLength,bowPressure,bowVelocity,bowPosition) = endChain(modelChain)
with{
    stringTuning = 0.08;
    stringL = stringLength-stringTuning;
    modelChain = chain(
        violinNuts :
        violinBowedString(stringL,bowPressure,bowVelocity,bowPosition) :
        violinBridge :
        violinBody :
        out
    );
};
```

`violinBowedString` implements the bow and its interaction with the string. As with the guitars, the pitch changes with the length of the string (no finger model).

Ready made:

```smalltalk
violin := ViolinModel new label: 'vln'.
violin bowVelocity: (LFOTriPos new freq: 0.5).       "bow back and forth"
dsp := violin stereo asDsp.
```

From its parts:

```smalltalk
bowed := PhViolinBowedString new label: 'vln'; stringLength: 0.6.
dsp := (PhViolinNuts new => bowed => PhViolinBridge new => PhViolinBody new => OutLeftRightWave new)
	endChain stereo asDsp.
dsp init. dsp start.
dsp setValue: 0.6 parameter: 'vlnBowVelocity'.
dsp setValue: 0.4 parameter: 'vlnBowPressure'.
dsp stop.
```

The UI and MIDI versions are `PhViolinUI` (`violin_ui`) and `ViolinMIDI` (`violin_ui_MIDI`).

### Clarinet

`clarinetModel` is a simple clarinet: a tube with a mouthpiece on one side and a "bell" on the other:

```faust
clarinetModel(tubeLength,pressure,reedStiffness,bellOpening) = endChain(modelChain)
with{
    lengthTuning = 0.05; // empirical adjustment of the tuning of the tube
    maxTubeLength = maxLength;
    tunedLength = tubeLength/2-lengthTuning; // not really sure why we had to shift octave here
    modelChain =
        chain(
            clarinetMouthPiece(reedStiffness,pressure) :
            openTube(maxTubeLength,tunedLength) :
            wBell(bellOpening) : out
        );
};
```

As in all the models above, the pitch changes with the length of the tube (no tone-hole model). `clarinetMouthPiece` implements the mouthpiece and its interaction with the rest of the instrument.

Ready made:

```smalltalk
clarinet := PhClarinetModel new label: 'cl'; pressure: (PhBlower new label: 'clBlow').
```

From its parts (tube length 0.5, so `0.5 / 2 - 0.05 = 0.2`):

```smalltalk
mouth := PhClarinetMouthPiece new label: 'cl'.        "clReedStiffness, clPressure"
tube := PhOpenTube new label: 'cl'; length: 0.2.
dsp := (mouth => tube => (PhWBell new label: 'cl') => OutLeftRightWave new) endChain stereo asDsp.
dsp init. dsp start.
dsp setValue: 0.8 parameter: 'clPressure'.
dsp setValue: 0.15 parameter: 'clLength'.
dsp stop.
```

The UI and MIDI versions are `PhClarinetUI` (`clarinet_ui`) and `ClarinetMIDI` (`clarinet_ui_MIDI`).

### Brass and flute

The brass model (`brassModel`) and the flute model (`fluteModel`) work much like the clarinet:

```faust
brassModel(tubeLength,lipsTension,mute,pressure) = endChain(brassChain)
with{
  maxTubeLength = maxLength;
  lengthTuning = 0; // Not that important for that one because of lips tension
  tunedLength = tubeLength + lengthTuning;
  brassChain = chain(brassLips(tunedLength,lipsTension,pressure) : openTube(maxTubeLength,tunedLength) : wBell(mute) : out);
};

fluteModel(tubeLength,mouthPosition,pressure) = endChain(fluteChain) : fi.dcblocker
with{
  maxTubeLength = maxLength;
  tubeTuning = 0.27; // set "by hand"
  tLength = tubeLength+tubeTuning; // global tube length
  embouchurePos = 0.27 + (mouthPosition-0.5)*0.4; // position of the embouchure on the tube
  tted = tLength*embouchurePos; // head to embouchure distance
  eted = tLength*(1-embouchurePos); // embouchure to foot distance
  fluteChain = chain(fluteHead : openTube(maxTubeLength,tted) : fluteEmbouchure(pressure) : openTube(maxTubeLength,eted) : fluteFoot : out);
};
```

Ready made: `PhBrassModel` (`tubeLength`, `lipsTension`, `mute`, `pressure`) and `FluteModel` (`tubeLength`, `mouthPosition`, `pressure`).

The brass from its parts. The lips and the tube must have the same length, so both read the same slider, written once as raw Faust:

```smalltalk
| length lips |
length := 'hslider("brLength", 0.8, 0.1, 1.1, 0.01)'.
lips := PhBrassLips new label: 'br'; tubeLength: length.     "brLipsTension, brPressure"
dsp := (lips
	=> (PhOpenTube new length: length)
	=> (PhWBell new label: 'br')                              "brOpening: the mute"
	=> OutLeftRightWave new) endChain stereo asDsp.
```

The flute from its parts, with the mouth in the middle (`mouthPosition = 0.5`, so `embouchurePos = 0.27`) and a 0.5 m tube (`tLength = 0.77`):

```smalltalk
| tted eted flute |
tted := 0.77 * 0.27.          "head to embouchure"
eted := 0.77 * (1 - 0.27).    "embouchure to foot"
flute := PhFluteHead new
	=> (PhOpenTube new length: tted)
	=> (PhFluteEmbouchure new label: 'fl')                    "flPressure"
	=> (PhOpenTube new length: eted)
	=> PhFluteFoot new
	=> OutLeftRightWave new.
dsp := (flute endChain => DcBlocker new) stereo asDsp.
```

The UI and MIDI versions are `PhBrassUI`, `BrassMIDI`, `PhFluteUI` and `FluteMIDI`.

---

## 5. Things to know

- **`=>`, not `:`**, between bidirectional blocks (see section 1).
- **Constants stay constants.** Delay sizes (`maxLength`, `nMax`), numbers of modes, and lists are written into the Faust code as literals, so libfaust knows them at compile time.
- **Labels.** Widgets are named `label , 'Argument'`. The `excitation` of a model shares its parent's label (`PhSteelString new label: 'str'` gives `strTrigger`), the name Coypu's Phausto performer plays. Two widgets with the same name and the same range are a single control.
- **Don't keep `PhBox`es.** A box only lives in the libfaust context it was created in, and `asDsp` destroys that context. Printing or reusing a stored box after an `asDsp` crashes the VM. Pass UnitGenerators, Numbers or Strings to physical models; they are turned into boxes only when the code is written. A `stereo` result is a box, so use it for one `asDsp` only.
- **Tuning by hand.** Every block in a chain adds one sample of delay in each direction, so home-made instruments need an empirical `lengthTuning`, just like the models in the library.

---

*Original text and `physmodels.lib`: Romain Michon. Phausto port and adaptation: the Phausto contributors.*
