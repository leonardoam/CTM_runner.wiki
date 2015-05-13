The package made consists of several files described below:

* CTM_run_all.sh: the main script that compiles and receives the parameters for CTM.
* Cleaner.R: the R script for cleaning the dataset removing trash.
* Cleaner.cpp: a program for performing a dictionary check over the cleaned data.
* Ctmrunner.R: another R script for filtering unexpressive documents and words, and running the CTM. 
* 20 newsgroups dataset.
* PMC dataset.

The usage is pretty simple. The first step is copying the package from GitHub. You can do that by accessing the website and download a zip file or by using Git, both ways should work. Then you have to place your dataset at the data/ directory under some subfolder (please do not use a folder named ‘cleaned’ or ‘raw’). Also, if you want to use a dictionary other than the one provided, you need to place it under the dict/ directory.

At the CTM_run_all script, you will find some variables defined just after the headers. You may need to alter them to run the algorithm with a package different than 20 newsgroups, or using another dictionary for checking, etc. They are described below:

* PKGNAM: the name of the subfolder at the data directory containing the dataset that you want to deal with.
* DICTIO: the name of the file containing the dictionary that you intend to use.
* The next variables are inner variables used in the script. Initially, you do not need to alter them:
     * RAWDIR: name of the directory to be create for storing data after cleaning.
     * CLNDIR: name of the directory to be create for storing data after the dictionary check.
     * CLEANR: name of the files for cleaning and performing dictionary check.
     * RUNNER: name of the R script for running the CTM algorithm.

The script has two simple commands:

* ./CTM_run_all clean: it will erase the cleaned and checked data, getting the environment ready for a new run.
* ./CTM_run_all run <k>: it will run the CTM algorithm over the specified dataset passing <k> as an argument for the CTM function.

For reducing the execution time of the algorithm, you may want to change the number of maximum iterations at the RUNNER file. It is described in an argument of the CTM function called iter.max. Usually, the algorithm converges properly with less than 20 or 30 iterations, but you can test it with higher values or just erase this arguments and then the algorithm will run until convergence is reached.

Another way of getting data in less time is to use an already trained object as a start point for the next run. This will be a little more complex to do, because you need to pass the trained object as an argument for the CTM function called model. For importing the object, you can use a load function at the beginning of the code for loading a save workspace (.RData), what will already import all objects of this workspace – take care of not overwriting any already created object of the current run.