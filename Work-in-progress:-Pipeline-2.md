# The Dataset & Problem

Using the data from here https://www.kaggle.com/wendykan/lending-club-loan-data, the goal is to predict weather a given loan application with default or not. This is the lending club dataset from Kaggle. It is a binary classification problem to predict the 'default' column which can take 2 values [true|false].

# Introduction

Pipeline 2 was written as a 3 stage pipeline to closely reflect how a ML pipeline may be written which logical seperation between stages.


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

