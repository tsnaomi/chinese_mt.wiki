### Pre-processing

1. disambiguate possessive and relative clauses (C)
2. move locatives to the end (C)

### Pre-processing/Dict lookup

1. ~~use POS tags to select the best word~~ (TY)
2. ~~use attributive vs. predicative adjectives to add the copula where needed~~ (C)
3. ~~if no there's not an adverb entry, look for the word's adjectival counterpart and convert it into an adverb with +*ly*,~~ without hard-coding adverbs (*semi-done*) (TY)


### Dict lookup/Post-processing

4. maybe... try to disambiguate transitive and intransitive verbs

### Post-processing

(pre candidate set)

0. ~~remove *be*s preceding prepositional phrases~~ (N)
1. move temporal nouns (NTs) to the end of the sentence (N)
2. ~~move copula before adverbs~~ (N)
3. ~~have verb-initial sentences take gerunds~~ (*semi-done* -- needs refining) (N)
4. maybe... prioritize CONJ over ADV at sentence boundaries

(with candidate set)

1. inflect nouns, e.g., plurality, case (**n-grams**) (N)
2. select accurate determiners (**n-grams**) (N)
3. inflect verbs, e.g., gerunds, infinitives (**n-grams**) (N)
4. select best prepositions (**n-grams**) (N)
