## Direct Machine Translation of Chinese

### Segmenter

(Naomi)

- I segmented the dev set using the Stanford segmenter, producing two files: *segmented-ctb.txt* and *segmented-pku.txt*. The first file uses the Chinese Treebank-trained (ctb) model, and the latter uses the Beijing University-trained (pku) model.
- You guys can decide which segmentation is best, and then we can use that model to segment the entire corpus (dev + test), prior to building our dictionary. (This might be overkill, but I figured the less contact we have with the test set, the better?)
- Here's a link to the [Stanford Chinese NLP software](http://nlp.stanford.edu/projects/chinese-nlp.shtml).
- Dictionary Reference: only ... and target word are allowed
- Take primary results only if there is any. 