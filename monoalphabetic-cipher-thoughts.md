I know this has likely been solved already, but I want to take a crack at it before peeking in the back of the book.

invocation: `words monoalpha code.txt`

1. program counts frequencies of 1-, 2- and 3-grams. After that it's a UI loop
2. print code and plain, in 5-grams, on screen. print options. prompt input.
3. option 1: set A=a
4. option 2: see frequency charts (all 1-gram frequencies, top 10 2- and 3-)
5. option 3: space insertion?
6. option 4: dictionary lookup for a word matching a length and fill

side note: should `words` read a bunch of english text to get letter and word frequencies? Then what text to train on? Gosh, I wonder if my old NLP assignments are still buried on a hard drive somewhere.