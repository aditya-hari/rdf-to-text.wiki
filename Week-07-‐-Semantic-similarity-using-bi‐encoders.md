Last week we trained an RDF-encoder and used it to trained it using a bi-encoder and contrastive loss to devise a way to compute semantic similarity between RDF triples and sentences. We used a RoBERTa model encoder trained from scratch as our RDF encoder and a pre-trained SentenceBERT model as our sentence encoder. Sound in theory, but as we found out, unfortunately not so in practice. This week I've been experimenting with quantifying the performance of this method, and coming up with better methods.  

## Evaluation Method  
 
We created a dataset for training our bi-encoder on contrastive loss. The positive samples in this dataset are RDF-text pairs picked from WebNLG, while the negative samples are created by randomly permuting samples. In total, we have ~37,000 positive samples and ~500,000 negative samples to reflect the kind of distribution we can expect from our data collection process.  

For evaluation, the idea is to use the evaluation split of WebNLG's dataset, along with some randomly sampled negative samples, to quantify our method's ability to distinguish correct pairs from the incorrect ones. Say we have a model that given an RDF triple ```r``` and a sentence ```s``` gives us the embeddings for both as ```M(r)``` and ```M(s)``` respectively. We then compute the similarity between the two using cosine similarity - ```cosine_similarity(M(r), M(s)```. We can now use simple classification methods trained on the training split such as KNN, SVM, logistic regression etc. to classify these as positive or negative. Then when we can simply use F1 sore to quantify the accuracy of our methods.  
In my experiments, I found KNN with k=3 to perform the best, and in the subsequent section we will dive into the results of different models using this as our classification method.  

## Evaluation Results  

I experimented with several models and techniques for this approach. Starting with an off-the-shelf model, we experiment with continued pretraining on the RDF corpus, and fine-tuning on the contrastive learning task. The results are enlisted the table below -   

 
| Model   | Pretrained | Finetuned | F1   |
|---------|------------|-----------|------|
| RoBERTa | Yes        | Yes       | 0.74 |
| Sbert   | No         | No        | 0.78 |
| Sbert   | Yes        | No        | 0.82 |
| Sbert   | No         | Yes       | 0.87 |
| Sbert   | Yes        | Yes        | 0.87 |  


But remember that we also have syntactic similarity scores available for every sample. What if we use both features to classify our samples? The results are listed below    
 
| Model   | Pretrained | Finetuned | F1   |
|---------|------------|-----------|------|
| RoBERTa | Yes        | Yes       | 0.82 |
| Sbert   | No         | No        | 0.83 |
| Sbert   | Yes        | No        | 0.84 |
| Sbert   | No         | Yes       | 0.89 |
| Sbert   | Yes        | Yes        | 0.88 |  

As can be seen, a combination of the  sentencebert just fine-tuned on the contrastive learning task performs best. Going forward, we will use this as our model for semantic similarity. For completion's sake, using just syntactic scores gives an F1 score of 0.82     


