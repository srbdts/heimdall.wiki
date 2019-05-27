# Precision, recall and F-score

We evaluated Heimdall by computing its precision and recall on the PPCEME (1500-1700) and PPCMBE (1700-1914). 
Precision reflects the share of foreign words retrieved by Heimdall that are genuinely foreign words. Recall reflects the share of genuinely foreign words that Heimdall retrieved. There is always a trade-off between the two metrics: if you want Heimdall to be very precise and only tag the sequences it is absolutely certain about, you're likely to do pretty poor on recall, as a lot of foreign sequences will be missed out on. If you want to maximize recall by finding nearly all of the foreign sequences in your text, there is a pretty high risk that Heimdall will also retrieve some native sequences, and precision will suffer. To ensure that precision and recall are balanced, the F-score is a useful metric. F-score combines precision and recall: it penalizes situations where precision and recall diverge and rewards cases where both precision and recall are consistently high. 

Computing precision and recall can be a bit tricky. In the next paragraph, we will explain how we went about in computing precision and recall with the Penn Parsed Corpora as Gold Standard. If you're not so much interested in how we measured the performance, but just want to know how it actually performed, feel free to skip this section and go straight to the results below.

## Measuring precision in the Penn Parsed Corpora
We measured precision on word basis as well as on sequence basis. The word-level scores indicate the proportion of words retrieved by Heimdall were in fact foreign. The sequence-level scores indicate how many of the sequences retrieved by Heimdall were foreign in their entirety. Punctuation and numbers have been disregarded, because they are language-invariant.

## Measuring recall in the Penn Parsed Corpora

Just like precision, we computed recall for individual words as well as sequences. We first extracted all sequences of foreign words (and language invariant items, such as punctuation and numbers) from the Penn corpora. We then removed all sequences shorter than Heimdall's minimum sequence length (based on its settings of that particular run), and compared the others to the ones retrieved by Heimdall. Even though keeping shorter sequences in the evaluation set would be unfair - if they're shorter than Heimdall's cut-off threshold, it simply can't detect them -, there is a clear trade-off, as the removal of short sequences will artificially boost Heimdall's recall scores. This is especially the case when the minimum sequence length is set too high: because it is easier to retrieve long sequences than short ones, Heimdall is more likely to detect all of the 10+ sequences than all of the 5+ sequences and recall will be considerably higher in the 10+ case. This, however, is not necessarily a desirable result. If Heimdall is set only to retrieve sequences longer than 10 words, it will miss out on a lot of (shorter) foreign sequences in the corpus, despite its elevated recall scores. As such, it makes sense to favour a lower minimal sequence length with sufficient recall over a longer sequence length with nearly perfect recall, because (too) many short foreign sequences will go unnoticed in the latter case.

# Results

Even though the Penn Parsed Corpora have been tagged for foreign words, the tags do not distinguish between various languages. Under the assumption that most of the foreign languages in the Penn Parsed corpora will be French and Latin, we will have Heimdall detect both French and Latin sequences, and compare the joint result against the number of words tagged as foreign. This means that the actual scores will probably be somewhat higher: if the corpus contains some German that is not retrieved by Heimdall (because it wasn't trained to look for it), recall will appear lower than it is in reality.

## Performance on PPCEME (1500-1700)

## Performance on PPMBE (1700-1914)
