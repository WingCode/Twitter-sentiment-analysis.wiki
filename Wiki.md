# Prerequisites
Install sklearn libraries for python.

# Instruction
First try running the jupyter notebook and check properly whether the code is running. You may run out of memory while creating the matrix of zeroes.

# Programming details
The CSV file contains tweets which is tagged with positive, negative. The tweets read line wise and unique words extracted. This submitted to a SVR classifier. The input file is convert into key value format by the mapper and given to the reducer which predicts the sentiment giving out a numerical value.
