- [Save to WAV](http://stackoverflow.com/questions/17982468/naudio-record-sound-from-microphone-then-save)
- [c# - Storing a wav file in an array - Stack Overflow](http://stackoverflow.com/questions/15419446/storing-a-wav-file-in-an-array)
- [Extreme Realtime Music Visualizer - CodeProject](http://www.codeproject.com/Articles/889410/Extreme-Realtime-Music-Visualizer)
- [WAV Format](http://soundfile.sapp.org/doc/WaveFormat/)
- [How to Draw Waveform While Recording Using NAudio and WPF | Assemble Force](http://www.assembleforce.com/2012-07/how-to-draw-waveform-while-recording-using-naudio-and-wpf.h)
- [.net - Microphone buffer in NAudio C# - Stack Overflow](http://stackoverflow.com/questions/13248500/microphone-buffer-in-naudio-c-sharp)
- [sampling - Audio samples per second? - Stack Overflow](http://stackoverflow.com/questions/5017367/audio-samples-per-second)

# Some notes on audio vis 
As a visualizer plays a song file, it reads the audio data in very short time slices (usually less than 20 milliseconds). The visualizer does a Fourier transform on each slice, extracting the frequency components, and updates the visual display using the frequency information.

How the visual display is updated in response to the frequency info is up to the programmer. Generally, the graphics methods have to be extremely fast and lightweight in order to update the visuals in time with the music (and not bog down the PC). In the early days (and still), visualizers often modified the color palette in Windows directly to achieve some pretty cool effects.

One characteristic of frequency-component-based visualizers is that they don't often seem to respond to the "beats" of music (like percussion hits, for example) very well. More interesting and responsive visualizers can be written that combine the frequency-domain information with an awareness of "spikes" in the audio that often correspond to percussion hits.

## Help
- `Form1()` - called when Form1 Created
- `Form1_Load()` - called when Loaded (don't use this)

---
Младший значащий разряд (МЗР)
Least significant bit (LSB)
Минимальное входное напряжение разрешаемое АЦП. Для АЦП с числом N значащих разрядов в выходном регистре значение МЗР равно отношению максимального размаха входного напряжения АЦП к 2N. Измеряется в [В]