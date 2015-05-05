## Anti-Aliasing Filters
The ADC inputs have anti aliasing filters used to restrict the bandwidth of the input signal to satisfy the sampling theorem. From what we can tell the 12-bit ADC on the STM can sample up to like 6Ms/s in interleaved mode. To verify this it we need to do some testing.  We decided to take a conservative approach and set the Nyquist frequency to 22 kHz.

A Sallen-Key active low pass filter topology was decided for the filter.  This filter is a simple second order filter with a flat passband, and provides 18dB/octave attenuation.  

The filter was designed using this online tool:
* http://sim.okawa-denshi.jp/en/OPseikiLowkeisan.htm
