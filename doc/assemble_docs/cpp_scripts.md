
<div align="right" vertical-align="middle" style="border: 2px solid;border-radius: 5px;background-color:lightgrey;padding:5px;padding-right:20px;padding-left:10px;">
        <a style="color:black;text-decoration:none;" title="Home" href="../index">
            <img src="https://github.com/baliga-lab/egrin2-tools/blob/master/css/iconmonstr-christmas-house-icon.svg" height = "30" width = "30" style="display:inline">
        </a>
        &nbsp;
        <b>|</b>
        &nbsp;
        <a style="color:black;text-decoration:none;" title="Build" href="_docs/build">
            <img src="https://github.com/baliga-lab/egrin2-tools/blob/master/css/iconmonstr-puzzle-icon.svg" height = "30" width = "30" style="display:inline">
        </a>
        <a style="color:black;text-decoration:none;" title="Assemble" href="assemble">
            <img src="https://github.com/baliga-lab/egrin2-tools/blob/master/css/iconmonstr-puzzle-17-icon.svg" height = "30" width = "30" style="display:inline">
        </a>
        <a style="color:black;text-decoration:none;" title="Query" href="_docs/query">
            <img src="https://github.com/baliga-lab/egrin2-tools/blob/master/css/iconmonstr-flask-3-icon.svg" height = "30" width = "30" style="display:inline">
        </a>
</div>

<h1> Install C++ scripts </h1>

You will need a C compiler to compile the code, e.g. g++

There are four scripts that must be compiled and added to your bash $PATH environmental variable. These include:

* adjmat2wpairs.cpp
* cluster_communities.cpp
* compute_tanimoto.cpp
* getting_communities.cpp

The scripts are required to compute corems from an EGRIN 2.0 ensemble. They can be download from the egrin2-tools git repository [here](../../src/)

You can install these scripts in `/usr/local/bin/` or wherever you store executables. 

The processing scripts require that you can call these by their exact name, e.g. `adjmat2wpairs.cpp` should be called as `adjmat2wpairs`

Each of these scripts can be compiled, e.g. with g++

    you@Computer ~/Where/you/are $ g++ -O3 -o name-of-script name-of-script.cpp

Finally, the path to wherever you compiled the script must be added to your bash $PATH.

After re-sourcing your `bash_profile` or `.bashrc`, you should be able to call each of these from the command line by their name, e.g.:

    you@Computer ~/Where/you/are $ name-of-script
