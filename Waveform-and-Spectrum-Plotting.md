# Waveform and Spectrum Plotting
The digital filters libraries include two classes for plotting waveforms or spectra. They are
in actual fact general purpose graph plotting libraries, but were added to this library so that
you can view the waveforms of spectra of the signals being processed with the digital filters library.

One of the two classes is based on the .NET 6 versions of the System.Drawing libraries, and is
intended to produce pixel-based graphics in JPEG, bitmap, or PNG file formats.

The other class is designed to output graphs as SVG files, using the scalable vector graphics to
create miages with sharper edges when zoomed in a browser. The functionality of the two classes
is otherwise pretty much identical.

## The `SvgPlotter.SvgGraph` class
This class is designed to take multiple lists of points for a graph, to work out the maximum and
minimum values to use for the X and Y axes, and then to plot each of the graphs on top of each
other on a single shared set of axes. The axes are scaled independently so that they occupy the
full width and height of the rectangle specified for the target area.

The class is a static class, meaning that it holds no state from one method call to another,
and hence does not need to be constructed before use.

The actual points on each graph are captured as `System.Drawing.PointF` objects, meaning that
the System.Drawing namespace must be referenced from any application that uses the library.

```
public static string PlotGraphs(IEnumerable<IEnumerable<PointF>> points, int width, int height, string color = null)
```
Via its `points` parameter, this method is passed a sequence of `PointF` sequences where each `PointF` sequence represents
the points on one of the set of graphs to be plotted.

The `width` and `height` parameters specify the area the image will occupy, measured in pixels,
and are passed to the SVG file as its document dimensions. THe axes are scaled independently so
that the full area offered is filled with the plot.

The `color` parameter is the character string name of the colour to be used when plotting each of the
graphs in the plot. Leaving this parameter at its default value of `null` causes a sequence of different
preloaded colours to be used, one for each plot on the graph.

```
public static string PlotGraph(IEnumerable<PointF> points, int width, int height, string color = null)
```
This helper method allows you to plot a single graph more easily, so that you don't have to create a list of lists
structure to contain a single point sequence in a collection of point sequences. The graph colour will
default to black if no colour is specified in the last argument.

## The `SvgPlotter.Plot` class
Clearly in a wrongly-named namespace, the `Plot` class generates its graphs into a `System.Drawing.Image` object.
The libraries of the .NET framework for saving images to files are well known, and allow you to save files
as JPEG, BMP, PNG, or GIF formatted image files.

In every other respect, the `Plot` class provides the same services as the `SvgGraph` class.

```
public static Image PlotGraphs(IEnumerable<IEnumerable<PointF>> points, int width, int height, Color? color = null)
```
As for the `SvgGraph` class, this method takes a sequence of point sequences and renders them as separate graphs
sharing common axes. The axes are scaled and annotated so that they occupy the full width and height of the
image, as specified by the second and third parameters. Note though that this is the actual dimensions of the
image in pixels, rather than the document dimensions as set in the SVG file.

If left out or set to null, the graphs will each be drawn in a different colour. If the last argument is set
to a colour, then all the graphs will be drawn overlaid on each other using the same colour. NOte that this
last parameter is a colour value as specified for a `Systemn.Drwaing.Color` data type. This differs from teh
`SvgGraph` class, where a character string name for a standard web colour was provided.

```
public static Image PlotGraph(IEnumerable<PointF> points, int width, int height, Color? color = null)
```
This helper method allows you to plot a single graph more easily, so that you don't have to create a list of lists
structure to contain a single point sequence in a collection of point sequences. The graph colour will
default to `Color.Black` if no colour is specified in the last argument.

## Example
In the following example, a bandpass Butterworth filter with lower and upper cutoff frequencies at 100 and 400Hz
respectively is created. The filter is then mapped onto a IIR filter operating at a sampling rate of 2kHz.

An input synthtic white noise source is created using the `SignalSource.SyntheticNoise` method, to create a noise
signal 65536 samples in length. This noise signal is then fed through the bandpass filter to create a new
noisy signal that has most of its energy concentrated in the 100Hz to 400Hz passband, as other frequencies have
been filtered out.

The resulting filtered signal is then fed to a fast Fourier transform in order to generate the frequency
specturm of the filtered signal.

The output from the FFT is used to plot two graphs, one using `SvgGraph` to create an SVG file, the other
using `Plot` to create a JPEG image file. Because the initial signal generated was a white noise source with
a flat frequency spectrum, the shapes of these two graphs shows the transfer function for the bandpass
filter very nicely, with clear cut off frequencies at 100Hz and 400Hz.

```
List<double> input = SignalSources.SyntheticNoise(65536).ToList(); // Create white noise
Butterworth bw = new(7, 2 * Math.PI * 400, false); // Low pass filter
Butterworth hw = new(7, 2 * Math.PI * 100, true);  // High pass filter
IIRFilter iir = new(bw, 2000);
IIRFilter hir = new(hw, 2000);
double[] output = hir.Filter(iir.Filter(input)).ToArray(); // Filtered white noise
FastFourierTransform fft = new(32768);
Complex[] results = fft.ForwardTransform(output); // Generate frequency spectrum

List<List<PointF>> plots = new();
List<PointF> points = new(results.Length);
points.AddRange(results.Select((p, i) => new PointF(i/(float)32.768, (float)(p.Magnitude))));
plots.Add(points);

Image plot = Plot.PlotGraphs(plots, 1920, 1080);
plot.Save("C:\\tmp\\spectrum.jpg", System.Drawing.Imaging.ImageFormat.Jpeg);
string svgPlot = SvgGraph.PlotGraphs(plots, 1920, 1080);
using StreamWriter sw = new("C:\\tmp\\spectrum.svg");
sw.Write(svgPlot);
sw.Close();
```