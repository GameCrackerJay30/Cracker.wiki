Known issues and errors list

Known issues

issue#000001

At runtime, the prompt returns a string instead of a number when the input number is too large since parseInt converts a number which is larger than the maximum of INT into a string (instead of a number).


