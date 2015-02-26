### Pre-processing

1. disambiguate possessive and relative clauses
2. move locatives to the end

### Pre-processing/Dict lookup

1. POS-tag to select best word (TY)
2. attributive vs. predicative adjectives to add the copula where needed (C)
3. if no adverb entry, look for adjectival counterpart and convert to adverb

### Post-processing

(with candidate set)

0. move temporal nouns (NTs) to the proper place/end of the sentence
0. move copula before adverbs
1. determiners for nouns, plurality, case (n-grams)
2. inflection of verbs (n-grams) -- gerunds, infinitives
3. prepositions (n-grams)