# Scope

This page is about gain control, including automatic gain control, of the various radio hardware one might use, as well as processing within `rtl_433`.   It assumes a basic command of the concept of gain, and of dB, but does not assume familiarity with the block diagram and receiver operating theory of any particular hardware.

This page is very much a work in progress and quite unbaked.  So far, it doesn't really attempt to discuss direct-sampling mode, or other than RTL-SDR.

# RTL-SDR dongles

An RTL-SDR dongle contains a tuner chip and a Realtek RTL2832U, more or less by definition.

An important difference is which tuner is used, particularly for this discussion.

For now, we focus on the R820T and R820T2.  \todo Expand

## librtlsdr

There is a library `librtlsdr`, and there are multiple versions of this library; those choosing to run old software ("LTS") might not have an up-to-date version.  This page presumes that you have 2.0.1 from 
https://osmocom.org/projects/rtl-sdr/wiki or equivalent..

## \todo Add link to block diagrams.

## gain distribution

There is a gain stage in the tuner and also one in the RTL2832.  There is confusion about which stage is being talked about when one says "AGC" or fixed gain.

\todo Explain "digital AGC".

https://github.com/merbanan/rtl_433/issues/1749


## software AGC

https://www.rtl-sdr.com/a-software-based-vga-agc-implementation-for-the-rtl-sdr/
https://github.com/wizardyesterday/RtlSdrDiags/blob/master/doc/agcResearch/README.txt

\todo Discuss.

# radios used via SoapySDR

\todo Write!

# rtl_433 switches

## `-Y autolevel`

\halfbaked This seems to be about detection code running on IQ samples, where it does not insist on signals being nearly full scale, by finding the thresholds dynamically.  \todo Explain this for real when clear!

## `-g N`

See https://triq.org/rtl_433/OPERATION.html#input-gain

For RTL-SDR, 0 for automatic gain, other values for specific gains.
\todo Explain which part in a dongle this applies to.

## `-t digital_agc=1`

\todo Figure out what gain stage this affects, and how.


