# Fourier Transform Libraries

The library contains a class named `FastFourierTransform` That is able to perform forward and
inverse digital Fourier transforms with a number of different variations.

A digital Fourier transform takes a sequence of input samples, assumed to be periodically spaced,
and generates a different sequence of samples that represent the frequency and phase spectrum
of that waveform. Hence for example, a sequence of input samples that represent a sine wave at
100Hz will generate a set of output samples where there is a strong single large amplitude sample
at the position corresponding to 100Hz, but all the other frequency samples are vanishingly
small.

Performing a direct digital Fourier transform is computationally expensive, with the number of
calculations that have to be performed rising in proportion to the square of the number of
samples involved. This library imposes a few sinple constraints onto the input sample sequences,
and implements an algorithm called the Fast Fourier Transform (FFT), whose calculation complexity
rises at a rate proportional to N * log(N). The constraint is a simple one to live with, namely 
that there should be a power of two input samples fed to the transform.

There is much literature available describing the FFT. A good starting point is the
[Wikipedia entry](https://en.wikipedia.org/wiki/Fast_Fourier_transform). For the double-length
sample-set transform implemented in this library, a good reference is to be found
[here](https://flylib.com/books/en/2.729.1/efficiently_performing_the_fft_of_real_sequences.html).

A fast Fourier transform takes a set of N complex input samples (where complex describes samples
with a real and imaginary part, impying the samples have both an amplitude and phase), and transforms
them into a set of N output frequency samples, also complex so that they can represent the amplitude
and phase of each frequency component that make up the time domain sequence. NOte though that only the
lowest N/2 + 1 frequency domain samples are useful, as the upper N/2 - 1 are complex conjugates of
the lower samples. In practice, frequency domain sample 0 is the DC component in the waveform (the
average value), frequency sample N/2 represents the amplitude and phase of the frequency that equals
the Nyquist limit (half the sampling rate), and samples 1 to N/2 - 1 represent the actual useful
spectral components of the waveform. Hence for an N-point input we are only interested in N/2 + 1
frequency domain samples coming out of the transform.

In practice, input sequences usually have scalar values rather than complex values, so the imaginary
parts of the input samples are typically all set to zero. THis is the reason why the upper half of
the output frequency samples are all complex conjugates of their lower half samples.
However, it is possible to take 2N scalar input
samples, put half of them into the real parts of the complex inputs, and half into the imaginary
parts, and perform an N-point transform to achieve a 2*N sample output in the frequency domain. As
with the conventional FFT, only N+1 of these samples are useful.

## The `FastFourierTransform` class

The class that contains the various FFT implementations must be instantiated before it can be used.
Its constructor is passed a single argument that sets the number of points the transform will be
applied to, if a conventional FFT is to be used:

```
public FastFourierTransform(int numberOfSamples)
```

If performing the modified algorithm that fits 2N input samples into an N-point transform, this would
naturally be half the number of points to be transformed. For example, if the input sequence consisted
of 64 time domain samples, the argument to the constructor should be set to 32.

If performing the inverse Fourier transform, to convert a set of frequency domain samples back to a
time domain waveform, there are two ways of using this object. If using the conventional `Transform`
method to perform the inverse transform, there will be N complex input samples obeying the rules
on complex conjugates as discussed previously, and where N is a power of two. In this case the constructor
should be passed the value N as its sample count.

If invoking the `InverseTransform` method to do the transform back to the time domain, you only need
N/2 + 1 complex frequency domain samples where N is a power of two, and this will generate the N scalar
time domain samples of the waveform that had the input frequency spectrum. In this case, the constructor
should be passed the value N when invoked.

The table below should give you a summary of these rules by example

| Direction | Method used | No. input samples | No. output samples | Argument to constructor |
| --- | --- | --- | --- | --- |
| Forward | `Transform` | 64 | 64 | 64 |
| Inverse | `Transform` | 64 | 64 | 64 |
| Forward | `ForwardTransform` | 64 | 33 | 32 |
| Inverse | `InverseTransform` | 33 | 64 | 64|

## The methods

```
public Complex[] Transform(Complex[] input, bool inverse)
```
The `input` parameter refers to an array of N complex input samples, where N is a power of two. The `inverse` parameter is set to `false`
for a forward transform from time to frequency domain, and is set to `true` to convert the other way round.

The return value is an array of N complex output samples.

```
public Complex[] ForwardTransform(double[] input)
```
This method makes the common assumption that the `input` samples are scalar real values, and optimises the execution of the transform based on
that assumption. If the number of input samples was N, where N is a power of two, the array of complex output samples will be of length
N/2 + 1, as discussed earlier in this page.

```
public double[] InverseTransform(Complex[] input)
```
This method also assumes that the output samples from the inverse transform will all be real scalar values, and applies the corresponding
optimisations to the algorithm. The `input` complex sample set should be of length one greater than a power of two, and the number of time
domain samples returned in the array of doubles will be twice that power of two in length.

## Example
The following code fragment takes a sequence of 1024 real time domain samples and converts them into a frequency spectrum containing 513
complex frequency samples. One specific frequency is then set to add an extra cosine wave, and
then the inverse transform is applied to the spectrum of 513 frequency domain samples to reconstruct an altered time domain waveform 
containing 1024 samples.

```
FastFourierTransform fft = new(512);
double[] samples = new double[1024];
for (int i = 0; i < 1024; i++)
    samples[i] = 100 * Math.Sin(2 * Math.PI * i / 1024.0);
Complex[] outputSamples = fft.ForwardTransform(samples); // Length = 513
outputSamples[7] = new Complex(100, 0);
fft = new(1024);
double[] inverseSamples = fft.InverseTransform(outputSamples); // Length = 1024
```




