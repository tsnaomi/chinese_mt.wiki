## Direct Machine Translation of Chinese

### List of changes made

Instructions:
For each pre- or post-processing strategy you implement, a description of what differences between Language F and English that strategy was designed to address. Make sure you motivate the strategies by pointing to the characteristics of the dev set that led you to design them.

1) Labels for special characters

After using the CTB tagger to identify distinct Chinese words (logical groupings of characters into words, ranging from length 1-4 characters), we directly took translations for each of those words from online dictionaries (wordreference.com and linedict.com) and inputted them into our own python-based dictionary. We found out that there were certain words that appear in Chinese sentences that don't always appear as an independent word in English ones, such as: 
- measure words (个、根)
- perfective words (了)
- auxiliary words (的、地)

Thus if we just copied the definitions from the online dictionaries, we would get translations like:

- Chinese: 用筷子吃饭已经有至少3000年的历史[了]
- English: Use chopsticks have a meal already have at least 3000 year of history [finish]

- Chinese: 只有两[根]小细棒
- English: Only two [trunk] small thin stick

Thus, in our python dictionary, we created a separate optional definition for these words where they were given a special label (such as "measure word") and for the English translation to be used, they were given a blank '', so that no word actually appears. This leads to the above example sentences changing as follows:

- Chinese: 用筷子吃饭已经有至少3000年的历史[了]
- English: Use chopsticks have a meal already have at least 3000 year of history

- Chinese: 只有两[根]小细棒
- English: Only two small thin stick

2) Fixing verb tense

3) Adding word articles

### Segmenter

(Naomi)

- I segmented the dev set using the Stanford segmenter, producing two files: *segmented-ctb.txt* and *segmented-pku.txt*. The first file uses the Chinese Treebank-trained (ctb) model, and the latter uses the Beijing University-trained (pku) model.
- You guys can decide which segmentation is best, and then we can use that model to segment the entire corpus (dev + test), prior to building our dictionary. (This might be overkill, but I figured the less contact we have with the test set, the better?)
- Here's a link to the [Stanford Chinese NLP software](http://nlp.stanford.edu/projects/chinese-nlp.shtml).
- Dictionary Reference: only ... and target word are allowed
- Take primary results only if there is any. 