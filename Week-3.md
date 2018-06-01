# Day 1

Work on step-by-step architecture to separate loading, preparation so to build graph after all preprocessing from 1 file to reduce time.

# Day 2

The idea is to rewrite dictionaries with all possible tags to unify nodes and load graph from one file (and not to preprocess data every time). But while doing this some encoding errors appear (which probably took place in previous editions too). Check step-by-step functions to locate error.
> Jos├й instead of José.

# Day 3-4

Fixed by working with utf-16 (at least files show properly). Build loading file (takes a lot of time). I'm thinking about how to reduce time. Fixing bugs (errors in certain words).

# Day 5
Solved time problem (but it still takes a lot, but one-time), encoding (utf-16 then converting file back to utf-8), bugs with words with no tags.

Loading graph from one file. Fast. 400k word pairs in 40 s

Applying search according to changes.

Problem: ces-ces dictionary and. In case of no differentiation there are some errors. Should we condsider these dictionaries or not?
# Day 6
TO DO: check certain words and decide about ces
# Day 7