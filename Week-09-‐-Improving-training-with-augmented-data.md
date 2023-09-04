Hello, long time no see! Long story short, I was suffering from a bunch of health-related issues over the last month. The good news is that I'm over them now.    
 
Last time we discussed using our augmented dataset in an iterative manner to improve performance of pretrained language models. However, the numbers that we obtained were significantly worse than numbers in literature, which warranted investigation which has been the focus of this week.  

## Huggingface's WebNLG 3.0 dataset   

I have been using the dataset hosted on [Huggingface](https://huggingface.co/datasets/webnlg/challenge-2023) for the experiments. The first reason for the low numbers seemingly emerges from here. Of the 5713 test samples, over 1700 don't have any references associated with them. These are the samples from the index 1780 to 3558 and was resulting in incorrect computation of BLEU scores.   
```
>>> dataset = load_dataset("web_nlg", "release_v3.0_en", cache_dir='/scratch/')
>>> print(dataset['test']['lex'][2000])  
{'comment': [], 'lid': [], 'text': [], 'lang': []}
```  

Contrast this with an index outside that range  
```
>>> print(dataset['test']['lex'][100])
 {'comment': ['', '', ''],
 'lid': ['Id1', 'Id2', 'Id3'],
 'text': ['Olga Bondareva, born "Olga Nikolaevna Bondareva" and a student of Leningrad State University, was known for the Bondareva-Shapley theorem.',
  'Olga Bondareva is known for the Bondareva-Shapley theorem, described by Olga Nikolaevna Bondareva in Leningrad State University.',
  'Olga Bondareva, birth name Olga Nikolaevna Bondareva, graduated from Leningrad State University. She is known for the Bondareva-Shapley theorem.'],
 'lang': ['', '', '']}
```
Fixing this immediately gives our results a bump.  
 
## Hyper-parameter tuning and single language models   
We retrain the models with different hyper-parameters. Specifically, we follow the hyper-parameters reported in [previous works](https://arxiv.org/pdf/2007.08426.pdf) that experimented using pretrained language models for graph-to-text tasks, with a linearly decaying learning rate of 3e-5. It's worth noting that this work organizes the input in a different manner to ours, with the input graph linearized using three tags - ```<H>, <R>, and <T>``` indicating the head, relation and tail of every RDF triple. We on the other hand use the pipe symbol ```|``` to separate the three, with a special tag ```<TSP>``` separating different triples. Experimenting with both revealed stronger performance with the latter, which has been reported here.   
 
We previously experimented with training a unified model for every language, with a prefix indicating the desired language, such as "Generate Welsh: ". We now instead use a single model for every language, since there are works in literature that suggest that this generally results in stronger performance.     
 
## Results   


First let's look at the results of the iterative training process for English, trained using a T5 model, and German using an mT5 model.  

Noisy data %tile | en (T5) | de (mT5)  
-- | -- | --  
50% | 39.68 | 16.77 
25% | 43.94 | 27.16  
0% | 44.68 | 32.67  
Trusted Data (TSP) | 43.03 | 31.69  

A lot better than the previous number!    
It's worth digging deeper into these numbers. Our iterative training process using synthetic data exposes our model to a wider variety of data, which hypothetically should result in stronger performance when the test data is related to different entities and domains than those present in the training data. As expected, this is reflected in the performance of our models.   



Noisy data %tile | Seen | Unseen entities | Unseen categories
-- | -- | -- | --
50% | 45.12 | 41.21 | 35.15   
25% | 52.61 | 44.22 | 36.05
0% | 54.05 | 44.52 | 36.45
Trusted Data | 54.62 | 41.99 | 32.88


The increase in performance for unseen categories and unseen entities is sizeable, highlighting the utility of our method. Our future experiments will focus on pushing these numbers even higher and establishing the results for more languages as we push towards the completion of the project.   
 
