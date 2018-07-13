To use this tool in command line use **command_line.py**:

1. Clone repo and add 'secure.json' for Github (this library work only with authentification).
```
{
  "USER": "<username>",
  "PASSWORD": "<password>"
}
```
2. In this repo run code from steps below:

**Result data from  steps 3-6 is already in repo**

3. Download bilingual dictionaries (7-10 min)
```
python command_line.py download_all_bidixes
```
4. Fix some names and delete those that are not relevant (several seconds)
```
python command_line.py fix_bi_dictionaries
```
5. Create artificial monolingual dictionaries (3-5 min)
```
python command_line.py monodix
```
6. Preprocess all bilingual ones (1:30-1:45 h)
```
python command_line.py preprocessing
```

**Working with languages**

7. Configuration file (list of relevant languages). In general, it's better to write in order like in existing dictionary name
```
python command_line.py get_relevant_languages <lang1> <lang2>
```
Example: 
```
python command_line.py get_relevant_languages eng spa
```
8. Evaluation (precision, recall, f1):
```
python command_line.py eval_loop <lang1> <lang2> <n=10> <cutoff=4> <n_iter=3> <topn=5>
```
Example (with default) (with set parameters)
```
python command_line.py eval_loop eng spa
python command_line.py eval_loop eng spa 7 3 3 1
```
9. Check addition (how many entries we can add) through all dictionaries (bigger first)
```
python command_line.py check_addition <n=20>
```
```
python command_line.py check_addition
python command_line.py check_addition 10
```

10. Check certain language pair addition

```
python command_line.py addition2 <lang1> <lang2>
python command_line.py addition2 eng spa
```

11. Look at translations:
```
python command_line.py get_relevant_languages eng spa
```
Then check configuration file. Then create load_file with  graph edges and fix encoding
```
python command_line.py load_file eng spa 10
python command_line.py change_encoding eng-spa
```
Then look at translations
```
python command_line.py translation_test <lang1> <lang2> <n=10>
python command_line.py translation_test eng spa 
python command_line.py translation_test eng spa 10
```
It loads dictionaries for these languages and builds a graph (<= 2 min)

Then there is while True loop where you can write lemma (after ":") and get translations:
```
lemma target_language topn: <lemma> <target> <topn=10>
lemma target_language topn: casa eng 10
```

Exit is ctrl+C or anything. That's not good, I'll find a better option.


12. Words that can be addded (example):
Before you have to get configuration file like in (11)
n = number of example words
```
python command_line.py example <lang1> <lang2> <n=20> 
python command_line.py example eng spa 10
```