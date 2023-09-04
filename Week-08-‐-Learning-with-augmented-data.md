We finally put together the various pieces we've built over the last weeks to train a model using our augmented data. First, let's talk have a look at the augmented dataset -  

## Augmented Dataset 

For a quick recap, after collecting sentences and RDF triples from Wikipedia and DBpedia respectively, we intend to use a 2-stage alignment process to construct our dataset. The first stage, called candidate generation, involves using syntactic and semantic similarity measures to identify potential candidates. In the second stage, we use an off-the-shelf model finetuned on the XNLI task to select candidates.   

### Stage 1 
Last week we finalized our approach for the first stage aligner. We will use a combination of syntactic similarity computed using TF-IDF vectors and semantic similarity computed using a sentencebert model finetuned on a contrastive learning task to score our samples, and classify them using a KNN classifier. We perform this for English, German and Irish. The statistics of the stage 1 aligned data are listed in the table below  

| Language | Entities | Sentences (avg) | Sentence-Fact pairs (avg) |
|----------|----------|-----------------|---------------------------|
| English  | 512436   | 3.97            | 6.21                      |
| German   | 496749   | 3.10            | 4.70                      |
| Irish    | 21271    | 2.71            | 4.11                      |

### Stage 2 
We now use an [off-the-shelf](https://huggingface.co/alan-turing-institute/mt5-large-finetuned-mnli-xtreme-xnli) mT5-large model trained on the XNLI dataset to identify the "entailments" from this set of sentence-fact pairs, with the premise as the sentence and the fact as the hypothesis.  
First, let's look at how accurate we can expect this process to be. We are concerned more about precision than recall (which will become evident when I describe the training process). On the positive pairs from the evaluation dataset, this process gives a precision of 0.98. That's a strong baseline that we can proceed with.  

The results of the step are listed below   

| Language | Sentences | Facts (avg) |
|----------|-----------|-------------|
| English  | 627371    | 1.65        |
| German   | 476856    | 1.72        |
| Irish    | 18022     | 1.58        | 

With this, we finally have our dataset ready for use. 

## Learning with noisy data  
### Quantify noise   
The training process is based on a similar approach used for learning from noisy data for the task of machine translation, introduced [here](https://arxiv.org/abs/1809.00068). The idea when you have a small trusted dataset and a large noisy dataset, intelligent use of the noisy dataset can help improve performance. A noisy sample will include some useful signals along with some, as the name suggests, noise.    

The first task is to quantify the noise. Let's start with two datasets - the noisy dataset, and the extended dataset which is a combination of the trusted and the noisy dataset. Say we have a language model trained on each of the datasets. Now, given a sentence, we can obtain its probability from both the noisy language model and the "denoised" language model. If a sample is given a higher probability by the denoised model, it is likely to be of higher quality. This difference in probability is used to quantify the noise in each sample in our extended training set. We use the mT5-small model for this process.    
For a sanity check, this process should give a high, positive score to the trusted dataset, and a negative score to the synthetic dataset. Indeed, this premise holds, as can be seen the next table   
| Dataset   | Language | Mean   | Std   | %positive |
|-----------|----------|--------|-------|-----------|
| synthetic | en       | -1.064 | 0.770 | 0.010     |
| synthetic | ga       | -0.935 | 0.683 | 0.007     |
| synthetic | de       | -1.070 | 0.720 | 0.005     |
| trusted   | en       | 1.658  | 0.622 | 1.000     |
| trusted   | ga       | 1.871  | 0.776 | 1.000     |
| trusted   | de       | 1.783  | 0.665 | 1.000     |

### Annealed training 
This is a kind of curriculum learning in which the model is iteratively exposed to samples with lower noise, starting with noisy data and ending with the highest quality samples. In the first pass, the model is exposed to the complete extended dataset. The percent of noisy data is then decreased to top 50% of the extended dataset, then 25% and then finally to only the samples with no noise (i.e positive difference) 
We use the mT5-model to test our approach. The results after every pass are listed below -  


| Noisy data %tile                 | en    | de    | ga   |
|----------------------------------|-------|-------|------|
| 100%                             | 20.68 | 18.07 | 5.02 |
| 50%                              | 20.84 | 17.83 | 4.83 |
| 25%                              | 21.40 | 18.12 | 4.93 |
| 0%                               | 21.69 | 18.13 | 4.98  |
| Only trusted data (non-annealed) | 20.75 | 17.17 | 5.04 | 

As can be seen, the approach results in better results.   

