## The Dataset & Problem

We are using the data from here https://www.kaggle.com/wendykan/lending-club-loan-data where each row represents all of the information regarding a specific loan. One of the columns is called 'default' and can take one of two values [true|false]. The goal is to predict this column making this a binary classification problem in credit risk assessment. 

## Introduction

Pipeline 2 was written as a 3 stage pipeline, with the output of stage 1 as input to stage 2 and so on. Typically, in data pipelines (with a Machine Learning (ML)) component, the data will proceed through multiple "transformations" before being fed into an ML model for prediction/inference. In fact most of the time the ML model is in the middle of the pipeline as further transformations and post-processing occurs on the predictions as well. In this case the 3 stages are:

### Stage 1: Process the emp_title column as a text-based column and then compress the sparse vector generated with SVD.

The column called 'emp_title' contains the title of the loan holder (like 'janitor' or 'software developer'). We convert this unstructured (text) data into a sparse vector using a [TF-IDF](https://en.wikipedia.org/wiki/Tf%E2%80%93idf) transform and then reduce the dimensionality of this (sparse) vector to a dense vector of size 256 using a [Truncated SVD](https://en.wikipedia.org/wiki/Singular_value_decomposition).

From Jet's point of view, this is just an example of using external (python in this case) libraries to *munge* data. The outputs are 2 models (one for svd and one for tf-idf) and some metadata.

### Stage 2: Simulate a join with another dataset.

In a given pipeline a join may be needed on a key with another dataset, in this case called metadata. This should be bread and butter in IMDG/Jet. Nothing fancy.

### Stage 3:

This is the ML part. There are subfolders within the ``stage3`` folder, each representing a different library to solve the binary classification model. The 3 currently are: XGBoost in python, Apache Spark using Pyspark, XGboost C++ interface (with some data pre-processing in python). These 3 folders do not depend on each other just on the output of stage 2 as input.

- The result of stage 2 is a larger dataset with ~700 columns being fed into the ML model with up to 420K rows. The number of columns is a more standard for a typical dataset used in ML after "featurization" so can be used for benchmarking. The default scripts sample down the number of rows but there is a variable in the python scripts to toggle sampling.

### Setup

```
# Environment
cd manu-ml-examples
cd examples/pipeline2
python3 -m venv .env
source .env/bin/activate
pip install -r requirements.txt

# Xgboost installation
# requires libomp
brew install libomp
./install_xgboost.sh 

# Untar large dataset
cd ../../datasets
tar -xzf lending.tgz 
cd ../examples/pipeline2

```
### run_all.sh 

There is a `run_all.sh` script that can be used to run everything. It will run stage1, stage2 and then each of the 3 models in stage 3 one by one. You can refer to the script to see whats going on it's pretty straight forward.

### Notes on XGBoost C++ example under stage3/xgboost_cpp

This example is a little different:

- Training is done in python to output an xgboost model and a one-hot encoded model.
- For inference there are 2 steps. 
-- Using python and the one-hot encoded model, transform the input data from stage 2 to a numerical matrix. 
-- In c++ use the xgboost model output from python to do inference on the numerical matrix.

I left the last bit of featurization that needs to occur in python because it would be cumbersome to do one-hot-encoding in C++. I could have moved this piece to stage 2 of course but that would affect the code in the spark and xgboost folders so I didn't. (It's demo code :) )

The program needs to be compiled on a machine with a compatible runtime and libraries as the machine running Jet. On a mac I'm simply linking the static libraries from XGBoost into a simple predict program.

