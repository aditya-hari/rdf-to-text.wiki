Hello!  

With the experiments getting rapidly wrapped up, the focus for the last few weeks will be on documenting and organizing the code such that it can be reused by anyone interested, and perhaps built upon in the future without re-inventing the wheel. Parallelly, I am working on a final report documenting the complete process from start to finish.    
This week, I will be discussing the code which is nearing its complete state. I have created a new repository for the final code, since the pieces in this repository are quite fragmented and difficult to parse and use. The new repository can be found [here](https://github.com/aditya-hari/multlingual-rdf-to-text)  

```
├── data_augmentation 
|  ├── preprocessing
|  ├── stage-i
|  ├── stage-ii 
├── other_baselines
|  ├── nabu
|  ├── translate_test
├── data 
|  ├── processed
|  ├── synthetic
|  ├── outputs
└── training_plm
```

The purpose of this blog is to give an overview of how the code is organized. Instructions for how it can be used can be found in the repository in the various READMEs.  

## Data Augmentation  

This section of the code can be used to create the synthetic dataset that has been used as part of this project. This is perhaps the section that requires the most explanation, giving the many moving parts it involves. 

### Preprocessing  
```
├── preprocessing
|  ├── filter_by_category.py
|  ├── ontology_property_corpus.py
|  ├── process_abstracts.py
|  └── translate_and_merge.py
```
The code expects the input data to be in a certain format before the alignment process, and the preprocessing scripts are responsible for this  step.  
The ```ontology_property_corpus.py``` and ```process_abstracts.py``` scripts are expected to be run first. The first parses the DBpedia dumps and creates a corpus of entities matched to their properties (forward properties, chain properties, and reverse properties), while the latter parses abstract dumps in different languages and maps them to their universal IDs. This is necessary since each language variant of DBpedia has its own unique entity title. Since we rely on only the English RDF triples as our input, we need to find the equivalent English entity for every language variant.     
Next, the ```filter_by_category.py``` script is used to filter the ontology property corpus created by the previous scripts according to specific categories such as People, Architecture etc. Finally, the ```translate_and_merge.py``` script is used to translate the abstracts from their native language to English and merge these translations with the filtered corpus.    

### stage-i 
```
├── stage-i
|  ├── utilities
|  |  ├── contrastive.py
|  |  ├── semantic_score_trusted.py
|  |  └── syntactic_score_trusted.py
|  ├── get_candidates.py
|  └── get_similarity.py
```

This is first stage of alignment, in which semantic and syntactic similarity scores are used for candidate generation. Compared to previous works, we use a KNN-based classifier to identify candidates rather than simple thresholds. Additionally, for computing semantic similarity, a model finetuned on a contrastive learning task is used. The ```utilities``` directory contains the code for performing these steps.   
```get_similarity.py``` is used to then score the sentences according to their syntactic and semantic similarity, and ```get_candidates.py``` is finally used to generate the candidates based on the scores and the KNN classifier.  

### stage-ii 
```
├── stage-ii
|  ├── run_xnli.py
|  └── merge_entailments.py 
```
The second stage of the alignment process is responsible for candidate selection based on the candidates generated in the first stage. ```run_xnli.py``` is used to classifiy fact-sentence pairs as entailments. ```merge_entailments.py``` is then used to merge all the entailing facts pertaining to a single sentence to create the final fact-sentence pair.   

## Training PLMs
```
├── training_plms
|  ├── scoring.py
|  ├── train_annealing.py
|  └── train_vanilla_model.py
``` 
Studying the performance of pretrained language models (PLMs) has been a major focus of this project, and this section contains the code used for this process.  
```train_vanilla_model.py``` is used to train a PLM using Hugginface's trainer API. Training in an iterative manner in which noiser samples are annealed as the training progresses was also explored in this project, and ```train_annealing.py``` contains the custom training loop used for this. Note that this requires the samples to be scored according to the difference in their probability according to a noisy model and a denoised model, which is done through ```scoring.py``` 

## Other Baselines 
```
├── other_baselines
|  ├── nabu
|  └── translate_test
|  |   ├── nllb_training.py
|  |   └── nllb_inference.py 
```  
This contains the code used for the different baselines explored.  
```nabu``` contains the code used to train the NABU model put forward by the previous iteration of this project under DBpedia.  
```translate_test``` contains a simple baseline based on machine translation. First, an MT-model is finetuned on the domain using ```nllb_training.py```, and then finetuned on the task using ```nllb_training.py```  

 