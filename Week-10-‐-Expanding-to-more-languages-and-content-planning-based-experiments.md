<TODO - Adding results and interpretation of results>   

Hello! By this point we've got a pretty good grasp of our approach and are seeing promising results, so the focus of this week has been on expanding the process to more languages (including a new dataset!). Additionally, I've also tried some experiments for ablations and to explore the viability of content planning based approaches.  

## New languages - Russian, Hindi, and Irish re-done  

### Russian and Irish 
Expanding the process to Russian was trivial, since there's more than enough data to build a dataset of substantial size. The statistics of the data collected for Russian are listed below  

We had a problem with Irish last time. The synthetic dataset we ended up with was pretty small, especially compared to the other languages. This was due to the fact that we were using the DBpedia abstracts dataset as our resource, which is pretty limited for Irish. So instead, I decided to experiment with using entire Wikipedia articles instead of just the abstracts for Irish. However, the results were unfortunately disappointing. Using abstracts, we ended up with 87,491 candidate sentence-fact candidates, which resulted in 18,022 synthetic pairs. Using entire articles, the numbers were 119,438 candidates and 22,352 synthetic pairs. The increase is quite insignificant.   
 
### Hindi  
A brand new language, which you cannot find in the WebNLG dataset! The purpose of including this language was to test our approach's ability to generalize to new datasets, particularly if they have different distributions or are derived from different sources. For Hindi, we use the XAlign dataset. Our data augmentation approach is based largely on the approach put forward by this work with some variations such as using a classifier to score the candidates. There is however a problem with the XAlign dataset - it does not include any human annotated examples besides the test dataset, which we obviously cannot use during training. So we turn back to the WebNLG dataset.  
We use machine translation to translate the training split of WebNLG to Hindi, and use this as our trusted data source for the scoring process. For the synthetic data, we rely on XAlign. This accomplishes two ends - 
- XAlign's dataset was created using Wikidata as the source of RDF triples, while we use RDF triples. However, since both use only the English labels, good performance would indicate that the approach is capable of generalizing to relations not seen before as long as they're expressed in natural English.  
- XAlign's paper already reports results obtained using the synthetic dataset created. An improvement on this performance using the same data would highlight the merits of the annealing based approach.   
 
The results of the Hindi dataset are reported below. Note that evaluation was conducted on XAlign's Hindi test data, which as mentioned earlier is human annotated.    

## Ablations   
To comprehensively establish the merits of our approach, it is important to conduct ablation studies and empirically evaluate the value added by different steps of the process. I've worked on two kinds of ablations this week, which are explained below  

### Iterative training using only noisy data  
Our iterative, annealing based training includes the trusted data in every iteration, as suggested in existing literature. We instead experiment with including only noisy data to understand how much the process benefits from getting exposed to progressively cleaner noisy data before finally being exposed to clean data.  

### Non-iterative training using cleaner noisy data  
Instead of training on progressively cleaner data, we experiment with training directly on the cleanest data to understand if the iterative process really provides a benefit.   

## Content planning based experiment  
Content planning can loosely be understood to mean creating a content plan based on which the generation takes place. One idea to combine this with the augmented dataset is to use a content planner to re-order the input facts, which currently are randomly ordered. Any utility through this relies on the assumption that the order of facts is in fact important for generation, which is not a given. So, to first establish whether this is a viable strategy, I trained a model on the trusted dataset but with the input now randomly ordered. If the performance is comparable to previous results, then this approach is unlikely to result in improvements. The results are reported below   