We see the intended use case of the AGATHA system in general and especially its visualization part in a free and open-ended exploration because of the nature of literature-based discovery itself. We tried to provide a user as much freedom and customization as possible, but at the same time we made some steps to pre-compute what we can to cut down the time required for hypotheses exploration.

If you want to learn more about the idea behind AGATHA project, please check our [Introduction to Concept wiki-page](https://github.com/IlyaTyagin/AgathaSemanticVisualizer/wiki/Introduction-to-Concept).

The overall pipeline can be broken down into several steps, which we cover in this tutorial.

# Examining the database

The whole hypothesis generation process starts with defining of what area of interest should be covered. Since currently we work on a COVID-19-related task, we assume that domain experts would be interested in how COVID-19 goes with different types of concepts, such as:
- ‘Sign or Symptom'
- 'Disease or Syndrome'
- 'Amino Acid, Peptide, or Protein'
- 'Gene or Genome'
- 'Pharmacologic Substance'

These concept types came from [UMLS semantic types list](https://metamap.nlm.nih.gov/SemanticTypesAndGroups.shtml). They are crucial for performing structural predictions and for ranking purposes, this is what AGATHA system was originally designed for.

The 5 abovementioned semantic types are just a subsample of a much larger collection, which can be found in [UMLS Metathesaurus](https://www.nlm.nih.gov/research/umls/knowledge_sources/metathesaurus/index.html), but we believe that these types might be a good start for initial demonstration of what AGATHA system is capable of and how COVID-19 interacts with different types of biomedical concepts.

We suggest domain experts start their investigation from examining [the provided spreadsheet of pre-computed AGATHA scores](https://docs.google.com/spreadsheets/d/1EvWjB7J-Ou8-9w7NRYlZCmt8tp0lPn6nobL9bQ5iTSA/edit#gid=0). We kindly remind that the scores are within the unit interval range [0,1], but different scores should not be compared directly. More info about the scores can be found there.

We ran AGATHA system and let it generate pairwise scores for pairs like  
COVID-19 -> TARGET TERM 1  
COVID-19 -> TARGET TERM 2  
…  

All the target terms from the spreadsheet belong to each of 5 categories listed above. The spreadsheet contains more than 137.000 different target terms and pre-computed scores for them. Each AGATHA query involves some randomness, and scores might fluctuate slightly. Thus, we provide an average score between 3 runs and a standard deviation to improve reproducibility.

The **‘target_semantic_type’** column in the spreadsheet contains the filter, which can be used to pick only a specific category of pairs a domain expert may be interested in:

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/IlyaTyagin/AgathaSemanticVisualizer/images/01_semTypes.PNG" height="400">
</p>

For ranking purposes, we always restrict our analysis to only one target semantic type and compare scores between pairs, which target terms belong to the semantic type of our choice. For example: we can compare scores between the pairs:

`COVID-19 -> CD69 protein` and `COVID-19 -> isohalobacillin`  

because both target terms (CD69 protein, isohalobacillin) belong to the same semantic type (Amino Acid, Peptide, or Protein)

However, we would not compare pairs which target terms belong to different semantic types (e.g., `COVID-19 -> CD69 protein` and `COVID-19 -> Proton pump inhibitor allergy`).

## Optional: running a custom query

If a user would like to run a custom query/group of queries, it is also possible to do so. For that we made the [AGATHA Term Database](http://aacs.opalstacked.com/TermDB), which contains all the terms available for querying. The database is searchable (it includes all synonyms per concept used in UMLS Metathesaurus) and provides a UMLS code per each concept:

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/IlyaTyagin/AgathaSemanticVisualizer/images/03_termDB.PNG" height="200">
</p>

These UMLS codes are then used to be submitted to “Submit your AGATHA query” form.

# Requesting the visualization 

After the table with scores is investigated/a domain expert came up with their own pairs, it is time to pick one or several pairs for further visual analysis. For that we made [a simple form](https://forms.gle/5rbEz4pLTfysfiFJ9) where a domain expert can submit their queries: source term, target term and email for notification purposes (not required):

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/IlyaTyagin/AgathaSemanticVisualizer/images/04_submit_agatha_query.PNG" height="500">
</p>

The visualization generation is a computationally expensive process, which takes from an hour up to a day to get done. Once visualization is generated, it will be added to available visualizations list and can be selected in Agatha Semantic Visualizer main window:

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/IlyaTyagin/AgathaSemanticVisualizer/images/02_pick_a_vckpt.PNG" height="200">
</p>

We also included a couple of pre-generated visualizations for demonstrative purposes in case if domain experts just want to get a feel of the system.

# Exploration 

When the requested visualization is in the list, the next step is to go to [AgathaHypothesisSpace](http://aacs.opalstacked.com/AgathaHypothesisSpace) web application and load it using “Pick a checkpoint” menu and then click “Load Session” button. It might take a couple of seconds, but then a fully functional Hypothesis Space window should appear:

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/IlyaTyagin/AgathaSemanticVisualizer/images/05_AHS_window.PNG" height="500">
</p>

From there a domain expert can also go to Corpus Explorer window by clicking “Open Corpus Explorer” button:

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/IlyaTyagin/AgathaSemanticVisualizer/images/06_corpus_explorer_window.PNG" height="500">
</p>

Now the hypothesis exploration itself can be started!

A domain expert might also need to understand what each interface element does, for that they can visit [Interface walkthrough wiki page](https://github.com/IlyaTyagin/AgathaSemanticVisualizer/wiki/Interface-walkthrough).

## What exactly Semantic Visualizer shows

Semantic Visualizer's input data is a set of sentences (corpus), which are within a "cloud" around a shortest path in a large AGATHA semantic graph. These sentences are a very small fraction of the entire database AGATHA is built on, but they are meant to be as close to both source and target concepts as possible.

When we obtain the corpus for analysis, we apply a _topic modeling_ approach ([LDA or Latent Dirichlet Allocation is used](https://en.wikipedia.org/wiki/Latent_Dirichlet_allocation)) to summarize the data we have and extract implicit _topics_, which cluster the sentences in a fuzzy manner based on frequently used terms. We usually have several thousand sentences in the corpus, and topic modeling approach helps to understand what these sentences are about, group them and provide an explanation of the obtained clustering.

All instances in AGATHA database exist in a large semantic graph/network, so they are interconnected. For example, if we take a look at any term (say, `COVID-19`), it will have connections to all sentences which mention it. Additionally, thanks to deep learning technique called _graph embedding_ we also have a vectorized representation for all of these instances. It is built such that terms sharing more in common are located closer to each other in terms of their coordinate distance. We can illustrate that on the group of `COVID-19` and terms related to it:

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/IlyaTyagin/AgathaSemanticVisualizer/images/07_covid_cluster_embeddings.PNG" height="500">
</p>

If we zoom out, we can see that not only COVID-19-related terms are grouped together, but, for example, `Interferons`:

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/IlyaTyagin/AgathaSemanticVisualizer/images/08_covid_cluster_embeddings_small_scale.png" height="500">
</p>

This piece of information can be examined in the Embeddings pane.

Based on term embeddings and latent topics uncovered by topic modeling, we then calculate the coordinates of topics in latent hypothesis space, and, using a technique called KNN (K Nearest Neighbors) we construct a topical graph, which occupies the central Visualizer pane.

To construct a _hypothesis_, we calculate a shortest path between source and target terms in our topical graph _through latent topics discovered in the previous steps_. This shortest path can be found on the left pane. Due to the fact that we use a combined approach (graph embeddings for coordinate extraction and topic modeling for clustering), the topics in each shortest path provide a smooth transition between source and target terms in latent space. Shortest path can be seen as a chain, where the first node is a source term and the last node is a target term. Topics in this chain are ordered such that earlier topics have more in common with a source term and later topics have more in common with a target term. 

## Main goal of the exploration process

The main goal of the exploration process is to find a combination of parameters such that the visualizer generates good topics (which make sense) and find a shortest path in the topical graph, which would explain how source and target terms could be connected through intermediate components. This is a very creative process and it requires a lot of experimentation from a domain expert. Topic Models are also quite hard to evaluate, and there is no general instruction of how to make them work better. LDA has some tunable parameters, which are explained in [interface walkthrough page](https://github.com/IlyaTyagin/AgathaSemanticVisualizer/wiki/Interface-walkthrough). Once the parameters are tuned, all is left to do to apply the changes is to click "Reconstruct Hypothesis Space" button and wait several seconds.

## Saving results

When the exploration is done or/and some intermediate results are obtained, a domain expert can save results to refer to them later.

We provide two different saving scenarios:

* Save results on a server
* Save results on a client PC

They serve different purposes. As it was mentioned, Semantic Visualizer uses _sessions_, which contain all the information about the requested query (including intermediate variables, such as number of topics and preferred semantic types) in [pickle format](https://docs.python.org/3.8/library/pickle.html) and have '.vckpt' extension. Sessions are stored on a server and accessible through "Pick a checkpoint" menu. When button "Save (on server)" is clicked, the current state of Semantic Visualizer is written on a server, and a domain expert can return to the exploration from the point they saved their session on a server. The problem with this format is that it is intended to be used in programming environment and cannot be opened in text editor/Excel. When the session is saved on server, it should be visible in "Pick a checkpoint" menu next time Semantic Visualizer window is opened.

To save results locally in human-readable format, we implemented another saving option, which is available by clicking "Save (locally)" button. 
It saves the current state in '.txt' format and contains information about the source/target terms, currently selected shortest path, topics and so on. 
