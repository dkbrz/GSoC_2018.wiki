# Day 1

Cloning repos from GitHub automatically (certain folder, for now, trunk)
> Not really efficient. I thought about extracting only bilingual dictionaries. I can think of it like crawler, but I haven't found a solution using GitPython. (How to go through files online without cloning). I took more time than I thought. In case on manual monthly update it is ok, but not good. Solution: load in particular repo and load from there. But it needs updates.

I found possibly better library. As far as we work particularl ywith github, there is a special library that may solve problem (we need to find raw url for file downloading)
> Now checking PyGitHub

Language codes
> Loaded some table of language codes. Pairs are named with 2 or 3 letter codes. So I need to convert 2 to 3 letters to unify them. And function that converts them.

Tags 
> Consider POS tag as obligatory, other tags as additional. All of them will be includede in hash (string from Lemma, lang, POS, tags). The question is whether it affect search (it is possible that it cut off a lot of variants if there are a lot of tags that are different in dictionaries). Solution: check statistics, how many and what combinetions.

# Day 2

PyGithub works.
> Extract raw-links to all bidixes. 

Working on algorithm that loads dictionaries only to relevant pairs for developer (for two languages and nodes between).
> Find all nodes reachable with 2-3 edges and intersect them. Motivation: paths longer than 4-6 do not make sense because percentage of errors grows. There is no such function so I try to write mine.

Found several bidixes with parse-error raised by xml.etree.

Also urd-pan has 2 bidixes. ?

# Day 3

Analysed parser errors:
> Errors:
>- eo-bg : strange header section with sdefs    ParseError: mismatched tag: line 10, column 4
>- eo-fa : same, looks like < sdef n="n" > should be < sdef n="n"/>
>- eo-pl : same
>- fin-fra : < !-- \n {{{ Punctuatkion and stuff \n {{{ puncts --> ParseError: not well-formed (invalid token): line 152, column 4
>- pl-lv : Possibly, not closed < alphabet > (dictionary) ParseError: mismatched tag: line 296, column 2
>- sah-eng : " [< Russ. " in text, this is parsed as tag : ParseError: not well-formed (invalid token): line 339, column 114

Done evaluation how many dicts we should download to get paths of certain length (to reduce downloading and graph building time)

I'm trying to make it faster, but it causes a lot of bugs.

Failed to sync ipynb: some problem with certificate. I'll do it tomorrow.
# Day 4
Fixed loading function. Two variants: download all vs download some relevant for pair (we can choose maximum path x*2).
> Maxumum path: we filter nodes that can be reached from A with 2,3,4 etc edges and the same thing for language B. It works good for languages that do not have a lot of connections. But for highly connected languages it's better to use load all.

Bidix parsing.
> Generaly works, but there are some bugs. Not completed yet.

# Day 5

Fixed loading according to 2nd meeting discussion. 
> One bug left. I'm working on it.
> Can't use topic (trunk, etc) because this function in PyGithub is in development (I think it will be released soon so I'll do some minor changes later)

# Day 6
It seems that I fixed that loading bug.

All works good with 50 languages choice. I tried bel-rus pair.

Found fast function to find possible translations. It works with cutoff (it makes sense  because we use cutoff when choosing languages).
> But it grows really fast so using path length more than 8 is too long. 7 is 364ms in 50 language graph for word 'картошка' (that is potato is Russian), but 8 takes 6.5 s.

Problem: if we consider all < s > tags, we get different nodes for one word. For порошок (powder, dust, flour), we have порошок_n and порошок_n_m_nn, but I'm sure there is no difference. But these are separate nodes in graph. It affects results.
> For pronoun ты (you) there are: {rus_ты_n,
 rus_ты_prn,
 rus_ты_prn-pers,
 rus_ты_prn-pers-p2-mf-sg,
 rus_ты_prn-pers-p2-mf-sg-gen}

# Day 7

Testing.

Note: think about relevant/not relevant attributes. How to distinguish them?

Found bug when parsing multiwords. Update: fixed