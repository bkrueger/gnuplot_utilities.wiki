This small scripts calculates the size of the gnuplot screen (plot and margins) e.g. in cm for given margins and a given height-to-width ratio of the actual plot.

The script has to be loaded with
```
load "/path/to/your/directory/gnuplot_utilities/gp_size_calculator.gp"
```

Then the following functions are available:
```
gpsc_fixed_width(width, plot_ratio_x_y, margin_left, margin_right, margin_bottom, margin_top)
gpsc_fixed_height(height, plot_ratio_x_y, margin_left, margin_right, margin_bottom, margin_top)
```
The first function calculates the height of a plot with the given width, the given margins and the width-to-height ratio of the actual plot.
The second function calculates the width of a plot with the given height, the given margins and the width-to-height ratio of the actual plot.

Note that the width (or the height) and the four margins must be given in the same units (absolute units or screen units)