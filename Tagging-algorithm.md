# Algorithm design

The Heimdall tagging algorithm consists of two parts. First, Heimdall estimates for each *word* individually what the chances are that it belongs to the default language one of the foreign languages. Then, when it has computed such estimates for all words in the text, it detects *sequences* written in a foreign language by comparing the foreign-language-estimates of consecutive words.

## Word-level estimates

Heimdall bases its estimates on the frequency of character trigrams in all languages involved. The basic idea is that if a word consists of trigrams that are considerably more frequent in one of the foreign languages than in the default language, the word probably belongs to that language. We picked trigrams because it's still a relatively limited set, and three characters is enough to capture a fair number of morphemes (such as the suffices "ion", "ity", "us", "ing"), which are useful predictors to tell the various languages apart.

In order to estimate how likely it is that a word is written in a particular language, Heimdall needs to know how often a trigram occurs in every language. To that end, we compiled an English, a French and a Latin reference corpus by assembling all EEBO files written in those languages. We lowercased the texts, replaced long 'ſ' by a regular 's', and tokenised them simply by treating all spaces as word boundaries. We then padded every word in the corpus with a leading and trailing space, and used a sliding window of size 3 to compute the frequencies of all trigrams in the corpus. 

Afterwards, we converted the raw frequencies into log probabilities by dividing the frequency of each trigram by the total number of trigrams in the corpus and take the 10-based logarithm. The language model, then, is simply a list of all trigrams in the corpus of a language, along with their respective frequencies and log probabilities. The table below shows the five most frequent trigrams for each of the language models, along with their log probabilities.

Rank | Early Modern English | Early Modern French | Medieval Latin
--|--|--|--
1 | "the" (-1.60) | " de" (-1.93) | "um " (-2.15)
2 | " th" (-1.62) | " le" (-2.02) | " in" (-2.23)
3 | "he " (-1.81) | "de " (-2.03) | " qu" (-2.24)
4 | "and" (-1.96) | "es " (-2.05) | "us " (-2.24)
5 | " nd" (-1.99) | " qu" (-2.07) | "is " (-2.27)

With this information in mind, Heimdall is well equipped to estimate the language of a word based on its trigrams. When Heimdall is presented with a word from an input text, it normalises it in the same way as it normalised its reference corpora (i.e. capitals are lowercased, "ſ" becomes "s" and spaces are added), it collects all character trigrams, looks up their log probabilities in all language models and adds them for each model separately. As such, he computes an estimate of how "typical" the character sequences in the word are for every language.

<img src="https://github.com/srbdts/heimdall/blob/master/img/king.png" width=650/>

To make the model more robust, Heimdall does not use the raw probabilities of the words in the various languages to make its judgements. Instead, the probabilities are converted into scores. A word is assigned a score of 0 if its probability in the default language is higher than its probability in the foreign language. The score of 0.5 is assigned when it's more likely in the foreign language as in the default language. If the probability of a score in the foreign language outweighs that in the default language *and all other foreign languages* by a large margin, it gets assigned a score of 1. For more information on how this margin is set, see the "Parameter settings" page in this Wiki. (LINK)

Because the score of a word relies on its probability in the reference language and *all* foreign languages, the foreign languages compete with each other as well. This has implications for the sensitivity to each language individually: if a French word is easily recognised as "not English", but looks somewhat like Latin, it will receive a score of 0.5 when Heimdall is set to detect both Latin and French, but a score of 1 when Heimdall is only actively looking for French. Bear this in mind when you select your languages: if a language is hard to detect, it might be better to have Heimdall look for that language alone, to lower the competition it is faced with. The downside is that sequences in another foreign language (one that Heimdall isn't looking for at that moment) will probably be ascribed mistakenly to that foreign language as well.

## Sequence detection

Once Heimdall has an estimate of how likely certain words are in certain languages, it proceeds to detect sequences. Heimdall tries to spot these sequences in a single pass over the dataset.

# Word length normalisation?
Longer words have more trigrams than shorter words. At first, it seemed fair to divide each word's log probability by the number of trigrams the word contains: as the log probabilities are negative numbers, longer words will end up with a smaller probability than shorter words because they're the sum of more negative numbers. Indeed, we found that word length normalisation improved the accuracy of the word estimates, particularly so for longer words. Without normalisation, longer English words with latinate affixes (e.g. *ab*solute, *con*spiracy) were systematically judged as Latin. With normalisation, they were treated as English.

However, the implementation of the more accurate word recogniser in the eventual model had a surprising effect: with word length normalisation in place, the model performed significantly *worse*, as both precision and recall dropoped below the levels of their unnormalized counterparts. It looks like underestimating the chances of a word being foreign is more harmful to the performance of the modal than overestimating. Here's why:

Both the normalised and the unnormalised models are good at recognizing the language of shorter words. Shorter words - often function words - are typically more frequent. This means that their character trigrams will be assigned pretty high log probabilities by the correct language model anyway, especially in comparison with the incorrect language models. As such, an overestimation of longer words is relatively safe: an English sequence of several Latin-looking English words will probably be interrupted by function words that are unambiguously English, and will hence be recognised as English after all. If, by contrast, we make the recognition on word level stricter, we are likely to miss out on some longer words that are genuinely foreign. When they interrupt a sequence with latinate function words, the model - designed to be on the safe side - might become unsure, and fail to tag the sequence as foreign, even though it actually is. The upshot is that it is safer to overestimate the chances of a word being foreign on word level, because the sequence tagger will intervene. Underestimating the chances is more harmful, because it prevents the sequence tagger from functioning properly, and will have a detrimental effect on recall.