# Algorithm design

The Heimdall tagging algorithm consists of two parts. First, Heimdall estimates for each *word* individually what the chances are that it belongs to the default language one of the foreign languages. Then, when it has computed such estimates for all words in the text, it detects *sequences* written in a foreign language by comparing the foreign-language-estimates of consecutive words.

## Word-level estimates

Heimdall bases its estimates on the frequency of character trigrams in all languages involved. The basic idea is that if a word consists of trigrams that are considerably more frequent in one of the foreign languages than in the default language, the word probably belongs to that language. We picked trigrams because it's still a relatively limited set, and three characters is enough to capture a fair number of morphemes (such as the suffices "ion", "ity", "us", "ing"), which are useful predictors to tell the various languages apart.

In order to estimate how likely it is that a word is written in a particular language, Heimdall needs to know how often a trigram occurs in every language. To that end, we compiled an English, a French and a Latin reference corpus by assembling all EEBO files written in those languages. We lowercased the texts, replaced long 'ſ' by a regular 's', and tokenised them simply by treating all spaces as word boundaries. We then padded every word in the corpus with a leading and trailing space, and used a sliding window of size 3 to compute the frequencies of all trigrams in the corpus. 

[tekening van sliding window]
Afterwards, we converted the raw frequencies into log probabilities by dividing the frequency of each trigram by the total number of trigrams in the corpus and take the 10-based logarithm. The language model, then, is simply a list of all trigrams in the corpus of a language, along with their respective frequencies and log probabilities. The table below shows an overview of the three most frequent trigrams for each of the language models, along with their raw frequencies in the reference corpora and their log probabilities.

[tabel met meest frequente trigrams]

With this information in mind, Heimdall is well equipped to estimate the language of a word based on its trigrams. When Heimdall is presented with a word from an input text, it normalises it in the same way as it normalised its reference corpora (i.e. capitals are lowercased, "ſ" becomes "s" and spaces are added), it collects all character trigrams, looks up their log probabilities in all language models and adds them for each model separately. As such, it's got an estimate of how "typical" the character sequences in the word are for every language.

## Sequence tagging

# Is it accurate?

While setting the hyperparameters, 
## Word length normalisation
We tried to improve the trigram estimates by dividing the trigram probability of a word by the number of trigrams it has: as the log probabilities are negative numbers, longer words will end up with a smaller probability than shorter words because they're the sum of more negative numbers. It turned out that word length normalisation did improve the accuracy of the word estimates, in particular for longer words. Without normalisation, longer words with latinate affixes (e.g. *ab*solute, *con*spiracy) were systematically judged as Latin. With normalisation, they were treated as English.

The implementation of the more accurate word recogniser had a surprising effect: with word length normalisation in place, the model actually performed significantly *worse*, with both precision and recall dropping below the levels of their unnormalized counterparts. It looks like underestimation the chances of a word being foreign is more harmful to the performance of the modal than overestimation. Here's why:

Both the normalised and the unnormalised models are good at recognizing the language of shorter words. Shorter words - often function words - are typically more frequent. This means that their character trigrams will be assigned pretty high log probabilities by the correct language model, especially in comparison with the incorrect language models. As such, an overestimation of longer words is relatively safe: a sequence of several Latin-looking English words will probably be interrupted by function words that are unambiguously English and hence recognised as English after all. If, by contrast, we make the recognition on word level stricter, we are likely to miss out on longer words that are genuinely foreign as well. When they interrupt a sequence with latinate function words, the model might become unsure, and fail to tag the sequence as foreign, even though it actually is. The upshot is that it is safer to overestimate the chances of a word being foreign on word level, because the sequence tagger will intervene. Underestimating the chances is more harmful, because it prevents the sequence tagger to function properly, and will have a detrimental effect on recall.