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