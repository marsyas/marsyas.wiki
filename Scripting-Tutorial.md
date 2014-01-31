### Make *marsyas-run* stop at end of input file

By default, *marsyas-run* will run a network indefinitely. If you use it to process a soundfile, it will not automatically stop at the end of the file, but will continue to run the network even though the SoundFileSource will output a zero signal.

However, *marsyas-run* will stop when the top-level boolean control named `done` is `true` (if such a control exists). So we have to create such a control to be true when the SoundFileSource reaches the end of the file.

How do we know when the SoundFileSource has reached the end? It's control `hasData` will become `false`! Hence, let's define our top-level `done` control to be a negation of `hasData`:

```
Series {
    + done = (src/hasData == false)
    -> src: SoundFileSource
}
```



### Output to file

Marsyas would be far less useful if it couldn't cooperate with other software. One of the important facilities for cooperation is outputting computed data in a format easily usable by other software.

It is possible to have Marsyas output a single-observation data flow as a text file containing a single column of floating point numbers. That can be easily imported for example by MATLAB or octave using the command `load`.

In order to achieve this, the `PlotSink` MarSystem must be used with a particular combination of control values:
```
PlotSink
{
    filename = "my-output-file"
    sequence = false
    single_file = true
    no_ticks = true
}
```
The meaning of controls:
- `sequence = false` : Do not output one file per tick.
- `single_file = true` : Do output all ticks combined into a single file.
- `no_ticks = true` : Do not insert any separators between data produced in different ticks.

**Note:** If the input to `PlotSink` has more than one observation, the data will be written into the file with observations interleaved in the same column, which will make it difficult to separate and reuse in another software.

If you need to output multiple observations, I would suggest to split the observations using a `Parallel` and then use one `PlotSink` per observation. In order to avoid setting the above mentioned controls of `PlotSink` again and again, making a prototype comes useful. The following example shows how to use 3 instances of PlotSink to output the data flow of 3 observations, each to an individual file:
```
Parallel
{
    ~ FileOutput : PlotSink
    {
        sequence = false
        single_file = true
        no_ticks = true
    }

    -> FileOutput { filename = "channel1.out" }
    -> FileOutput { filename = "channel2.out" }
    -> FileOutput { filename = "channel3.out" }
}
```

### Find spectral bin with largest magnitude

The [`PowerSpectrum`](http://marsyas.info/assets/docs/sourceDoc/html/classMarsyas_1_1PowerSpectrum.html) MarSystem outputs a vertical vector of spectral magnitudes - it's a matrix with one column and as many rows as there are spectral bins. In order to get a single value corresponding to the bin with the largest magnitude, one would need to look at the values in each row, and select the row with the highest value.

There is a MarSystem named [`MaxArgMax`](http://marsyas.info/assets/docs/sourceDoc/html/classMarsyas_1_1MaxArgMax.html) which selects a desired amount of *columns* with largest values. How do we get it to rather select among the *rows* of the PowerSpectrum output? The answer is the [`Transposer`](http://marsyas.info/assets/docs/sourceDoc/html/classMarsyas_1_1Transposer.html) MarSystem: it does a matrix transposition, i.e. flips the matrix around its diagonal, swapping rows for columns:
```
... -> PowerSpectrum -> Transposer -> MaxArgMax
```

Now, by default, `MaxArgMax` will select a single input column with largest value, but for each selected column will actually output 2 columns: one with the value and another with the index of the selected input column (like: value1, index1, ...). Let's say we want to end up with a single value which is the index only (because we care about which spectral bin has the highest value, and not what that value is). How do we drop the first output column containing the bin value?

Again, we need to select only a portion of the matrix, but this time we know the *index* that we want to select (the second column), as opposed to the *value* (the largest-valued column) in the previous case. We can use the [`Selector`](http://marsyas.info/assets/docs/sourceDoc/html/classMarsyas_1_1Selector.html) MarSystem for this purpose. Note however that Selector operates on rows (observations) rather then columns (samples), but we want to drop the first column of the `MaxArgMax` output. Well, let's just use `Transposer` again, and then drop the first row:
```
... -> MaxArgMax -> Transposer -> Selector { disable = 0 }
```

Voilà!
