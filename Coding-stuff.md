I'm looking for audio processing libraries for java/android:

https://github.com/JorenSix/TarsosDSP - looks promising
http://jmathstudio.sourceforge.net - not so sure about this, seems mostly focused on images
http://www.beadsproject.net/ - doesn't explicitly have android support, but some searching turns up ways people have gotten it working, sorta.
https://github.com/libgdx/libgdx/blob/0.9.9/extensions/gdx-audio/src/com/badlogic/gdx/audio/analysis/KissFFT.java - If all we really need is an efficient fft implementation with a java wrapper.

That seems to be about it, except for some abandoned, mostly academic-focused libraries.
Joe, from what you know about signal processing, does TarsosDSP look like a possibility for what we want to do?

One thing I thought of that I haven't figured out a solution to: Tablet/phone audio jacks only ever have a mono input channel.  Since relaying stations would always have two mics, how can we get two channels of audio into the device?  If we can't, how do we discriminate between two discrete messages that might be incoming from two stations at once?  Would the network only allow a single device to talk at a time?  If so, how do we avoid collisions between devices that can't hear each other directly?