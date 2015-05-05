## Anti-Aliasing Filters
The ADC inputs have anti aliasing filters used to restrict the bandwidth of the input signal to satisfy the [sampling theorem](http://en.wikipedia.org/wiki/Nyquist%E2%80%93Shannon_sampling_theorem). From what we can tell the 12-bit ADC on the STM can sample up to like 6Ms/s in interleaved mode. Unfortunately due to time constraints we were not able to appropriately test and verify our sample rate for v1.  

We decided to take a conservative approach and set the Nyquist frequency to 22 kHz and oversample the analog input.  This allows us to relax the constraints of the anti-aliasing filter which in turn will reduce cost.

A [Sallen-Key](http://en.wikipedia.org/wiki/Sallen%E2%80%93Key_topology) LPF topology was selected for our anti-aliasing filter. This filter type is a simple 2nd order active filter that provides a flat passband, 18dB/octive attenuation and because it is an active filter "infinite" input impedance (reduces the need for TVS diodes for ESD protection).

The filter was designed using this online tool:
* http://sim.okawa-denshi.jp/en/OPseikiLowkeisan.htm
