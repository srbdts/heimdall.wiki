# Precision, recall and F-score

We evaluated Heimdall by computing its precision and recall on the PPCEME (1500-1700) and PPCMBE (1700-1914). 
Precision reflects the share of foreign words retrieved by Heimdall that are genuinely foreign words. Recall reflects the share of genuinely foreign words that Heimdall retrieved. There is always a trade-off between the two metrics: if you want Heimdall to be very precise and only tag the sequences it is absolutely certain about, you're likely to do pretty poor on recall, as a lot of foreign sequences will be missed out on. If you want to maximize recall by finding as many of the foreign sequences in your text, there is a chance that Heimdall will also retrieve some native sequences, and precision will suffer. To ensure that precision and recall are balanced, the F-score is a useful metric. F-score combines precision and recall, and it penalizes situations where precision and recall diverge, rewarding cases where both precision and recall are consistently high. 

Computing precision and recall can be a bit tricky. In the next paragraph, we will explain how we went about in computing precision and recall with the Penn Parsed Corpora as Gold Standard. If you're not so much interested in how we measured the performance, but just want to know how it actually performed, feel free to skip this section and go straight to the results below.

## Measuring precision in the Penn Parsed Corpora

## Measuring recall in the Penn Parsed Corpora

# Results
## Performance on PPCEME (1500-1700)

## Performance on PPMBE (1700-1914)
