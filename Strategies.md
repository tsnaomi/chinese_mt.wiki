### Pre-processing

1. disambiguate possessive and relative clauses (C)
2. move locatives to the end (C)

### Pre-processing/Dict lookup

1. ~~POS-tag to select best word (TY)~~
2. ~~attributive vs. predicative adjectives to add the copula where needed~~ (C)
3. if no adverb entry, look for adjectival counterpart and convert to adverb -- but no hard-coding adverbs! SEMI-DONE (TY+)


### Dict lookup/Post-processing

4. maybe... maybe try to disambiguate transitive and intransitive verbs

### Post-processing

(with candidate set)

00. remove *be*s preceding prepositional phrases (N)
0. move temporal nouns (NTs) to the proper place/end of the sentence (N)
1. move copula before adverbs (N)
2. determiners for nouns, plurality, case (n-grams) (N)
3. inflection of verbs (n-grams) -- gerunds, infinitives (N)
4. prepositions (n-grams) (N)
5. verb-initial sentences take gerunds (N)
6. prioritize CONJ over ADV at sentence boundaries