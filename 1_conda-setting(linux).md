# conda
ubuntu 20.04 env
https://www.anaconda.com/products/distribution

~~~linux
bash {Anaconda.sh}
source ~/.bashrc
conda
conda create -n {virtual name} python=3.8 -y
~~~

# conda virtual
https://yganalyst.github.io/pythonic/anaconda_env_1/

~~~linux
#create new virtual
conda create -n {virtual name} python=3.8 -y

#info virtual
conda info --envs

#clone
conda create -n [env-name] --clone [src-env-name]
~~~

# conda base deactivate
~~~linux
# conda 자동 활성화 False
conda config --set auto_activate_base False
source ~/.bashrc

# conda 자동 활성화 True
$ conda config --set auto_activate_base True
$ source ~/.bashrc
~~~

# conda env list check / remove
~~~linux
conda info --env
conda remove -n {env_name} --all
~~~

# conda and pip list check
~~~linux
pip freeze  #check all packages in anaconda with version
pip install tensorflow   #install stable version tensorflow
conda list  #Like galaxy store
pip list    #Like apple store
~~~