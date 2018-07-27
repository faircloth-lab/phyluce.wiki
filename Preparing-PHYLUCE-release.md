# Preparing phyluce release

* Commit all changes to repo.  Merge into master.
* Be sure to update `__version__` in 

        #. [init.py](https://github.com/faircloth-lab/phyluce/blob/master/phyluce/__init__.py)
        #. [setup.py](https://github.com/faircloth-lab/phyluce/blob/master/setup.py)
        #. [conf.py](https://github.com/faircloth-lab/phyluce/blob/master/docs/conf.py)

* Tag release and push tags to github

    ```bash
    git tag -a v1.6.x -m 'phyluce version 1.6.x'
    git push origin v1.6.x
    ```
* Navigate over to `bioconda-recipes`. Make a branch of master named `phyluce`. 

    ```bash
    cd ~/git/bioconda-recipes
    git br phyluce
    git co phyluce
    ```

* Update meta.yaml (in phyluce branch).  Specifically, updated the `sha256` value for the tarball and:

     ```bash
     {% set version = "1.0.0" %}
     ```

* Run CircleCI tests locally

    ```
    circleci build
    ```

* If test pass, commit changes to the itero branch

    ```
    git add .
    git commit -m 'Update phyluce to v1.0.x'
    ```

* Push phyluce branch to origin:phyluce

    ```
    git push origin phyluce
    ```
* Wait for remote tests to pass on CircleCI
* Create a pull request for the updated branch
* Delete the local branch

    ```
    git branch -D phyluce
    ```