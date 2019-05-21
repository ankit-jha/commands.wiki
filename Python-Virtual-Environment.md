export ML_PATH="$HOME/ml" 

mkdir -p $ML_PATH

**python3 -m pip --version**

**python3 -m pip install --user -U pip**

**python3 -m pip install --user -U virtualenv**

**-m module**

**-U upgrade**

cd $ML_PATH

**virtualenv env** #Create virtual env

**source env/bin/activate** #Activate virtual env on Linux or MacOSX

**python3 -m pip install -U jupyter matplotlib numpy pandas scipy scikit-learn** #Install jupyter and ds packages

**jupyter notebook [--port=8888]** #Start local jupyter notebook

**deactivate**  #Deactivate env