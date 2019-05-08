export ML_PATH="$HOME/ml" 

mkdir -p $ML_PATH

**python3 -m pip --version**

**python3 -m pip install --user -U pip**

**python3 -m pip install --user -U virtualenv**

**-m module**

**-U upgrade**

cd $ML_PATH

#Create virtual env

**virtualenv env**

#Activate virtual env

**source env/bin/activate** # on Linux or MacOSX

#Install jupyter

**python3 -m pip install -U jupyter matplotlib numpy pandas scipy scikit-learn**

#Start local jupyter notebook

jupyter notebook

#Deactivate env

deactivate