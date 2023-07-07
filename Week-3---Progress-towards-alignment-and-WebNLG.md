## WebNLG 2023 
The dataset we are using for this task is the same as the one that was put forward as part of WebNLG 2023. So I decided to submit a simple baseline for the shared task. This will also serve as a baseline to compare our eventual modelling attempts against. The idea behind the baseline was to test a hypothesis that I had recently read about [here](https://arxiv.org/abs/2305.14240). The gist of it is that the translate-test baseline can, with a few tricks, offer competitive performance, and for the tasks studied as part of the paper, perform even better than multilingual models and translate-train.     
The authors proposed using two tricks - MT adaption, which involves finetuning a MT model on the domain pertinent to your data, and translation adaption, which involves using training data that includes the translation artifacts that will be present in the testing data post translation. The latter does not make sense for this task, as the input is always in English. So the former was the only thing we could experiment with. To accomplish this, I finetuned an NLLB model on the parallel corpus provided as part of WebNLG 2023. The BLEU scores achieved by this model for different languages are listed below -   
 
1. Welsh - 20.97 
2. Irish - 15.66 
3. Maltese - 16.49   
3. Russian - 36.01  
 
These are promising numbers for a method that is relatively simple and requires very little data.  

## Alignment  
The alignment pipeline is nearly complete. To recap, we aim to automatically align sentences from Wikipedia articles (in different languages) to DBpedia triples (in English). This needs to be done in a two step process - the first to identify candidate sentences which are closely related to facts based on syntactic and semantic similarity measures, and second to ensure that the sentences are indeed entailed by the facts using distant supervision. The first step is nearly complete for a sample dataset in English, Portuguese and German. Since this toy dataset is quite small in size, I relied on just API calls to DBpedia to fetch the relevant triples. For the full dataset, I will need to use a locally hosted DBpedia dump to avoid hitting the rate limits. Once the syntactic and semantic scores are computed, I will use a fine-tuned XNLI model to identify the sentence-fact entailment pairs, completing the process.   


As per the original proposal, the data augmentation and the establishment of baselines should be done by Week 5. As we head into Week 4, we are actually done with establishing a few different baselines for the new dataset, and nearly done with the alignment exploration. Ideally, we will be a week ahead of schedule by the time we are done with both steps.  