# Instruction

## Installing

Please mind Python version! In this case **Python3**

Libraries: 
- Requests : downloading dictionaries and working with Github
- Github : working with Github
- tqdm : progress bars
- NetworkX : graph library

```
pip install requests
pip install networkx
pip install pygithub
pip install tqdm
```
***


To use this tool in command line use **graph.py**:

1. Clone repo and add 'secure.json' for Github (this library work only with authentification).

2. Set Github account to download all dictionaries (this library work only with authentification).
```
python graph.py github <username> <password>
```
2. In this repo run code from steps below:

**You can download or use dictionaries on your computer**

3. Download bilingual dictionaries (7-10 min)
```
python graph.py download
```

After running this you'll see:
```
...$ python graph.py download
2018-07-27 13:59:51,702 | INFO : Started downloading
```
This will take several minutes. Meanwhile you can open this directory and find new 'ditionaries' folder where all files will appear (about 290 files).

```
...$ python graph.py download
2018-07-27 13:59:51,702 | INFO : Started downloading
2018-07-27 14:03:34,294 | INFO : Finished downloading
```

Now all files are downloaded.

4. Create list of dictionaries that will be used for translation.

Option 1: if you downloaded them:
```
python graph.py list
```
Option 2: search for dictionaries in some folder. Give some folder name:
```
python graph.py list --path C:/
```
Option 3: manually create 'filelist.txt' and write dictionaries absolute paths.

If you want to specify dialects (por, nor, cat, eng) then add '--dialects True' to this function

6. Preprocess all bilingual ones (1:30-2 h)

If you know for sure what set of dictionaries you want to use, edit filelist.txt and delete those that are not relevant. This will shorten time of preprocessing. In case you are not sure, using all files is strongly recommended.

```
python graph.py preprocessing
```
Normal work looks like this:
```
C:\Users\Glaz\Documents\GitHub\GSoC_2018>python graph.py preprocessing
2018-07-27 14:05:38,581 | INFO : Started monolingual dictionaries
2018-07-27 14:10:21,849 | INFO : Finished monolingual dictionaries
2018-07-27 14:10:21,883 | INFO : Started bilingual dictionaries
 15%|█████▊                                 | 43/288 [11:41<1:06:34, 16.31s/it]
```

**Working with languages**

7. Configuration file (list of relevant languages). In general, it's better to write in order like in existing dictionary name
```
python graph.py config <lang1> <lang2>
```
Example: 
```
python graph.py config eng spa
```

7. Loading file (contains edges in graph)
```
python graph.py load_file <lang1> <lang2>
```
Example: 
```
python graph.py load_file eng spa
```

8. Evaluation (precision, recall, f1):
```
python graph.py eval <lang1> <lang2> <n=10> <cutoff=4> <n_iter=3> <topn=None (auto)>
```
- n : number of best languages to use
- cutoff : how long paths we use (4 recommended) (max)
- n_iter : how many iterations of evaluation (word are random so there are some minor differences in results)
- topn : how many top results for each word we consider to be right (default=None - all that in auto mode, 1 - only best match is right and other variants that can be showed - no)

Example (with default) (with set parameters)
```
python graph.py eval eng spa
python graph.py eval eng spa --n 10 --cutoff 4 --n_iter  10 --topn 1
```
9. Check how many entries we can add (one-side for 2 languages)
```
python graph.py add <lang1> <lang2> <n=10> <cutoff=4>
```
```
python graph.py add eng spa
python graph.py add eng spa --n 10 --cutoff 4
```

11. Create preview file with translations coefficients:
```
python graph.py preview eng spa
python graph.py preview eng spa --topn 10 --cutoff 4
```

12. Convert it into dix format (one section):
```
python graph.py convert <lang1> <lang2>
python graph.py convert eng spa
```

13. Merge dialects

```
python graph.py merge --lang1 spa --lang2 cat cat_val_uni
```


**Example lemma search**

Example:
```
python graph.py merge eng spa --lang spa --words casa
```

This will show variants of translation for Spanish 'casa'

- lang1, lang2 - languages
- --config - start from creating configuration file
- --load - start from creating loading file with existing configuration file
- --cutoff - cutoff
- --topn - topn parameter (int or None by default 'auto' mode)
- --n - if create loading file, how many top languages we use
- (not ready) --file - write in file (name)
- --words - list of words (just write them with spaces between)