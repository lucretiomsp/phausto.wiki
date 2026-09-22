<html><head></head><body><h1>Polyphony in Phausto</h1>
<h2>Why monosynth first</h2>
<p>A monosynth is a single Faust DSP graph instantiated once: one <code>DSP</code> object, a flat parameter set, one audio callback. It is the simplest topology that proves the full Phausto pipeline (DSP definition, parameter binding, UI, and eventually C++ export) end to end. No voice allocation, no per-voice state cloning, no note stealing.</p>
<h2>From mono to poly</h2>
<p>Polyphony is a <strong>deployment topology</strong>, not a different DSP. The oscillator/filter/envelope graph is the same whether it runs as one voice or sixty-four. This means polyphony does not belong in a parallel class hierarchy (no <code>PhPolySynthType</code> alongside the mono one). That would duplicate every DSP definition for poly use, which is the kind of inheritance-for-configuration smell that the Decorator pattern exists to avoid.</p>
<p>Instead, polyphony is implemented as a <strong>Decorator</strong> that wraps any existing mono DSP factory and stamps out N independent copies.</p>
<h2>Architecture</h2>
<p>Three classes, each with a single responsibility.</p>
<h3>PhVoice</h3>
<p>Wraps one <code>DSP</code> instance and tracks its state: current note, velocity, gate, audio level, and a date counter used for voice-stealing decisions.</p>
<p>Key selectors:</p>
<ul>
<li><code>keyOnNote:velocity:date:</code> sets <code>freq</code>, <code>gate</code>, and <code>gain</code> on the underlying <code>DSP</code> via <code>setValue:parameter:</code>, following the standard Faust polyphonic convention.</li>
<li><code>keyOff</code> sets <code>gate</code> to <code>0.0</code> and releases the voice.</li>
<li><code>isFree</code> returns true when the voice has no active note and its audio level has dropped below -90 dB (<code>0.00003162</code>).</li>
<li><code>computeInto:count:</code> delegates to the <code>DSP</code> instance's <code>compute</code> and measures the output RMS to update the level.</li>
<li><code>midiToFreq:</code> converts a MIDI note number to Hz (<code>440 * 2^((note - 69) / 12)</code>).</li>
</ul>
<h3>PhStealingPolicy (Strategy pattern)</h3>
<p>Defines how to pick a voice to recycle when all voices are busy. Subclasses override <code>stealFrom:</code> to implement different policies.</p>
<p><strong>PhStealingPolicy</strong> (default): steal the oldest voice regardless of state.</p>
<p><strong>PhOldestReleaseSteal</strong>: prefer the oldest released voice (gate off, still ringing out). If no released voices exist, fall back to the oldest playing voice. This avoids cutting notes that are still being held.</p>
<p>Additional policies (round-robin, quietest voice, same-note retrigger) can be added as subclasses without touching the allocator.</p>
<h3>PhPolyVoiceAllocator (Decorator pattern)</h3>
<p>The main entry point. Wraps an existing <code>DSP</code> factory and manages N voices.</p>
<p>Key selectors:</p>
<ul>
<li><code>initializeWithFactory:voiceCount:</code> calls <code>createDSPInstance</code> on the <strong>same factory</strong> N times. Each instance is an independent voice with its own parameter state.</li>
<li><code>keyOnNote:velocity:</code> finds a free voice (or steals one via the current <code>PhStealingPolicy</code>) and triggers it.</li>
<li><code>keyOffNote:</code> finds the voice playing that pitch and releases it.</li>
<li><code>compute:into:</code> clears the output buffer, computes all active voices, and sums their outputs.</li>
<li><code>playNote:velocity:for:</code> provides non-blocking note playback. It triggers the note immediately and forks a process that waits the specified duration before sending key-off. This allows overlapping note lifetimes, which is the whole point of polyphony.</li>
<li><code>allNotesOff</code> releases every voice.</li>
</ul>
<h2>No extra FFI needed</h2>
<p>The existing Phausto FFI surface is sufficient. A <code>DSP</code> factory can already stamp out multiple independent instances via <code>createDSPInstance</code>. Each instance has its own state, so voice allocation, note stealing, and audio mixing are all implemented in Smalltalk. The C++ <code>dsp_poly</code> / <code>mydsp_poly</code> wrappers in Faust's architecture headers do the same thing at the C++ level; we replicate their logic in Pharo instead of wrapping them via FFI. This keeps the Decorator fully inspectable and testable inside the image.</p>
<h2>Faust voice convention</h2>
<p>Faust's polyphonic architecture expects three special parameter paths per voice:</p>

Path suffix | Role | Value
-- | -- | --
/freq (or /key) | Pitch | Hz (or raw MIDI note)
/gain (or /vel, /velocity) | Velocity | 0.0 to 1.0 (or raw 0 to 127)
/gate | Note on/off | 1.0 (on) or 0.0 (off)

</body></html>