### Suggest creating a python environment (python3).

From root dir of folder.

> python -m venv .env
> source .env/bin/activate

Then pip install the requirements:

> pip install -r requirements.txt

### Training the model

> cd examples/sklearn
> python example_1_training.py
> python example_1_training.py ../../datasets/income.data.txt ai_inputs outputs1
> ls outputs1 # the outputs are in here.

### Using the model to make predictions in batch
> python example_1_inference_batch.py 
> python example_1_inference_batch.py ../../datasets/income.data.txt ai_inputs outputs1
# here we have used the same data as in the training file but typically predictions are on data not used during training

### Running a Flask Server and Streaming Predictions




