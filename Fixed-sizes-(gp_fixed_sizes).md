The standard settings of gnuplot are such that the labels of the axis are included in the plot sizes. If one wants to place several plots side by side using a multiplot this leads to difficulties if all the plots should have the same size. 

Setting all margins of the plot to zero using the gnuplot line

`set lmargin 0; set rmargin 0; set tmargin 0; set bmargin 0;`

can help to set the same size for different plots.

The small scripts of **gp_fixed_size** are intended to keep several plots of an article (thesis, publication) at equal sizes.

# Prerequisites of your plot files
In order to have the same appearance of your plots in your whole publication use a gnuplot terminal with fixed size:

`set terminal blarz size 12cm,9cm`

Then for each plot of the multiplot the margins should be set to 0:

`set lmargin 0; set rmargin 0; set tmargin 0; set bmargin 0;`

This can also be achieved by using the simple macro defined in the script
`@gpfs_set_margins`

# How to use gp_fixed_sizes?

To use gp_fixed_sizes, call the following script before your plot:

```call "/path/to/directory/gp_fixes_sizes.gp" screen_width screen_height plot_number_x plot_number_y margin_left margin_right margin_bottom margin_top```
Note that each variable must be given as a plane number without its unit.
The single variables have the following meaning:
* screen_width: Width of your whole plot in an arbitrary unit (e.g. cm)
* screen_height: Height of yout whole plot in an arbitrary unit (e.g. cm)
* plot_number_x: Number of plot columns
* plot_number_y: Number of plot rows
* margin_left: Size of the left margin (in units of screen_width)
* margin_right: Size of the right margin (in units of the screen_width)
* margin_bottom: Size of the bottom margin (in units of the screen width)
* margin_top: Size of the top margin (in units of the screen width).

If you want to create two equal size plots side-by-side, the call would be e.g.
```call "/path/to/directory/gp_fixes_sizes.gp" 12 9 2 1 1.5 1.5 2.0 0.0```
This would produce a plot with size 12x9 cm with left and right margins of 1.5 cm, a bottom margin of 2.0 cm and no top margin.

There is also a second version that does not take the width and the height of the screen. Here the margins must be given as number between 0.0 and 1.0. The same call as before would be
```call "/path/to/directory/gp_fixes_sizes.gp" 2 1 0.166 0.166 0.222 0.0``

Then you can use the following variables and functions in your plots:
```
set size gpfs_size_x, gpfs_size_y
set origin gpfs_origin_x(i), gpfs_origin_y(j)`
```
where `i` and `j` specify the index of the row and the column of the plot.