# Week 5

## Day 1

Finished file importing. Testing all steps.

## Day 2

1. I fixed a small bug in shorten function.
2. Tried to compress data (turned out to be not efficient)
3. Changed nx function for searching for possible nodes that can be reached in order to speed up search. It works.

## Day 3

Added new list of candidates to lemma search. It works faster. Testing.

## Day 4-5

1. Wrapped all evaluation in functions
2. Looked at all simple paths functins. Seems like there is nothing to optimize to current task.
3. Changed evaluation function and metric so we can add metric without changing (as a parameter in function). Now it look like good style (or at least better)
4. Starteed testing on languages.

## Day 6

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


# Week-6

## Day 1

(Docs for functions.)

Think about selecting languages. ukr-rus are good, but it turned out that ukr has only RUS and POL. And POL is small (3k). So even is algorithm is good, there are not many possibilities to translate. It made me think about more sophisticated sorting languages in configuration file so user could rely on more representative data.


## Days 2-7

Some theoretical work while preparing for Graph and Topology exam.

# Week 7

## Week 7

## Days 1-4

Finishing my exams, some theoretical work while preparing for Algorithms exam.

## Day 5-6

I fixed data preprocessing:

1. Preprocess all bidixes one time and then combine ready files when creating loading file
2. Get stats while preprocessing - length of dictionary, what percent of the created monodix is covered (like 30%, 80% etc)

Language ranking:

1. Calculate weights of bidixes based on size and monodix coverage for both languages
2. Get shortest paths through each node from the first language to the second one (Dijkstra algorithm). Sort these nodes starting from the most efficients ones.

So now we can choose how many languages we want to use and do not edit configuration file manually.


I tested on spa-eng. +4% (40-> 44). For less popular languages this will be more significant.

## Day 7

I tested on some language pairs and get very different results.

- if there is only no alternative paths - 0
- there are some laguages that are leaves (paths like A-B-C-D-C-E) exist and do not increase quality


Changes:

- Take 300 shortest paths and rank languages as their best occurrence (best path) - so not all languages will be in the list, but those (up to 50?) will be most relevant

I started making evaluation of how many words can be added (have some translation). I can't comment results cause I need to look at some numbers, because there are a lot of errors and I need to figure out what is it.

# Week-8

## Day 1

Testing. I found what can be detected as errors. There are duplicates like:
```
jurídico	adj$adj-GD$adj-GD-ND
jurídico	adj-f
jurídico	adj-m$adj-m-sg
```
So they are 3 words, not 1 just like names (anthroponym, cognomen etc - they form separate etries).

Huge error percentage means a lot of variants when we have a lot of language pairs with this language (but that is not the rule - FRA has no many if we check (cat-fra)).

## Day 2

Fixed bugs in metric, started search improvement.

## Day 3

Tried to change graph to work with weight. I postponed this task because the most important is fixing language ranking and better evaluation.

## Day 4

Example ipynb with comments and test. Fixing ranking.

## Day 5

New evaluation (precision, recall, f1).

## Day 6

Added weights to edges. But it doesn't improve search quality. I ran some tests. Now I ran total *addtion* function to know how many entries we can add. It takes a lot of time. Perhaps, all night.

## Day 7

Well, an error with one file occured and I need to run it again. It's not ready yet.

I thought about why weighted graph (the one with words) isn't better that not weighted. I think that there is no difference in via what language we traslate because if some translation is there than it is good. There is no difference in paths through better or worse dictionaries. So these weights are relevant only for language selection. After that only combinations of path lenghts matter.
