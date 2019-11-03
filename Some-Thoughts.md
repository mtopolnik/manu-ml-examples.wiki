
Assumptions
-----------


1. In the design environment a Data Scienist typically ends up creating a DAG implicitly. 

Training:

dataset_A -> T1 -> dataset_B + dataset_C -> T2 -> dataset_D -> T3 -> dataset_F -> ... -> ML -> Model & Predictions
                                                                         

For example, I started wit dataset A, did something to it (e.g.: added a new column which was the sum 
of 2 columns), got dataset_B, which I then joined with dataset_X to get D which I joined with E to get
F on which I built my model. Now keep in mind for example the join b/w B & C for example if done in something
like Spark SQL it'self could be an intricate transform that through SQL does much more than just a join. It
could filter, create new columns, apply mathematical functions etc.

2. For inference the same sequence of transformation T1, T2, T3 must be applied except that
   they are applied in test mode. What does this mean. Think of each transform (T) as a something
   that is also run in 2 modes viz. "learn" parameters based on "training" data and then 'apply'
   transformation to "new" data. A trivial example of a Transform is "Normalization" (say between [0,1])
   of a continuous variable like someone's age. The "learning" part is simply storing the "min" and 
   the "max" age in the data and the apply part is simply (x - min) / range. In some cases the 'learn'
   step of a transform is empty (for example if the transform is "New Column" = ColA + ColB), then 
   the 'learn' step is empty or a no-op. In fact, an insight here is that there really are only 2 types
   of transforms, those that learn things about the data, typically from the whole data and then used
   these "learned" parameters to "apply" the transform to any new data and those that typically
   operate at the row level not requiring learned parameters. Windowing transforms are the exception.

3. During the training/design both the 'learn' and 'apply' functions of each T are called,
to learn from the training data and then to apply the transform to the same training
data to get the next dataset. In inference or testing only the 'apply' function is called
and there needs to be some way to import the learned parameters into the inference environment.
(Either through custom means, serialization of objects etc.).

Here is what the testing pipeline would look like for batch:

dataset_A -> T1 -> dataset_B + dataset_C -> T2 -> dataset_D -> T3 -> dataset_F -> ... -> Model (Inference) -> Predictions.
                                                   
Yes, it's exactly the same. The difference is that each of the T's "should" be handled
in the "apply" way and not the 'learn' way. In fact in principle a model is also a transform (T)
that takes input data and outputs predictions which is also a dataset. Spark see's it that way for example
but the API for sklearn for example does not fully support this abstraction.

Here is what the testing pipeline would look like for streaming (1 row at a time):

row_A -> T1 -> row_B + dataset_C -> T2 -> row_D -> T3 -> row_F -> ... -> Model (Inference) -> Prediction.
                                          



How would this work in JET?

Now the obvious fact is that JET is a DAG execution framework and the natural output
of a the data scientist is a DAG as well. The challenge is that this DAG may have been
written by a non-JET oriented, "WTF is JET and why do I care" data scientist. This is obviously 
the worst case scenario. Ideally, the DS is aware that the production environment is JET
and takes care to create proper software.

There are 3 cases:

1. The whole pipeline above (say a python program or serialized object) is 1 node is JET. 
2. The whole pipeline above is exactly implemented in JET.
3. Some part of the pipeline is in JET, the rest is handled by the inference node. For example
this could mean that everything from dataset_A to dataset_F is re-coded in JET (for performance reasons)
and then any transformations from dataset_F till whatever goes into the model is handled by
the python code produced by the datascientist.


FAQ:

1. How are transform learned parameters tranferred from training to test?

- If the transform is part of a library then typically they are dumped as pickle files.
- Other times, the transform is a function that can take as input data (for example min and max)
- Good data scientists will actually create transform classes by extending the Transform
  class of the framework they are working in. MOST do not. They end up dumping a bunch of
  python objects, json files, txt files etc.

2. Is there always a clear seperation between train/learn mode and test/apply mode
code?

- No. In batch mode for example, training and testing may be performed at the same 
time. A whole DAG may be created and at the last step just before a model is being built
the data is split up in some way into a "train" and "inference/scoring" data. This whole
program may be just a single python file.


Notes:

1. For simplification I end the pipeline at the model but similar ot pre-processing, there could
be post processing but the same discussion is applicable without modification.

2. A Pipeline is a sequence of transforms. A pipeline itself is also a transform and it is recursive.

3. Need to provide ability to create python environment or atleast allow pip installation... ideally a bash script can be run or in the minimum a requirements.txt passed in. For example DS's may want to install libraries like shapley or others.