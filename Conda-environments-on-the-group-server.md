Conda environments can be used to package your own set of libraries. This is mostly used for Python packages as different programs depend on different libraries. It is usually difficult to find a single environment that satisfies all the requirements for all the programs that one needs to run. We have a `base` environment that tries to be a one-size-fits-all and we also have the ability to create a custom conda environments. 

## Base environment
The group server has a `base` conda environment that has Python 3 and a default set of libraries for everyone. Log into the group server and type the following command to see a list of what packages are installed in it.
```shell
conda list | less
```
If you want something upgraded in the base environment, send a message in the `#computing` slack channel and someone with admin access can help. 

## Custom environments
Creating new environments in your home directory is easy
```shell
# create a new evironment with a this version of python
# customize the name and python version below if you need
conda create --name myenv conda python=3.8 

# activate your new environment
conda activate myenv

# install more packages in the environment
conda install numpy matplotlib scipy

# to exit your new environment and go back to the base environment type
conda deactivate
```

Now when you want to use your new environment type
```shell
# switch to new environment
conda activate myenv

# now you can use your new environment
python run_my_awesome_program.py
```
More information is available at the [Conda Docs on managing environments](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html)
