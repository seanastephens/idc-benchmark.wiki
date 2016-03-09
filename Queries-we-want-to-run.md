## For HC paper ##

 All of the hashedcubes csv files on mamba at leaf-size={8,16,32} (or whatever is apropriate, see csv files), in parallel and serial (to measure contention -- details?), and then on nanocubes. We should optimize nanocubes here to make a good comparison (pack multiple categories into one byte if possible, etc.)

- ((Leaf sizes) + nc) x (4 datasets) = 4 * 4 = 16 runs
- 2 for par/ser

## For this paper ##

- Two dimensional