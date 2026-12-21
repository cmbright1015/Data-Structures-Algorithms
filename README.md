# QuickSort Timing Project

QuickSort in C++ with median-of-three pivot selection. Run on randomly generated inputs of 10, 100 and 1000 values to measure how the run time grows.

- `Bright_Caleb_QuickSort.cpp`: sorts one input file into an output file
- `Bright_Caleb_InputFileGenerator.cpp`: generates 25 random input files for each size
- `Bright_Caleb_automated.cpp`: sorts all 75 files and records each execution time and the average for each size
- `Bright_Caleb_averageExecutionTime.py`: plots the average execution time against input size

## Running

1. `make`
2. `./Bright_Caleb_InputFileGenerator` creates the 75 input files.
3. `./Bright_Caleb_automated` sorts them all and writes the timing files.
4. To sort one file: `./Bright_Caleb_QuickSort Bright_Caleb_input_10_01.txt Bright_Caleb_output_10_01.txt`
5. `make clean` removes the input and output files. `make wipe` removes the timing files. `make reset` does both.
