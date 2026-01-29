For best results, we strongly recommend using .aiff or .wav files encoded as:

16-bit

44,100 Hz (44.1 kHz)

when working with the Phausto Sampler (e.g. TpSampler).

⚠️ Important notes

If your audio files contain metadata, the underlying _libsndfile_ library may fail to read them correctly, which can result in silence (no sound output).

Mismatched sample rates can cause incorrect playback speed and pitch.

🔧 Converting your files

You can use a [free online audio converter](https://online-audio-converter.com/) to prepare your samples.
Make sure to check the advanced settings and explicitly set:

Sample rate: 44,100 Hz

Bit depth: 16-bit


Keeping your files in this format will ensure reliable playback and accurate timing inside Phausto.