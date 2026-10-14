# Talk script: Instrument Prototyping at the Speed of Phausto

## Instrument Prototyping at the Speed of Phausto

Hi everyone thanks for being here today ! This talk is about instrument prototyping at the speed of Phausto. In other words: what happens when building an instrument is almost C++ free?

## About me

Ciao! I'm Domenico Cipriani, also known as Lucretio. For twenty years I've been DJing, performing around the world and making records.

I'm a computer music researcher in the Evref team at Inria, and a plugin developer for Soft Computing. And I build Phausto and Coypu, both in Pharo.

## Agenda

Here's the plan. First: why bother? Then: from Pharo to an audio plugin. Then the current limitations. And finally, licensing.

## Writing good modern C++ is hard and daunting

So, why bother? Writing good, modern C++ is hard and daunting. JUCE makes our lives much easier! But C++ still keeps a lot of people out: sound artists and producers, beginners and young developers, and creative coders.

## Polyphony matters

Here’s my advice: polyphony matters. To build your plugins with Phausto, learn three languages, if you don’t know them yet.

First, Pharo. There’s a seven-week MOOC, but if you’re keen you can probably finish it in three.

Then Faust. Two hours of Romain Michon’s CCRMA workshop will get you started, and there are lots of tutorials.

Finally, C++. That’s the hard one. You have two great books by Bjarne Stroustrup, plenty of ADC talks, and the grat AudioDeveloper YouTube channel by Joshua Hodge. Once you’ve chewed through some decent modern C++, you can take your Phausto-generated plugins to a higher level.


## Become a scuba audio developer

You'll become a true scuba audio developer, diving from the surface down to the seabed.

At the surface, Pharo: higher abstractions, a great place to apply design patterns, and an IDE that feels like a safe place to stay.

In the middle, Faust: functional programming, with functions wired as circuits. And more than a thousand ready-made DSP functions, thanks to Yann Orlarey, Julius Smith, Stéphane Letz, Romain Michon and David Braun.

And down on the seabed, C++: close to the hardware, and fast. Its performance is, of course, unbeatable. So why not combine them all?

## Prototype in Pharo, build with JUCE

In short: prototype in Pharo, build with JUCE. And no CMake migraines: the CMake file even fetches JUCE for you.

## Phausto2JUCE exporter

That's what the Phausto2JUCE exporter does. You design a DSP in Pharo. You hear it, and you tweak it. You design the UI. Then you export it to a JUCE plugin project. You get the C++ files, a CMake file and a .jucer file. And you just build it.


## What you got

So what do you get? FaustEffect.h, or FaustMonoSynth.h for a synth: your DSP as one self-contained C++ class, thanks to Faust's architecture files. Thanks again, Romain!

PhaustoParams.h: the whole AudioProcessorValueTreeState layout in a single header, with every parameter already named.

Then PluginProcessor and PluginEditor, header and source: a JUCE AudioProcessor with all its entry points, and a default editor already attached to every parameter, ready to swap for your custom widgets.

Plus a CMakeLists.txt and a .jucer file. Nothing to worry about.

## Does this still make sense in the AI bubble?

Now that I've introduced you to the thing, a question. Does this still make sense, in the AI bubble we're living in? Well, I think so.

## Of course you can ask an LLM

Of course, you can ask an LLM to write you an Oberheim-style filter, mangling a pitch shifter and a void reverb, gritted into a bitcrusher. But how many iterations will it take? How many tokens? How many dollars? And most of all: is that fun?

## Audio development needs ear feedback

And most of all, Audio development needs ear feedback: fine parameter tweaking, sweet spots, magic numbers. Phausto lets you step into the prototyping loop, by ear, before the final build. So let me show you the pieces.

## What is Pharo?

First, Pharo: a pure object-oriented programming language and a powerful environment, focused on simplicity and immediate feedback. It's a Smalltalk, dynamically typed, running on a virtual machine with a JIT compiler. And it's FLOSS: free, libre and open source, under MIT license.

Everything is an object, even the IDE, and the IDE is live: you change code while it runs, no restart. Here you see it at work: a playground running Phausto code, the code browser, an inspector, the debugger, and a UI with faders, all live in the same image.

## What is Faust?

Then Faust: a functional programming language for sound synthesis and audio processing, created at the GRAME-CNCM research department in Lyon. One of its key features is a block-diagram-oriented syntax, which makes it easy to build synthesisers and effects in a modular way. You combine blocks with five operators: sequence, parallel, split, merge and recursion.

This is the Faust IDE, running in the browser: on top, the code of Tapiir, a multi-tap delay, and below, its block diagram.

The core of Faust is its compiler. It translates any Faust DSP specification into a wide range of general-purpose languages: C++, WebAssembly, Rust and more. And architecture files drop the same DSP into JUCE, into Bela, or into a web page.

In this sense, Faust can be seen as an alternative to C++, but much simpler and more intuitive to learn.

## What is Phausto?

Phausto is a Pharo library and API for sound generation and DSP programming, with a Faust compiler embedded inside. Your DSP is compiled on the fly, and you hear it immediately. And with CoypuIDE, Phausto automatically generates a user interface for every parameter your DSP exposes, so you can tweak it while it plays.

The Faust libraries are right there, as well-documented classes and methods. And Phausto takes advantage of Pharo's concise and iconic syntax, its reflective environment, and how easy it is to write reusable code.

Unit generators are objects, and you patch them with the ChucK operator, our nod to the creators of ChucK. When you like what you hear, one message exports it to JUCE, as an effect, a mono synth or a poly synth. Phausto also exports to Bela and Cmajor.

Let's see it with two examples.

## Example 1: a synth

First example: a super simple synth, just an oscillator and an envelope. 
The ChucK operator patches the oscillator into the envelope, we multiply by the gain, and make it stereo. init compiles it, and I can already play it and tweak it, by ear.

Then one message: export2JuceWithName, SqrSynth, as a mono synth. Notice the names: freq, gate and gain

## Example 2: an effect

Second example: an effect. One line patches three unit generators: an Oberheim bandpass filter, a pitch shifter, and GreyHole, a reverb with a dry/wet control. Yes, it's the Oberheim filter, the pitch shifter and the void reverb.

stereo asDsp turns the chain into a DSP, and this time the type is PhEffectPluginType: audio in, audio out, no MIDI. .

## The Faust DSP header

So what did we just get? First, the Faust header. libfaust writes it straight from Pharo, with Faust's minimal architecture: one self-contained C++ class called mydsp.

prepareToPlay calls init, processBlock calls compute, and buildUserInterface tells the processor about every slider and button the DSP declares.



## The generated process block

Let's take a look inside the audio processor definition'

First, MIDI. For every note on, we call setParamValue on fUI three times: the note number becomes a frequency in hertz, the velocity becomes the gain, and the gate goes to one. A note off on the same note closes the gate. That's a mono synth, last note wins.

Then processBlock. Handle the MIDI, push the parameters from the APVTS, again with setParamValue, and call fDSP.compute on the buffer. That's it.

So the whole plugin talks to the DSP in exactly two ways: setParamValue to change its parameters, and compute to get the sound. Everything inside compute, the oscillators, the filters, the envelopes, is written by the Faust compiler, not by me and not by you. No allocations, no locks, no surprises on the audio thread: the compiler guarantees it. You don't have to worry about what happens inside the DSP. You already heard it in Pharo, and the C++ does exactly the same thing.

## PhaustoParams.h

Then PhaustoParams.h. It's generated from the JSON description of the Faust DSP, and it's the single source of truth: one table of descriptors, with the id, the Faust path, the label, the range, the default, the step, and whether it's a toggle.

The AudioProcessor ValueTreeState layout is built from this table, the processor pushes the values into Faust from this table at every block, and the default editor builds its sliders and toggles, with their attachments, from the same table. So they can't drift apart.

.Want your own widgets? Attach them to the same ids.


## Current limitations

Today, custom widgets still need hand-written C++ and JUCE components. You do get a default editor, with a slider or a toggle for every parameter, but anything custom is C++.

By November 9th, for our workshop at ADC in Bristol, you'll be able to sketch the UI in Pharo with JuBloc, and export it too.

## Licensing

I went through the Faust libraries function by function: 1,175 documented functions. 1,090 compile to code you can license as you want. 38 are copyleft. 47 state no license at all.

Faust copies the code of every library function you use into your C++, so their licenses come with it. For the 1,090, that’s fine: GRAME’s exception makes the generated code yours, and MIT and STK only ask you to keep their copyright notice. You can sell your plugin closed source.

Copyleft is different. With one GPL compressor inside, you can still sell your plugin, but every buyer gets the complete source and can share it, even for free. That’s fine for open source, not for a closed commercial plugin. LGPL without the exception is no better, because Faust inlines everything into one class.

Which functions? Mostly compressors, plus two reverbs, vital_rev and kb_rom_rev1. compressor_mono and the 1176 limiters are fine. Watch the demos: greyhole_demo is GPL, greyhole itself is MIT.

Of Phausto’s 276 wrapped functions, only 8 pull in GPL code. Before you ship, check the faustlibraries repo, or the metadata in your exported header.

## See you in Bristol!

If you want to try it hands-on, join our workshop at ADC in Bristol, on November 9th, it's going to be fun Thank you, and see you in Bristol!
