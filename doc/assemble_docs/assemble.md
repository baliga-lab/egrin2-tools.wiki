
<div align="right" vertical-align="middle" style="border: 2px solid;border-radius: 5px;background-color:lightgrey;padding:5px;padding-right:20px;padding-left:10px;">
        <a style="color:black;text-decoration:none;" title="Home" href="../index.ipynb">
            <img src="../../css/iconmonstr-christmas-house-icon.svg" height = "30" width = "30" style="display:inline">
        </a>
        &nbsp;
        <b>|</b>
        &nbsp;
        <a style="color:black;text-decoration:none;" title="Build" href="../build_docs/build.ipynb">
            <img src="../../css/iconmonstr-puzzle-icon.svg" height = "30" width = "30" style="display:inline">
        </a>
        <a style="color:black;text-decoration:none;" title="Assemble" href="assemble.ipynb">
            <img src="../../css/iconmonstr-puzzle-17-icon.svg" height = "30" width = "30" style="display:inline">
        </a>
        <a style="color:black;text-decoration:none;" title="Query" href="../query_docs/query.ipynb">
            <img src="../../css/iconmonstr-flask-3-icon.svg" height = "30" width = "30" style="display:inline">
        </a>
</div>

<h1>ASSEMBLE</h1>

### In a nutshell

The `ASSEMBLE` functions post-process individual cMonkey2 runs. These steps include:

- GRE discovery by `TOMTOM`
- Genome-wide GRE scanning by `FIMO`
- Aggregation of all ensemble info into MongoDB
- Corem detection

These tools return a MongoDB database that can be queried by the <a href="../query_docs/query.ipynb">`QUERY` functions</a>

### Requirements 

For these scripts to work, you will need:

- Access to a cluster running the SGE scheduler
- A completed cMonkey2 ensemble (see [`BUILD`](../build_docs/build.ipynb) documentation)

in addition to the system requirements listed on the [home page](../index.ipynb)

### Tutorial

If you meet all of the requirements and are ready to `ASSEMBLE` an ensemble, continue to our [tutorial](assemble_tutorial.ipynb). 

### MongoDB Database Schema

The MongoDB Database Schema is available [here](mongo_schema.ipynb)

