
            

<div align="right" vertical-align="middle" style="border: 2px solid;border-radius: 5px;background-color:lightgrey;padding:5px;padding-right:20px;padding-left:10px;">
        <a style="color:black;text-decoration:none;" title="Home" href="../index">
           <img src="https://github.com/baliga-lab/egrin2-tools/blob/master/css/iconmonstr-christmas-house-icon.svg" height = "30" width = "30" style="display:inline">
        </a>
        &nbsp;
        <b>|</b>
        &nbsp;
        <a style="color:black;text-decoration:none;" title="Build" href="build">
            <img src="https://github.com/baliga-lab/egrin2-tools/blob/master/css/iconmonstr-puzzle-icon.png" height = "30" width = "30" style="display:inline">
        </a>
        <a style="color:black;text-decoration:none;" title="Assemble" href="_docs/assemble">
            <img src="https://github.com/baliga-lab/egrin2-tools/blob/master/css/iconmonstr-puzzle-17-icon.png" height = "30" width = "30" style="display:inline">
        </a>
        <a style="color:black;text-decoration:none;" title="Query" href="_docs/query">
            <img src="https://github.com/baliga-lab/egrin2-tools/blob/master/css/iconmonstr-flask-3-icon.png" height = "30" width = "30" style="display:inline">
        </a>
</div>

<h1>BUILD</h1>

<h3>Do you need an `EGRIN 2.0` ensemble?</h3> 

*Good! You've come to the right place.*

We've already developed ensembles for several commonly studied microbes, including *E. coli* and *Mycobacterium tuberculosis*. Consult our [list of available ensembles](../check_dbs) to see if we've already developed a model for your organism. 

If you don't see your organism listed, it's time to think about building an ensemble of your own. The tools described here will help you do that provided you have or can assemble a compendium of transcriptome profiles (e.g hundreds of microarrays). Larger datasets are generally better. If you need help, you can [contact us](https://www.systemsbiology.org/baliga-group) for guidance. 

*If you need to build an ensemble you should first familiarize yourself with the python-based [cMonkey2](https://github.com/baliga-lab/cmonkey2/wiki) algorithm*

<h3> What is an `EGRIN 2.0` ensemble? </h3> 

An EGRIN 2.0 ensemble is the result of running `cMonkey2` (a non-deterministic, integrated biclustering algorithm) many times to infer highly-accurate, condition-specfic gene regulatory networks. 

*Why?* Read our [paper]((http://msb.embopress.org/content/10/7/740.long)

<h3> What do the `BUILD` tools do? </h3> 

These tools help build custom ensembles. In short, they automatically configure cMonkey2 runs and generate QSub scripts for submitting many `cMonkey2` jobs to a Sun Grid Engine (SGE) scheduler.

The tools generate cMonkey2 runs with slightly different parameterizations for training on subsets of the available experimental data. If you supply `BLOCK` definitions for the experimental conditions, including `INCLUSION BLOCKS` and `EXCLUSION BLOCKS`, the subsets of experimental data can be chosen intelligently. More about this in the [tutorial](build_tutorial_1). 

<h3> Requirements </h3>

Obviously for these to work, you will need:

- Access to a cluster running the SGE scheduler
- [cMonkey2](https://github.com/baliga-lab/cmonkey2/wiki) installed on that cluster.

in addition to the system requirements listed on the [home page](../index)

<h3> Tutorial </h3>

If you meet all of the requirements and are ready to build an ensemble from scratch, continue to our [tutorial](build_tutorial_1). 
