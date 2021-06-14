# Launching the web server(s)

At this point, you are expected to have a checkpoint available. 

You need to go to `<PATH_TO_AgathaSemanticVisualizer>/Checkpoints` directory and insert the name of the checkpoint inside the file `checkpoint_name.txt`. This file should contain only one line with the name of the desired checkpoint. If your `Checkpoints` folder contains multiple checkpoints, the visualizer will read only the one mentioned in `checkpoint_name.txt`.

Then you can run 2 two `bokeh` servers:

* `AgathaHypothesisSpace.py`:

  ```bokeh serve --show AgathaHypothesisSpace.py --port 5005```
  
* `CorpusExplorer.py`:

  ```bokeh serve --show CorpusExplorer.py --port 5006```

These two `bokeh` servers are independent and can be used separately, there is no need to run them both if you need only one app.

Now the server(s) is/are up and running and accessible at:

`http://localhost:5005/AgathaHypothesisSpace`

`http://localhost:5006/CorpusExplorer`