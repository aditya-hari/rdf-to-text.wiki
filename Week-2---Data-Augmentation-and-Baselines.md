Some concrete work this week!  

The agenda for the first few weeks has been two-fold - setting up baselines, and getting started with the data augmentation process. Last week's hope was to knock both off the list, but unfortunately that hasn't come to pass. But we do have some progress on both fronts.  

## NABU   
![NABU](https://github.com/dice-group/NABU/blob/master/assets/architecture.jpg)   

A quick primer on NABU - NABU was the work done as part of the multilingual data-to-text project in GSoC 2020. The model architecture comprises of a Graph Attention Network encoder, and a transformer decoder.   
For the baselines, I have experimented with NABU. For this, I trained a model on Breton (arbitrary choice). Unfortunately, the results so far aren't very promising. I am currently in the process of honing down whether this is a mistake on my end during training or something else.   


## Translate test 
The results from the other baseline approach are quite promising though. The idea here was to train a model trained on generation English verbalizations from RDF-triples and simply using a machine translation model to get the outputs in our desired languages. I used an T5-small model for generating the English texts, and then used Meta's NLLB-600m model to translate them to the different languages. To improve the performance of the MT model, I performed some simply domain adaption by finetuning the model on WebNLG 2023's data pairs. The BLEU score  reported by WebNLG's official baseline for Irish for instance is ~10, while our approach attains a BLEU score of 28.  

## Data Augmentation   

![aligner](https://github.com/aditya-hari/rdf-to-text/blob/main/wiki/aligner.png)   

Finally, the data augmentation process. The idea here is to use a two-step alignment process similar to the one described in [XAlign](https://arxiv.org/abs/2202.00291). We need to align RDF triples (well, their labels) to sentences. Here's a quick summary of how -    

1. Candidate generation - The first step is to identify potential candidates for our parallel corpus. This will done by picking sentence-fact pairs based on syntactic and semantic similarity. For syntactic similarity, we will use TF-IDF scores (after translating the sentences to English) while for semantic similarity we will use simple cosine similarity based on word embeddings from multilingual models such as XLM-Roberta. For every sentence, the top-k facts based on the scores are retained, while removing any sentences which don't have any fact with a score above a certain threshold.   
2. Candidate selection - Now that we have a set of candidates, we need to identify the sentence-fact pairs which are aligned. For this, we will use distant supervision. We use a model finetuned on the XNLI task, and use it to classify sentence-fact pairs as entailments or contradictions. The entailments are retained, giving us our desired silver standard dataset.  


The sentences we obtain from Wikipedia, the RDF triples we obtain from DBpedia. I am done with extracting a few hundred sample articles and their corresponding DBpedia entities. The next step is collect their relevant properties, and to begin the alignment process. The first step of the two-step alignment process would involve using TF-IDF scores and cosine similarity scores to identify candidate facts for every sentence. Next, we'll use a distant supervision based approach and utilize a fine-tuned XNLI model to identify the facts that are actually entailed by the candidate sentences. 

That's all for this week! 