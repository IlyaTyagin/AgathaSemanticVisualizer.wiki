We see the intended use case of the AGATHA system in general and especially its visualization part in a free and open-ended exploration because of the nature of literature-based discovery itself. We tried to provide a user as much freedom and customization as possible, but at the same time we made some steps to pre-compute what we can to cut down the time required for hypotheses exploration.

The overall pipeline can be broken down into several steps, which we cover in this tutorial.

# Examining the database

The whole hypothesis generation process starts with defining of what area of interest should be covered. Since it is a COVID-19-related task, we assume a user would be interested in how COVID-19 goes with different types of concepts, such as:
- ‘Sign or Symptom'
- 'Disease or Syndrome'
- 'Amino Acid, Peptide, or Protein'
- 'Gene or Genome'
- 'Pharmacologic Substance'

These concept types came from [UMLS semantic types list](https://metamap.nlm.nih.gov/SemanticTypesAndGroups.shtml). They are crucial for performing structural predictions and for ranking purposes, this is what AGATHA system was originally designed for.

The 5 abovementioned semantic types are just a subsample of a much larger collection, which can be found in [UMLS Metathesaurus](https://www.nlm.nih.gov/research/umls/knowledge_sources/metathesaurus/index.html) but we believe that these types might be a good start for initial demonstration of what AGATHA system is capable of and how COVID-19 interacts with different types of biomedical concepts.

We suggest a user starts their investigation from examining [the provided spreadsheet of pre-computed AGATHA scores](https://docs.google.com/spreadsheets/d/1EvWjB7J-Ou8-9w7NRYlZCmt8tp0lPn6nobL9bQ5iTSA/edit#gid=0). We kindly remind that the scores are within the unit interval range [0,1], but different scores should not be compared directly. More info about the scores can be found there.

We ran AGATHA system and let it generate pairwise scores for pairs like  
COVID-19 -> TARGET TERM 1  
COVID-19 -> TARGET TERM 2  
…  

All the target terms from the spreadsheet belong to each of 5 categories listed above. The spreadsheet contains more than 137.000 different target terms and precomputed scores for them. Each AGATHA query involves some randomness, and scores might fluctuate slightly. Thus, we provide an average score between 3 runs and a standard deviation to improve reproducibility.

The **‘target_semantic_type’** column in the spreadsheet contains the filter, which can be used to pick only a specific category of pairs a user is interested in:

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/IlyaTyagin/AgathaSemanticVisualizer/images/01_semTypes.PNG" height="400">
</p>

For ranking purposes, we always restrict our analysis to only one target semantic type and compare scores between pairs, which target term belongs to the semantic type of our choice. For example: we can compare scores between the pairs:

`COVID-19 -> CD69 protein` and `COVID-19 -> isohalobacillin`  

because both target terms (CD69 protein, isohalobacillin) belong to the same semantic type (Amino Acid, Peptide, or Protein)

However, we would not compare pairs which target terms belong to different semantic types (e.g., `COVID-19 -> CD69 protein` and `COVID-19 -> Proton pump inhibitor allergy`).

## Optional: running a custom query

If a user would like to run a custom query/group of queries, it is also possible to do so. For that we made the AGATHA Term Database, which contains all the terms available for querying. The database is searchable (it includes all synonyms per concept used in UMLS Metathesaurus) and provides a UMLS code per each concept:

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/IlyaTyagin/AgathaSemanticVisualizer/images/03_termDB.PNG" height="300">
</p>

These UMLS codes are then used to be submitted to “Submit your AGATHA query” form.

# Requesting the visualization 

After the table is investigated/a user came up with their own pairs, it is time to pick one or several pairs for further visual analysis. For that we made a simple form where a user submits their queries: source term, target term and email for notification purposes (not required):

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/IlyaTyagin/AgathaSemanticVisualizer/images/04_submit_agatha_query.PNG" height="500">
</p>

The visualization generation is a computationally expensive process, which takes from an hour up to a day to get done. Once visualization is generated, it will be added to available visualizations list and can be selected in Agatha Semantic Visualizer main window:

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/IlyaTyagin/AgathaSemanticVisualizer/images/02_pick_a_vckpt.PNG" height="200">
</p>

We also included a couple of pre-generated visualizations for debugging purposes in case if a user just wants to get a feel of the system.

# Exploration 

When the requested visualization is in the list, the next step is to go to AgathaHypothesisSpace web application and load it using “Pick a checkpoint” menu and then click “Load Session” button. It might take a couple of seconds, but then a fully functional Hypothesis Space window should appear:

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/IlyaTyagin/AgathaSemanticVisualizer/images/05_AHS_window.PNG" height="500">
</p>

From there a user can also go to Corpus Explorer window by clicking “Open Corpus Explorer” button:

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/IlyaTyagin/AgathaSemanticVisualizer/images/06_corpus_explorer_window.PNG" height="500">
</p>

Now the hypothesis exploration can be started!

A user might also need to understand what each interface element does, for that please visit Interface walkthrough page.



