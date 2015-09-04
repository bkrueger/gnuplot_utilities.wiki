There are many situations where you need some number of one data file in plotting the other data file, e.g. for normalization of the data. One possibility is to hard-code this number in your gnuplot script, which of course is not a good idea if the exact value will change in the future.

Another possibility is to use this small utility script by inserting one of the following lines
```gnuplot
call "gp_read_value.plt" datafile column row
call "gp_read_value.plt" datafile column_key column_value key
```
in your plot file. 

The first option reads the value at given column and row of the given datafile into the variable `gprv_result`. Note that the column and the row indices are one-based indices.

For example, the call
```gnuplot
call "gp_read_value.plt" "data.dat" 1 3; a = gprv_result
```
reads the number in the first column and the third row of the file `data.dat` into the variable a.

The second option reads from the given datafile the value in the column with index `column_value` from the line, where the value of column with index `column_key` equals the given value `key` for the first time. As in the previous call, the column indices are one-based.

For example, the call
```gnuplot
call "gp_read_value.plt" "data.dat" 1 2 4.0; a = gprv_result
```
reads the number in the second column into the variable a, at the row where the first column has the value 4.0.

**Known issues**
* The filename has to be given as a single string, one cannot use the string concatenation operator directly, because gnuplot interprets `string_1.string_2` as three different parameters `string_1`, `.` and `string_2`. A possible workaround is to define another variables `filename = string_1.string_2` and using the new variable for calling the script