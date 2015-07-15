# Linux
The easiest way is to create a new dev user account on your Linux workstation and work on hexrd in that account. This easily allows isolation of a working copy of hexrd with a dev copy.

1. Create a new user account on Linux. We will call it _software-dev_  
`adduser software-dev`  
Follow the prompts. Once the account is created, log into it.
2. Install [Miniconda](http://conda.pydata.org/miniconda.html) python distribution  
`wget https://repo.continuum.io/miniconda/Miniconda-latest-Linux-x86_64.sh`  
`chmod +x Miniconda-latest-Linux-x86_64.sh`  
`./Miniconda-latest-Linux-x86_64.sh`  
Follow the prompts.
3. Get the hexrd sources from Github  
`mkdir hexrd_dev`  
`cd hexrd_dev`  
`git clone https://github.com/hmparanjape/hexrd`  
`cd hexrd`  
4. Install all the dependencies. You can get a list of deps by looking at the bottom of conda.recipe/meta.yaml  
`conda install numpy matplotlib numba numpy progressbar pyyaml scikit-learn scipy wxpython`  
If you did not get any errors, you are all set to install hexrd.
5. Install hexrd  
`python setup.py build`  
`python setup.py install`  
Now hexrd should be installed. You can check by typing `hexrd`. It should show a list of options that you can use with hexrd.
6. Branch and start developing.

# Mac
1. Follow the painful process of creating a [virtualenv](http://docs.python-guide.org/en/latest/dev/virtualenvs/). Clone hexrd. Develop in the virtualenv.