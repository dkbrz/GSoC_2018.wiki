# Day 1

Finished file importing. Testing all steps.

# Day 2

1. I fixed a small bug in shorten function.
2. Tried to compress data (turned out to be not efficient)
3. Changed nx function for searching for possible nodes that can be reached in order to speed up search. It works.

# Day 3

Added new list of candidates to lemma search. It works faster. Testing.

==============================================================================
TO DO: 

1. evaluation as a module (finish)
2. look at all simple paths function and try to optimize it for current task
3. think about filtering possible candidates (store dictionary or not)
4. implement function that sorts results as an external (just like in sklearn) for further experiments
5. load different language pairs for testing
6. test on more familiar pairs (fra-rus, rus-eng) 

Problems:

- duplicates in loading file (because of tag joining). Not the problem (because when loading it doesn't change graph), but a solution will make the file itself a bit smaller.
- there are some very rare tags ("compound-only-L") that use "-" in tag name. I use it as a string separator so it has to be changed. Not a problem. I'll try to use a dot "." instead.
