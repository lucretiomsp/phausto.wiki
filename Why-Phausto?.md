# Why Phausto

Phausto is a DSL and a library that package that embeds the Faust DSP compiler into the Pharo IDE. It lets you design, test and export audio plugins from a single live environment.

## From prototype to plugin in one place

Build your DSP graph as Pharo objects. Inspect and modify it at runtime. Export it as a standalone JUCE or Bela plugin. No context switching between languages, no manual C++ glue, no separate build toolchain.

## Faust performance, Smalltalk expressiveness

Under the hood, the Faust compiler produces optimized C++ with autovectorization. The API you write against is pure Smalltalk: composable, subclassable, testable with SUnit. You get sample-accurate DSP without leaving the comfort of a high-level object-oriented language.

## A live environment, not a text editor

Pharo gives you a debugger, object inspector, refactoring tools and a test runner out of the box. You can halt inside your DSP graph, inspect signal flow, tweak a parameter and resume without restarting anything. The feedback loop between idea and sound is immediate.

## Real, deployable plugin output

Phausto does not stop at prototyping. It generates actual VST/AU plugins via JUCE and native Bela binaries. What you prototype is what you ship. The same code that runs in your Pharo image becomes the code inside the compiled plugin.

## Metadata as code

UI widget metadata (MIDI mappings, sensor bindings, styles, units, tooltips) is expressed as regular Pharo messages on widget objects:

```smalltalk
slider meta unit: 'Hz'.
slider meta style: 'knob'.
slider meta midiCtrl: 74.
```

At export time, everything serializes to the Faust label format automatically. No hand-editing of strings, no separate configuration files.

## Composable DSP

Unit generators compose with arithmetic operators (`+`, `*`) and signal routing (`,`). Complex instruments are built by wiring small, testable pieces together:

```smalltalk
osc := PhSineOsc new freq: 440.
gain := PhHSlider new label: 'vol'; min: 0; max: 1.
synth := osc * gain.
```

Each piece can be tested, inspected and reused independently.

## Open and extensible

Everything is open source. The object model is yours to extend: new unit generators, new export targets, new metadata builders. Phausto follows Pharo conventions, so contributions look like regular Smalltalk packages and integrate with the existing ecosystem (Iceberg, Metacello, CI).

Visual plugin design with Bloc

Phausto's plugin UIs are built with Bloc, Pharo's GPU-accelerated graphics framework. You design your plugin interface as live Bloc elements (sliders, knobs, buttons, panels), see them rendered in real time inside the Pharo image, and the same component tree exports to JUCE via JiBloc. No mockups, no separate UI toolkit to learn. The plugin looks the way it looked on screen while you were building it.

CoypuIDE: a creative coding workbench

Phausto integrates with CoypuIDE, a live-coding environment built on Bloc and Toplo. It provides a filterable class browser, fader and knob panels, scrollable control grids, and pattern sequencing via Coypu's Tidal-style mini-notation. You can live-code patterns, route them into Phausto DSP graphs, and hear the result instantly. The IDE itself is extensible, built from the same widget toolkit your plugins use.