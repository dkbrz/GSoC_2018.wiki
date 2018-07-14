## Day 1 - 2

I finished total addition potential evaluation and fixed f1 score. It was not symmetrical. I did all tests once again and result became more reliable

## Day 3

I read about how to make it as a package and try to solve NOR problem with dialects with minimal cost of restructuring (because more complex system of tags will reduce time and memory efficiency). I think of preparsing those dictionaries and separate them as NOR, NNO and NOB.

## Day 4

Fixed dictionary with xml errors (pull requests). While fixing found that a bunch of dictionaries with EPO have name that doesn't match the order. So I'll ad this to prefixing before parsing (with some other issues)

## Day 5

First version of command line interface. Idea about ranking variants (There are usually more likely results and less likely, cut by mean or modified mean, because certain candidates are more solid and others are not reliable). Proper nouns usually have one variant, they can be distinguished by straight path (not multiple paths). So they can be included, whereas some one variant paths wouldn't be included. (proof, experiments needed)

Some work on dialect solving.

## Day 6

Working on restructuring.