
### Input ###

The input data for CoMET consists of a:

1. **Alteration matrix**. This tab-separated file lists alterations in your dataset. Each row lists the alterations for a single sample. In each row, the first column lists a sample ID, and the remaining columns list genes that are altered in that sample. Note that the matrix is not necessarily symmetric, as different samples will have different numbers of alterations.
2. **Alteration whitelist** [optional]. If provided, the alteration matrix is restricted to only those alterations that also appear in this file.
3. **Patient whitelist** [optional]. If provided, the alteration matrix is restricted to only those samples that also appear in this file.

In all files, lines starting with `'#'` are ignored.

We provide example data in `example_datasets/`.

### Parameters ###

We have three different sets of parameters in CoMEt: input, sampling, pipeline, subtype/core event, and general parameters.

1. Input parameters:
  * **-m**, **--mutation_matrix**: Alteration matrix, the file name/path for alteration matrix.
  * **-pf**, **--patient_file**: Patient whitelist, the file name/path for patients you would like to include in the analysis.
  * **-gf**, **--gene_file**: Alteration whitelist, the file name/path for alterations you would like to include in the analysis.
  * **-mf**, **--min_freq**: Minimum altered frequency, alterations with altered frequency larger and equal than this cutoff will be included in the analysis.
  * **-ks**, **--gene_set_sizes**: A list of alteration set sizes. For example, if you would like to identify 3 alteration sets and each of them contains 4 genes, you can specify -ks 4 4 4.

2. Sampling parameters:
  * **-N**, **--num_iterations**: Number of iterations of MCMC.
  * **-s**, **--step_length**: Number of iterations between samples.
  * **-init**, **--initial_soln**: Initial solution of MCMC.
  * **-acc**, **--accelerator**: Accelerating factor for target weight.

3. CoMEt pipeline parameters:
  * **-r**, **--num_initial**: Number of initializations of CoMEt pipeline.
  * **-NStop**, **--n_stop**: Maximum number of iterations of MCMC to stop the pipeline.
  * **--exact_cut**: Maximum accumulated table prob. to stop exact test.
  * **--binom_cut**: Minumum p-value cutoff for CoMEt to perform binomial test.
  * **--nt**: Maximum co-occurrence cutoff to perform exact test.
  * **-tv**, **--total_distance**: Stop condition of convergence (total distance).

4. Subtypes / Core events:
  * **-sub**, **--subtype**: File with a list of relations between patient to subtype separated by a tab.
  * **-ce**, **--core_events**: File with a list of core events for performing subtype-comet.

5. General parameters:
  * **-o**, **--output_prefix**: Output prefix.
  * **-v, --verbose**: Flag verbose output.
  * **--seed**: The seed of the pseudo random number generator

### Run CoMEt ###

CoMEt is run as a pipeline consisting of three steps:

1. **Run COMEt MCMC algorithm on real data**. Use the `run_comet.py` script to run the Markov chain Monte Carlo (MCMC) algorithm on the given mutation matrix. `run_comet.py` outputs a [JSON](http://json.org/) file that stores the parameters of the run, and a tab-separated file that lists the collections identified by CoMEt (sorted descending by sampling frequency).
2. **Run CoMEt MCMC algorithm on permuted data**. Use the `run_comet_permutation.py` script to find the maximum weight &phi;(**M**) across permuted datasets. This step is required for computing statistical significance and identifying the consensus modules. The output of this step is a JSON file that lists the parameters of the run, and the maximum &phi;(**M**) identified on the permuted data.
3. **Compute significance and create output web site**. Use the `compute_significance.py` script to compute the statistical significance of your results on real data. `compute_significance.py` outputs a website that can be used to visualize the results. To view the results website, download the required Javascript files (see Requirements above) and start a Python web server:

        cd OUTPUT_DIRECTORY # the output directory you provided to compute_significance.py
        bower install
        python -m SimpleHTTPServer 8000

  Then direct your browser to `http://localhost:8000`.