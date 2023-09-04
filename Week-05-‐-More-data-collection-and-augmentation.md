While the data augmentation pipeline is complete, I had only used it to generate data using a toy dataset with limited articles. This week, I focused on scaling it up to tens and thousands of articles compared to the hundreds before. This is necessary not just to create the complete synthetic dataset, but also to train our RDF encoder.    

## Data Source 
The first question is where you get the data from. [DBpedia has everything we need](http://dev.dbpedia.org/Download_DBpedia), albeit in slightly fragmented sections that we will need to piece together. Let's do an inventory of the things we need -  

### Article texts    

This is one piece of the puzzle, the sentences from Wikipedia which we will align with the RDF triples. We need this in multiple languages. We will use the Abstracts dump where available, which contains the introduction section of Wikipedia articles. Note that this contains the DBpedia resource ID specific to the language. The article for Toni Kroos, for example, in German and in English are the same for our purposes and will map to the same properties, so will need to unify these to create a comprehensive dataset. Keep this in mind.   

### RDF Triples  

The next obvious requirement - the RDF triples that the sentences will be aligned with. Here, I decided to use the DBpedia Ontology properties, which can be found in the Mappings dump, specifically the objects dump and the literals dump. These are manually created, high quality properties, as opposed to say the Generic dump which contains all properties scraped from Wiki tables which contains properties such as image size, image caption etc. which are not relevant for us. 
  
Here, the heads are identified using resource tags from only the English variant of DBpedia. This is another reason why we need to find the equivalent English resource for all languages we extract texts for, since all will be paired to the RDF triples collected here.   

### Labels  

We want our RDF encoder to be generalized, for which training it on the DBpedia resource IDs is not sensible. So, for each resource, we need to find the label attached to it. DBpedia again has a dump that we can use for this.   



### Unifying language variant resources  

Finally, we need to find the common resource that every language variant maps to. The global IDs dump is of use here. It identifies language variants of a resource using a unique ID. 


With this, we have all the information necessary to construct our multilingual dataset. Now for every resource, we have the following -  
- Wikipedia text in available languages  
- Properties with it as the head (forward properties)  
- Properties with it as the tail (reverse properties)   

## RDF Corpus  

We now need to construct a corpus using which we can pretrain our RDF encoder. The corpus should contain RDF triples that are representative of the data we will see in downstream tasks that utilize such data. Taking the WebNLG representation for instance, this could be something like for an entity a   

> a | prop1 | b \<TSP\> a | prop2 | c \<TSP\> b | prop3 | d  \<TSP\> e | prop4 | a  

It contains forward properties, reverse properties, and "chained" properties ("b | prop3 | d" in this case). To emulate this, we create a synthetic dataset with the following rules  

1. We start with every forward property for an entity. If a specific property type has several triples (for instance, "AssociatedAct" for musicians which captures other musicians the subject as worked with), we randomly select a maximum of 5.    
Consider the following example   

> Sachin Tendulkar | birthPlace | Mumbai \<TSP\> Sachin Tendulkar | dateOfBirth | 24-03-1973 \<TSP\> Sachin Tendulkar | team | Indian Cricket Team  

2. We repeat the same process for reverse properties. The following properties are added to the above  

> Mumbai Indians | captain | Sachin Tendulkar \<TSP\> Arjun Tendulkar | relative | Sachin Tendulkar     

3. For an object of a triple, we randomly decide if this should be chained. We randomly select up to 3 properties where this object is the subject. The following properties are added    

> Mumbai | state | Maharashtra   

4. The string is randomly shuffled   

This helps create a diverse, varied corpus. Next week, we will use this dataset to train our RDF encoder, which will further be used in our bi-encoder.  

