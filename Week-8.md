# Day 1

Testing. I found what can be detected as errors. There are duplicates like:
```
jurídico	adj$adj-GD$adj-GD-ND
jurídico	adj-f
jurídico	adj-m$adj-m-sg
```
So they are 3 words, not 1 just like names (anthroponym, cognomen etc - they form separate etries).

Huge error percentage means a lot of variants when we have a lot of language pairs with this language (but that is not the rule - FRA has no many if we check (cat-fra)).

# Day 2

Fixed bugs in metric, started search improvement.

# Day 3

Tried to change graph to work with weight. I postponed this task because the most important is fixing language ranking and better evaluation.

# Day 4

Example ipynb with comments and test. Fixing ranking.

# Day 5

New evaluation (precision, recall, f1).

# Day 6

Added weights to edges. But it doesn't improve search quality. I ran some tests. Now I ran total *addtion* function to know how many entries we can add. It takes a lot of time. Perhaps, all night.

# Day 7

Well, an error with one file occured and I need to run it again. It's not ready yet.

I thought about why weighted graph (the one with words) isn't better that not weighted. I think that there is no difference in via what language we traslate because if some translation is there than it is good. There is no difference in paths through better or worse dictionaries. So these weights are relevant only for language selection. After that only combinations of path lenghts matter.
