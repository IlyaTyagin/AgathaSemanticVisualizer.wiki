# Agatha Hypothesis Space

## Topical hypothesis space
This is the "core" component of Agatha Hypothesis Space window, and it shows how topics arranged in latent semantic space and what are spatial relationships between source and target terms and topics related to them.
## Shortest path in detail
This pane shows a shortest path from the Topical hypothesis space pane, but in greater detail, such that a domain expert could see what each topic contains and how the transition between source and target terms occurs through the topics between them.
## Embeddings pane
Embeddings pane shows the latent representation of terms within the topics of the highlighted shortest path, so there is a visual representation of not only how topics are arranged in the latent space, but also the terms, belonging to these topics. This window also demonstrates how well a graph embeddings can represent concepts similarity. For example, on this picture:

you can see that "COVID-19", "coronavirus disease" and "covid-19 pandemic" terms sit close to each other in the latent space, forming a "cluster". Other similar terms, such as "pulmonary fibrosis" and "lung diseases", also cluster together relatively well.
## Topics pane
Topics pane shows a list of all available topics generated from the corpus. A domain expert can scroll through it, pick a topic they are interested to construct a shortest path through and see what kind of chain of topics a system proposes, when an expert would like to see how source term connected to target term through a specific midpoint.
## Sentences pane
Sentence pane shows a list of sentences associated with a specific topic and its confidence score. To pick a topic, one can use topics pane or click on a topic inside Topical Hypothesis Space.
## Settings pane
Settings pane allows a user to fine-tune the representation of learned topics and influence a topic extraction process. The topic representation changes include number of neighbors during the KNN construction phase and topic extraction phase can be influenced by a variety of paramethers:
* Number of LDA topics
Number of topics/clusters/nodes in topical space
* LDA alpha parameter 
Document-topic density: larger alpha results in more topics per document. Documents in our case are sentences, so we would like to keep it low (most of the time sentences are focused on a single topic)
* LDA beta parameter
Topic-word density: larger beta results in more even probability distribution of words over topic. We would also like to keep it low because we want to see more distinct and pronounced topics with a few most representative words having high probabilities.
* Adjusting LDA tokens relative importance.
The last point should be covered additionally. If a domain expert would like to increase a weight of a specific token group (say, they would prefer to generate topics focused on diseases and genes/proteins rather than "Events", "Findings" or "Healthcare activity"), they can do that by picking the semantic types they prefer. Semantic types themselves are listed in the UMLS: . 
We extract UMLS terms, and all the UMLS terms have a semantic type attached to it. So, using this parameter, a user can increase the weight/"importance" of the preferred category of terms. 
# Corpus Explorer
Corpus Explorer is a simple addition to the main Semantic Visualizer interface, which shows all the terms extracted from the AGATHA large semantic network during the preprocessing stage and all the sentences associated with them.
Its purpose is to quickly investigate what kind of information relevant to the both source and target terms was extracted without any sophisticated pre-processing step Semantic Visualizer does. 
It supports searching by term name/semantic group, such that only terms (and sentences containing them) relevant to a search query are shown.
