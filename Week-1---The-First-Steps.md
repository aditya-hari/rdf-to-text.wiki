Hello! This is where I'll document my experience and work of the GSoC 2023 project with DBpedia on multilingual data-to-text generation. The aim of this project, in short, is to investigate different methods and modeling techniques to improve performance in multilingual data-to-text generation, the data here being RDF triples. The coding period started on 29th May, and I'll post a new update every Monday. The initial few blogs will be hosted on these Wiki pages, but once I have some significant progress and interesting results, I'll start posting them on a more public platform like Medium as well.  


## A quick introduction  

So before we begin, let's first understand the point of this project. Data-to-text generation is a problem in NLP which, as the name suggests, is about generation natural, unstructured text from "data", generally some form of structured input. In our case, we want to generate text based on RDF triples. In a more general sense, this can be thought of as generating text from knowledge graphs. Why is this important? It allows us to rapidly generate informative texts by leveraging existing resources, potentially mitigating the necessity of expensive human labour. The multilingual aspect of the problem statement is particularly notable here, as it can allow us to utilize resources available in high-resource languages like English to generate content for low-resource languages, like say Telugu or Irish.   

![RDF-to-Text, from NABU ](https://github.com/aditya-hari/rdf-to-text/blob/main/wiki/rdf_to_text.png)


## The plan  
The plan for the first week was to get started with collecting data to create a silver standard parallel corpus of RDF triples and corresponding natural text. The motivation behind it is to increase the amount of training data available since the task generally suffers from a scarcity of data compared to other NLG tasks. However, some questions had to be addressed before I could proceed with this, and this week was spent addressing those.    
First, which languages do we work on? This was easy enough to answer. Through WebNLG, we have access to high-quality albeit small datasets in Russian, Breton, Welsh, Maltese, and Irish, in addition to English. We will focus on these languages for our tasks.    
Second, where do we collect the data from? For this, I am exploring the DBpedia abstracts corpus to build on existing work rather than starting from scratch.      
Finally, as a slight detour, instead of jumping directly to data augmentation, I am also working on getting NABU - the model created as part of the previous DBpedia project on this topic - working with the new data to establish some baselines.   
 
The goal for the next week is to complete both tasks - establishing the baselines and completing the data collection process. If successful, this will shave off a couple of weeks from the tentative timeline. Fingers crossed!   