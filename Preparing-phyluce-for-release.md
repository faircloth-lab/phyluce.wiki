# build a package (host machine)

* update version number in documents
* update version number in setup.py
* update version number in `phyluce/__init__.py`
* commit changes and tag code

        git commit -m 'commit messages'
        git tag -a v1.5.0 -m 'phyluce 1.5.0'
        git push origin --tags

* go to conda-recipes.  make sure you've pulled/made any changes.
* update version for phyluce recipe
* build phyluce

        conda build phyluce

# build a package (other platform - centos6 as default)

* crank up a docker image

        boot2docker up
        docker images
        docker run -i -t brantfaircloth/centos6-conda-build /bin/bash
        cd conda-recipes
        git pull
        cd recipes
        # make sure channel for faircloth lab has been added (TODO: add to docker)
        conda config --add channels http://conda.binstar.org/faircloth-lab
        conda build phyluce

* upload to binstar (see next)

# upload package to binstar

* upload to main

        binstar upload /Users/bcf/anaconda/conda-bld/osx-64/phyluce-1.5-py27_0.tar.bz2

* upload to testing

        binstar upload -c test /Users/bcf/anaconda/conda-bld/osx-64/phyluce-1.5-py27_0.tar.bz2

* remove a package (from any channel)

        binstar remove faircloth-lab/phyluce/1.5/osx-64/phyluce-1.5-py27_0.tar.bz2

# test package in conda environment (host machine)

* create a new environment

        conda create -n test python

* switch to test environment

        source activate test

* add the testing channel
    
        conda config --add channels http://conda.binstar.org/faircloth-lab/channel/test

* install phyluce
    
        conda install phyluce=1.5

* when done, deactive environment

        source deactivate

* remove environment (if desired)

        conda env remove -n test