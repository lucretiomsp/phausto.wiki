<html><head></head><body><h1>Phausto2JUCE exporter</h1>
<p>Exports a DSP designed in Phausto (Pharo) to a ready-to-build JUCE plugin project: C++ sources, a <code>CMakeLists.txt</code> and a <code>.jucer</code> file.</p>
<h2>Workflow</h2>
<ol>
<li>Design the DSP in Pharo with Phausto unit generators.</li>
<li>Compile it with <code>init</code> and listen to it; tweak parameters live in the UI that CoypuIDE generates for every exposed parameter.</li>
<li>Export it with one message.</li>
<li>Build it with CMake. The CMake file fetches JUCE itself.</li>
</ol>
<h2>Export API</h2>
<pre><code class="language-smalltalk">dsp export2JuceWithName: 'MyEffect' type: PhEffectPluginType new.
</code></pre>

Type | Plugin
-- | --
PhEffectPluginType new | Audio effect (no MIDI)
PhMonoSynthPluginType new | Mono instrument (MIDI in)
PhPolySynthPluginType new | Poly instrument (MIDI in)


<p>LGPL without the exception requires that users can relink a modified version of that code; since Faust inlines everything into one class, that means distributing source or object files.</p>
<p><code>co.compressor_mono</code>, <code>co.compressor_stereo</code> and <code>co.limiter_1176_R4_*</code> are free to license.</p>
<p>Phausto's unit generators wrap 276 Faust functions; 8 pull in GPL-3.0-only code: <code>co.peak_compression_gain_mono</code>, <code>co.peak_compression_gain_mono_db</code>, <code>co.RMS_compression_gain_mono</code>, <code>co.RMS_compression_gain_mono_db</code>, <code>co.ratio2strength</code>, <code>co.strength2ratio</code>, <code>dm.vital_rev_demo</code>, <code>dm.kb_rom_rev1_demo</code>.</p>
<p>Check a plugin before shipping:</p>
<pre><code class="language-sh">grep ':license' Source/FaustEffect.h
</code></pre>
<p>A function with no line falls under its library's default license. Licenses per function: https://github.com/grame-cncm/faustlibraries</p></body></html>