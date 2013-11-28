Welcome to the gnuplot_utilities wiki!

# Why to use gnuplot_utilities?

This repository contains some scripts that can simplify and accelerate some tasks with gnuplot that are important for the daily use with gnuplot:
* Place several plots side-by-side in multiplot mode with full control over size and margins.
* Mark the suplots of a multiplot with some letter for easy referencing
* Extract single values from files and store them in a variable that can be used later on for plotting

# Installing gnuplot_utilities
The scripts are just text files. So clone this git-repository into a directory you want or just download the files as a tar.gz or .zip and extract them to a folder of your choice.

# gp_fixed_size

The standard settings of gnuplot are such that the labels of the axis are included in the plot sizes. If one wants to place several plots side by side using a multiplot this leads to difficulties if all the plots should have the same size. 

Setting all margins of the plot to zero using the gnuplot line

`set lmargin 0; set rmargin 0; set tmargin 0; set bmargin 0;`

can help to set the same size for different plots.

The small scripts of **gp_fixed_size** are intended to keep several plots of an article (thesis, publication) at equal sizes.

## Prerequisites of your plot files
In order to have the same appearance of your plots in your whole publication use a gnuplot terminal with fixed size:

`set terminal blarz size 15cm,10cm`

Then for each plot of the multiplot the margins should be set to 0:

`set lmargin 0; set rmargin 0; set tmargin 0; set bmargin 0;`

This can also be achieved by using the simple macro defined in the script
`@gpfs_set_margins`

## How to use the fixed version of gpfs?
Note that the fixed versions are not longer contained in gnuplot fixed size. Please refer to the next section. The documentation has still to be fixed

Suppose you want to create a plot with two subplots side-by-side horizontally and with the same size. You have to include the **gpfs**-file `gpfs_sizes_2_1.gp` (where the first number is the number of plots in x-direction and the second number is the number of plots in y-direction) using the `call` command like:

`call "/path/to/directory/gpfs_sizes_2_1.gp" "/path/to/directory/" 0.1 0.1 0.1 0.1`

The numbers are the percentage of the margins (with respect to the total size of the drawing) in the following order:

1. Left margin
2. Right margin
3. Bottom margin
4. Top margin

The script then defines the variables `gpfs_size_x` and `gpfs_size_y` as well as `gpfs_origin_x_i` and `gpfs_origin_y_j`. The index `i` is the (zero-based) index of the subplot in x-direction (can be 0 and 1 in our example), the index 'j' is the (zero-based) index of the subplot in y-direction (can only be 0 in our direction).

So to configure the left of the both plots use:

```
set size gpfs_size_x, gpfs_size_y
set origin gpfs_origin_x_0, gpfs_origin_y_0
```

and to configure the right of both plots use:

```
set size gpfs_size_x, gpfs_size_y
set origin gpfs_origin_x_0, gpfs_origin_y_1`
```

## How to use the generic version of gpfs?

If you want to use more subplots than specified in the fixed files, there is also a generic version working with functions. Therefor use the following code

`call "/path/to/directory/gpfs_sizes_2_1.gp" "/path/to/directory/" 3 4 0.1 0.1 0.1 0.1`

The first integer number is the number of rows, the second number is the number of columns. The following four numbers are again the fraction of the margins.

Then you can use the following variables and functions in your plots:
```
set size gpfs_size_x, gpfs_size_y
set origin gpfs_origin_x(i), gpfs_origin_y(j)`
```
where `i` and `j` specify the index of the row and the column of the plot.