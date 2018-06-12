# Day 1

Finished file importing. Testing all steps.

# Day 2

1. I fixed a small bug in shorten function.
2. Tried to compress data (turned out to be not efficient)
3. Changed nx function for searching for possible nodes that can be reached in order to speed up search. It works.

TO DO: add to search function


Problems:

- duplicates in loading file (because of tag joining). Not the problem (because when loading it doesn't change graph), but a solution will make the file itself a bit smaller.
- there are some very rare tags ("compound-only-L") that use "-" in tag name. I use it as a string separator so it has to be changed. Not a problem. I'll try to use a dot "." instead.
