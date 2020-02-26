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

