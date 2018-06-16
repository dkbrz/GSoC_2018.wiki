# Day 1

Finished file importing. Testing all steps.

# Day 2

1. I fixed a small bug in shorten function.
2. Tried to compress data (turned out to be not efficient)
3. Changed nx function for searching for possible nodes that can be reached in order to speed up search. It works.

# Day 3

Added new list of candidates to lemma search. It works faster. Testing.

# Day 4-5

1. Wrapped all evaluation in functions
2. Looked at all simple paths functins. Seems like there is nothing to optimize to current task.
3. Changed evaluation function and metric so we can add metric without changing (as a parameter in function). Now it look like good style (or at least better)
4. Starteed testing on languages.

# Day 6

I fixed bugs from days 4 and 5 (there were a lot). Checked:

- spa-eng. I got 54-55 % quality on (spa, eng, fra, ita, cat).
- rus-ukr. I got 15%. Ukr is connected only to rus and pol. Pol-ukr is very small (3k items). So there were really small chances that score will be good.

=================================================

TO DO: 

1. evaluation as a module (finish)
2. look at all simple paths function and try to optimize it for current task
3. think about filtering possible candidates (store dictionary or not)
5. load different language pairs for testing
6. test on more familiar pairs (fra-rus, rus-eng) 
7. automatic 

Problems:

- duplicates in loading file (because of tag joining). Not the problem (because when loading it doesn't change graph), but a solution will make the file itself a bit smaller.
- there are some very rare tags ("compound-only-L") that use "-" in tag name. I use it as a string separator so it has to be changed. Not a problem. I'll try to use a dot "." instead.
