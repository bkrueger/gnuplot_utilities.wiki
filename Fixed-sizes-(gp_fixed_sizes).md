The standard settings of gnuplot are such that the labels of the axis are included in the plot sizes. If one wants to place several plots side by side using a multiplot this leads to difficulties if all the plots should have the same size. 

Setting all margins of the plot to zero using the gnuplot line

`set lmargin 0; set rmargin 0; set tmargin 0; set bmargin 0;`

can help to set the same size for different plots.

The small scripts of **gp_fixed_size** are intended to keep several plots of an article (thesis, publication) at equal sizes.

# Prerequisites of your plot files
In order to have the same appearance of your plots in your whole publication use a gnuplot terminal with fixed size:

`set terminal blarz size 15cm,10cm`

Then for each plot of the multiplot the margins should be set to 0:

`set lmargin 0; set rmargin 0; set tmargin 0; set bmargin 0;`

This can also be achieved by using the simple macro defined in the script
`@gpfs_set_margins`

# How to use the generic version of gpfs?

If you want to use more subplots than specified in the fixed files, there is also a generic version working with functions. Therefor use the following code

`call "/path/to/directory/gpfs_sizes_2_1.gp" "/path/to/directory/" 3 4 0.1 0.1 0.1 0.1`

The first integer number is the number of rows, the second number is the number of columns. The following four numbers are again the fraction of the margins.

Then you can use the following variables and functions in your plots:
```
set size gpfs_size_x, gpfs_size_y
set origin gpfs_origin_x(i), gpfs_origin_y(j)`
```
where `i` and `j` specify the index of the row and the column of the plot.