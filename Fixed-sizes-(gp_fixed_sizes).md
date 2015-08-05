The standard settings of gnuplot are such that the labels of the axis are included in the plot sizes. If one wants to place several plots side by side using a multiplot this leads to difficulties if all the plots should have the same size. 

Using the script **gp_fixed_sizes.gp** can cure these problems and also help to make all plots in your publication having the same sizes

# How to use gp_fixed_sizes?
In order to have the same appearance of your plots in your whole publication use a gnuplot terminal with fixed size, and you have to specify that you are using multiplot.
```gnuplot
set terminal blarz size 12cm,9cm
set multiplot
```

To use gp_fixed_sizes, call the script before in one of the two ways:

```gnuplot
call "gp_fixes_sizes.gp" screen_width screen_height plot_number_x plot_number_y margin_left margin_right margin_bottom margin_top
call "gp_fixes_sizes.gp" plot_number_x plot_number_y margin_left margin_right margin_bottom margin_top
```

Note that each variable must be given as a plane number without its unit. In the first (absolute) case you specify the margins in the same units as `screen_width` or `screen_height`. In the second (relative) case you specift the margins in relative units (e.g. `0.1`, which would mean 10% of the screen).

The single variables have the following meaning:
* `screen_width`: Width of your whole plot in an arbitrary unit (e.g. cm)
* `screen_height``: Height of your whole plot in an arbitrary unit (e.g. cm)
* `plot_number_x`: Number of plot columns
* `plot_number_y`: Number of plot rows
* `margin_left`: Size of the left margin (in units of `screen_width` if given, or relative)
* `margin_right`: Size of the right margin (in units of the `screen_width` if given, or relative)
* `margin_bottom`: Size of the bottom margin (in units of the `screen_height` if given, or relative)
* `margin_top`: Size of the top margin (in units of the `screen_height` if given, or relative).

If you want to create two equal size plots side-by-side, the call would be e.g.
```gnuplot
call "gp_fixes_sizes.gp" 12 9 2 1 1.5 1.5 2.0 0.0
```
This would produce a plot with size 12x9 cm (or other units, the units are specified by the units you use in the terminal setup) with left and right margins of 1.5 cm, a bottom margin of 2.0 cm and no top margin.
For the second (relative) version an example call would be
```gnuplot
call "/path/to/directory/gp_fixes_sizes.gp" 2 1 0.166 0.166 0.222 0.0
```

Then you can use the following variables and functions for your single plots:
```gnuplot
@gpfs_set_margins # this executes set lmargin 0; set rmargin 0; set tmargin 0; set bmargin 0
set size gpfs_size_x, gpfs_size_y
set origin gpfs_origin_x(i), gpfs_origin_y(j)`
```
where `i` and `j` specify the zero-based index of the row and the column of the plot.

The usual method for setting gnuplot labels is then problematic. Instead the script provides some functions to set the labels of the plot:
```gnuplot
set label 'label x' at screen gpfs_label_x1_x(0), gpfs_label_x1_y(0) center
set label 'label y' at screen gpfs_label_y1_x(0), gpfs_label_y1_y(0) center rotate by 90
```

# Variables defined by the script

The following variables are defined by calling the script:
* `gpfs_size_x` (Number between 0 and 1): Width of a single plot in screen coordinates (fraction of the screen width)
* `gpfs_size_y` (Number between 0 and 1): Height of a single plot in screen coordinates (fraction of the screen height)
* `gpfs_set_margins`: Macro for setting all margins of a plot to zero 

# Functions for calculating graph origins

The following functions can be used for determining the origin of a plot:
* `gpfs_origin_x(index)`: Function to calculate the x-origin (in screen coordinates) of a plot in terms of the x-index of the plot. Note that the index can be also a real number.
* `gpfs_origin_y(index)`: Function to calculate the y-origin (in screen coordinates) of a plot in terms of the y-index of the plot. Note that the index can be also a real number.

# Functions for getting the positions of labels
* `gpfs_label_x1_x(index)`: x-coordinate of the x1-label of plot with given x-index
* `gpfs_label_x1_y(index)`: y-coordinate of the x1-label of plot with given y-index
* `gpfs_label_x2_x(index)`: x-coordinate of the x2-label of plot with given x-index
* `gpfs_label_x2_y(index)`: y-coordinate of the x2-label of plot with given y-index
* `gpfs_label_y1_x(index)`: x-coordinate of the y1-label of plot with given x-index
* `gpfs_label_y1_y(index)`: y-coordinate of the y1-label of plot with given y-index
* `gpfs_label_y2_x(index)`: x-coordinate of the y2-label of plot with given x-index
* `gpfs_label_y2_y(index)`: y-coordinate of the y2-label of plot with given y-index

# Functions for converting lengthes and coordinates

The following functions can be used to convert lengths and coordinates of different coordinate systems in gnuplot.

## Functions to convert graph lengths to screen lengths and vice versa
* `gpfs_graph_to_screen_length_x(width)`: Function to convert a graph width into a screen width
* `gpfs_graph_to_screen_length_y(height)`: Function to convert a graph height into a screen height
* `gpfs_screen_to_graph_length_x(width)`: Function to convert a screen width into a graph width
* `gpfs_screen_to_graph_length_y(height)`: Function to convert a screen height into a graph height

## Functions to convert graph coordinates to screen coordinates
* `gpfs_graph_to_screen_coordinate_x(coordinate, index)`: Function to convert a graph x-coordinate of the plot with given index into a screen coordinate
* `gpfs_graph_to_screen_coordinate_y(coordinate, index)`: Function to convert a graph y-coordinate of the plot with given index into a screen coordinate

## Functions to convert lengths with units to screen or graph lengths and vice versa
* `gpfs_screen_to_unit_length_x(width)`: Function to convert a screen width into a width with units
* `gpfs_screen_to_unit_length_y(height)`: Function to convert a screen height into a width with units
* `gpfs_unit_to_screen_length_x(width)`: Function to convert a width with units into a screen width
* `gpfs_unit_to_screen_length_y(heigth)`: Function to convert a height with units into a screen height
* `gpfs_graph_to_unit_length_x(width)`: Function to convert a graph width into a width with units
* `gpfs_graph_to_unit_length_y(height)`: Function to convert a graph height into a width with units
* `gpfs_unit_to_graph_length_x(width)`: Function to convert a width with units into a graph width
* `gpfs_unit_to_graph_length_y(heigth)`: Function to convert a height with units into a graph height
