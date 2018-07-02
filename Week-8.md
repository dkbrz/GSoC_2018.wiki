# Day 1

Testing. I found what can be detected as errors. There are duplicates like:
```
jurídico	adj$adj-GD$adj-GD-ND
jurídico	adj-f
jurídico	adj-m$adj-m-sg
```
So they are 3 words, not 1 just like names (anthroponym, cognomen etc - they form separate etries).

Huge error percentage means a lot of variants when we have a lot of language pairs with this language (but that is not the rule - FRA has no many if we check (cat-fra)).


# Later this week

TO DO: 

1. go back to search, look at translations. Set weights to word pairs according to weights we had on previous step - experiment
2. analyse paths for translations, cutoffs, variance of lengths of all simple paths from A to B where B is one of possible translations
3. add metrics, try them
