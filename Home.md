# The EGRIN2 pipeline

## Wiki available [here](http://nbviewer.ipython.org/github/scalefreegan/egrin2-tools/blob/master/doc/index.ipynb)

including running multiple cMonkey2 runs and postprocessing the cMonkey2 results is as follows:

1. Ensemble of cMonkey2 runs
2. FIMO
3. Coding fractions
4. TOMTOM
5. Motif clustering
6. Corem discovery
7. TBD: Inferelator!

Code is now at https://github.com/baliga-lab/egrin2-tools

The results of this pipeline will be stored in a database (TODO) for ease of interaction with these results (e.g. a front-end web interface).

TBD: a single script that automates this procedure. Must have aspects that wait for all output of the previous step to finish before submitting the next step to the queue.

NOTE: SGE can wait for one task to finish before another starts. See: 
https://sites.google.com/site/anshulkundaje/inotes/programming/clustersubmit/sun-grid-engine
(search page for “wait”)

### Running the ensemble of cMonkey2 runs

This is a 2-step process: In a first step, a script generates a number random subsets of a user-specified size together with a start script for executing on the cluster. Note that the script relies on the cmonkey-python project, so it is necessary to include it in the PYTHONPATH.

Step a. Generate subtasks:

```
PYTHONPATH=~/Projects/cmonkey-python python ensemble.py --organism eco --ratios ratios_eco_m3d.tsv.gz --targetdir eco-ens-m3d --numfiles 100 --mincols 50 --num_cores 1
```

Step b. Submit subtasks to cluster. After finishing step a, the script will have created a directory that contains the data to submit to the compute cluster queue. Because cmonkey-python needs to find the configuration and python paths, the following setup is currently needed to execute this (a simplification will be provided in the near future).

```
cp cmonkey_ensemble.py <your cmonkey directory>
cd <your cmonkey directory>
qsub <step-a-directory>/eco.sh
```

### Running FIMO

Description: FIMO step of the EGRIN2 pipeline. This program makes a script which can be submitted to an SGE scheduler on a cluster. The inputs to FIMO are the ‘`post.tomtom.meme`’ MEME files. `fimo.py` creates a batch script as well as subscripts (called `fimo_script.sh`).  The subscripts call FIMO for each cMonkey run’s MEME files. 

This script assumes an ensemble run under a directory structure that 
is as follows:

```
<dir>
  |-- <prefix>001
             |-- cmonkey_run.db
	 |-- meme-out-***
             |-- ...
  |-- <prefix>002
  |-- ...
  |-- <this is where shell script will be run with qsub>
```

Instructions:  Run resulting script (`<name you choose>.sh`) under `<dir>` as shown above.
Note:  if you are using c-shell make sure to use the `--csh` flag when running this program.

Example to create qsub script:

```
python egrin2-tools/postproc/fimo.py --user dreiss --csh --organism_name eco --seqs_file cache/Escherichia_coli_K12_NC_000913.2
```

Note there is also an issue with the E-value format in some of the input meme files that cause FIMO to crash. Adding the ‘`-f`’ flag fixes those meme files as well.

The command above will set up the batch shell script and all subscripts to run FIMO on all MEME files in all run directories. The batch script is formatted for an SGE scheduler.

To submit the batch script, e.g.,

```
qsub -q baliga qsub_fimo.sh
```

The output files are placed in fimo-outs/ in each <prefix>??? directory.

TBD: What happens if there are multiple genomes/chromosomes?
NOTE: Getting a lot of “`pssm.c:956: build_motif_pssm: Assertion `(total_fg_likelihood - (double) w) < epsilon' failed.`” errors and core dumps - but this seems to be only for certain motifs and doesn’t cause failure for the rest of a given run.

### Running Coding Fractions

Description:  Coding fractions step of the EGRIN2 pipeline.  This program makes a script which can be submitted to an SGE scheduler on a cluster.  It will calculate the fraction of motifs from FIMO that are in not in coding regions or overlapping at the beginning of coding regions (i.e. potential regulatory motifs).

This script assumes an ensemble run under a directory structure that 
is as follows:

```
<dir>
  |-- <prefix>001
             |-- cmonkey_run.db
             |-- ...
  |-- <prefix>002
  |-- ...
  |-- <this is where a shell script will be run with qsub>
```

Instructions:  Run the python script (`egrin2-coding_fracs.py`).  Run resulting script (`<name you choose>.sh`) under `<dir>` as shown above.  Note:  if you are using c-shell make sure to use the `--csh` flag when running this program.  

Example to create qsub script:  

```
python egrin2-tools/postproc/coding_fracs.py --num_runs 100 --organism_name eco --csh --features_file cache/Escherichia_coli_K12_features 
```

This will generate a script called `coding_fracs_batch.sh` that when submitted will queue `run_coding_fracs.py` for each subdirectory:

```
qsub -q baliga qsub_coding_fracs.sh
```

Output will be in each `<prefix>` directory named coding_fracs.tsv.
Output now just overwrites the bzipped fimo output files in fimo-outs/ in each <prefix>??? with an additional column for each motif: ‘in_coding_rgn’.

TBD: Don’t require num_runs parameter.

### Running TOMTOM

Description:  Run tomtom on cmonkey-python ensemble runs.  It extracts the PSSMs from the clusters over all runs for each gene and then TOMTOMs them against each other.

The results of tomtom are stored in an appropriately named bzipped tab-separated file in the target directory.

This script assumes an ensemble run under a directory structure that 
is as follows:

```
<dir>
  |-- <prefix>001
             |-- cmonkey_run.db
             |-- ...
  |-- <prefix>002
  |-- ...
```

Usage:

```
python egrin2-tools/postproc/tomtom.py --dir <dir> --prefix <prefix> --targetdir <target dir>
```

for example,

```
python egrin2-tools/postproc/tomtom.py --dir . --prefix eco-out- --targetdir tomtom_out --csh --user dreiss
```

This will create multiple shell scripts in the `<target directory>`, default `tomtom_out/`, one for each gene. Each shell script will create a MEME file for all motifs in all clusters containing that gene, and then run `tomtom` to compare all of the gene’s motifs against each other.  

A simple c-shell script is also generated in `<dir>` to run all these scripts on the SGE cluster. Run it via:

```
source qsub_tomtom.sh
```

This will run the tomtom.py script for each gene to generate its MEME file and then run tomtom as described above.

### Motif Clustering

This script uses pandas and python-igraph.

```
python egrin2-tools/postproc/motif_clustering.py --input_dir tomtom_out
```

generates output files from `mcl` and a final `motif_clusts.tsv.bz2` that summarizes the motif memberships of each cluster.

### Corem Discovery

The corem discovery consists of a collection of tools, written in C, R and Python, so in order to coordinate these tools, there is a controlling script make_corem.sh. 


