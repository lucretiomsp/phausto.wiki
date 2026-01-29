```Smalltalk
"we need a #freq a #gain and a #gate parameter to create a  MIDI patch"
synth := (PulseOsc new freq: #freq ; uLevel: #gain ) => (ADSREnv new trigger: #gate )
dsp := synth  stereo asDsp.
dsp init; start.
dsp := SineOsc new stereo asDsp .
dsp stop.
dsp displayUI. 
dsp traceAllParams .

myPatch := CmajorMIDIPatch new name: 'Pulser'; dsp: dsp.
myPatch export.


bg := CmajorBackground new image: 'metalEnclosure.png' ; size: 600@300.

knob := CmajorKnob new image: 'knob1.png'; name: 'PulseOscDuty'; position: 30@60; size: 140@140.
fader := CmajorFader new image: 'faderBg.png'; thumbImage: 'faderThumb.png' ; name: 'ADSREnvRelease'; position: 290@60; size: 60@140.

view := CmajorView new size: 600@300 ; backgroundImage: bg.
view knobs add: knob.
view faders add: fader.

view addTo: myPatch.

view open.

```