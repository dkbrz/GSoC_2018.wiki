# Day 1-2

I read NetworkX docs to find ideas for efficient search

# Day 3

New variants appeared to be slow. I reduced number of final candidates by choosing 20 that have shortest minimum path.
> The problem is in potential candidates. Cutoff 4 works good (with reducing 0.5-1.5 s), but with 5+ it takes several second. So the first phase is slow. The point is to check whether 4 is ok and if there are only few candidates widen the search.

# Day 4 - 5

TO DO: testing

I wrote some testing with 100 random words. It doesn't work well (I have to check where is the problem).

Done: evaluation on 1000.

# Day 6 - 7

Fixed some bugs. Started restructuring (to import functions from file) 