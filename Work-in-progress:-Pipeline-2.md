# The Dataset & Problem

We are using the data from here https://www.kaggle.com/wendykan/lending-club-loan-data where each row represents all of the information regarding a specific loan. One of the columns is called 'default' and can take one of two values [true|false]. The goal is to predict this column making this a binary classification problem in credit risk assessment. 

# Introduction

Pipeline 2 was written as a 3 stage pipeline. Typically, in data pipelines (with a Machine Learning (ML)) component, the data will proceed to multiple "transformations" until a an ML model is used to make a prediction. In fact most of the time the ML model is in the middle of the pipeline as further transformations and post-processing occurs on the predictions as well. 

## Stage 1: 

Take a column called 'emp_title' (the title of the person like 'janitor' or 'software developer') and treat it like a text-based column (unstructured data in plain language) and do a text based analysis on this. The simplest form of such an analysis involved creating a sparse vector with 1 column per word in the vocabulary (all the words present in the dataset sometimes called 'corpus'). So for example if there are 40K unique words in the column 'empt_title', this sparse vector would have 40K columns and 'software developer' would only have 2 of these columns with value 1.

This is difficult for ML algorithms to handle, so we compress the sparse vector generated for each row into 2 columns using Singular value decomposition. While this is a very naive trick, the point of the code here is to illustrate the use of a python library to do this transformation and write some intermediate results which includes multiple models (one for svd and one for tfidf).

The output is a dataset

cd manu-ml-examples
cd examples/pipeline2
python3 -m venv .env
source .env/bin/activate
pip install -r requirements.txt


./install_xgboost.sh 

# datasets
cd ../../datasets
tar -xzf lending.tgz 

cd ../examples/pipeline2

