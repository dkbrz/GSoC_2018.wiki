# Week 7

# Days 1-4

Finishing my exams, some theoretical work while preparing for Algorithms exam.

# Day 5-6

I fixed data preprocessing:

1. Preprocess all bidixes one time and then combine ready files when creating loading file
2. Get stats while preprocessing - length of dictionary, what percent of the created monodix is covered (like 30%, 80% etc)

Language ranking:

1. Calculate weights of bidixes based on size and monodix coverage for both languages
2. Get shortest paths through each node from the first language to the second one (Dijkstra algorithm). Sort these nodes starting from the most efficients ones.

So now we can choose how many languages we want to use and do not edit configuration file manually.


I tested on spa-eng. +4% (40-> 44). For less popular languages this will be more significant.

# Day 7

I tested on some language pairs and get very different results.

- if there is only no alternative paths - 0
- there are some laguages that are leaves (paths like A-B-C-D-C-E) exist and do not increase quality


Changes:

- Take 300 shortest paths and rank languages as their best occurrence (best path) - so not all languages will be in the list, but those (up to 50?) will be most relevant

I started making evaluation of how many words can be added (have some translation). I can't comment results cause I need to look at some numbers, because there are a lot of errors and I need to figure out what is it.