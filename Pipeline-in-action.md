In this section we discuss how AGATHA system can be used for real-world applications and what are general steps of getting to visualization.

# Step 0 (Optional): Connections investigation

We propose an expert picks an area of interest. Say, an expert would like to see what diseases would have the highest confidence score paired with COVID-19, so the first step would be to obtain a ranking table like:

COVID-19	Disease 1	Score  
COVID-19	Disease 2	Score  
...  


Then this table is investigated by a domain expert and they pick a handful of interesting pairs to look into. For example, if we have a table with a hundred results, 2 or 3 of them might be used for the further review.
This first step is not strictly necessary if there is a specific query of interest a domain expert would like to investigate in detail. It is needed, however, when the query is not known in advance, which is quite common in a real-world scenarios (e.g., drug discovery).

# Step 1: Pair submission

When a pair is obtained, it is submitted (CREATE A SUBMISSION FORM) to a scheduler, which performs a preprocessing step. This step includes finding the information relevant to both source and target terms within a certain proximity. Check implementation details for further information.

Preprocessing is necessary because it generates the information set which is fed to a visualizer on the next stage. It occurs on a remote server, which contains full AGATHA model and its semantic graph.

It may take some time, but when it is done, a checkpoint is generated, which will be seen from a system menu and available for loading. 

# Step 2: Checkpoint loading 

When a checkpoint is available for investigation, it is seen in a dropdown menu of Agatha Hypothesis Space window (top right corner).
 
Pick a checkpoint and press "Load Session" button. When the checkpoint is loaded, you will see the Agatha Hypothesis window.

If you click "Open Corpus Explorer", Corpus Explorer window appears.

