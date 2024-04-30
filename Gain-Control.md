# Scope

This page is about gain control, including automatic gain control, of the various radio hardware one might use, as well as processing within `rtl_433`.   It assumes a basic command of the concept of gain, and of dB, but does not assume familiarity with the block diagram and receiver operating theory of any particular hardware.

This page is very much a work in progress and quite unbaked.  So far, it doesn't really attempt to discuss direct-sampling mode.

# rtl-sdr dongles

An rtl-sdr dongle contains a tuner chip and a Realtek RTL2832U, more or less by definition.

An important difference is which tuner is used, particularly for this discussion.

For now, we focus on the R820T and R820T2.  \todo Expand

## librtlsdr

There is a library `librtlsdr`, and there are multiple versions of this library; those choosing to run old software ("LTS") might not have an up-to-date version.  This page presumes that you have 2.0.1 from 
https://osmocom.org/projects/rtl-sdr/wiki or equivalent..

## \todo Add link to block diagrams.

## gain distribution

\halfbaked  Apparently there is a gain stage in the tuner and also later.

\todo Explain "digital AGC".

# radios used via SoapySDR

\todo Write!

# rtl_433 internal

## `-Y autolevel`

## `-Y magest`

## `-g N`
