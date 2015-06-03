
<h1 align="center"> Welcome to `EGRIN 2.0` Tools</h1>
<br>
<img src="https://raw.githubusercontent.com/baliga-lab/egrin2-tools/master/header-photo.jpg">

<br>
These documents will introduce you to the `EGRIN 2.0` ensemble and all of its associated tools. 

Given a little bit of your time and patience, you will learn how to:


<br>

<div align="center" vertical-align="middle">

    <a style="color:black;text-decoration:none;" title="Build" href="./build_docs/build.ipynb">
        <img src="https://raw.githubusercontent.com/baliga-lab/egrin2-tools/master/css/iconmonstr-puzzle-icon-text.png" height = "150" width = "150" style="display:inline">
    </a>
    
    <a style="color:black;text-decoration:none;" title="Assemble" href="./assemble_docs/assemble.ipynb">
        <img src="https://raw.githubusercontent.com/baliga-lab/egrin2-tools/master/css/iconmonstr-puzzle-17-icon-text.png" height = "150" width = "150" style="display:inline">
    </a>


    <a style="color:black;text-decoration:none;" title="Query" href="./query_docs/query.ipynb">
        <img src="https://raw.githubusercontent.com/baliga-lab/egrin2-tools/master/css/iconmonstr-flask-3-icon-text.png" height = "150" width = "150" style="display:inline">
    </a>
</div>


an `EGRIN 2.0` ensemble. 

You can click on one of the images above to begin your exploration of the tools or read on for more information. 

<h2> What is an `EGRIN 2.0` ensemble? </h2>

`EGRIN 2.0` ensembles are predictive models of how and when genes are co-regulated in microorganisms. 

To learn more about the underlying biological motivation for this type of model you can [read our paper](http://msb.embopress.org/content/10/7/740.long) or check out [our previous web resource.](http://egrin2.systemsbiology.net/)

<h2> What's different here? </h2>

*Good question.* We wanted to put you back in control. We wanted you to query the models in whatever way is appropriate for your biological question. That's what you can do here.

<h2> System Requirements </h2>

* Developed and tested with Python 2.7.6
* biopython >= 1.65
* colorbrewer >= 9172
* joblib >= 0.7.1
* matplotlib >= 1.3.1
* numpy >= 1.8.2
* pandas >= 0.15.2
* plotly >= 1.6.6
* pymongo >= 2.7.2
* scipy >= 0.13.3
* statsmodels >= 0.6.1

These can be installed easily using [pip](http://pip.pypa.io/en/latest/index.html).

In addition, to run the [ASSEMBLE](./assemble_docs/assemble.ipynb) code you must compile the `C++` code provided in the [src directory](http://raw.githubusercontent.com/scalefreegan/egrin2-tools/master/src). Instructions for compiling this code are available [here](./assemble_docs/cpp_scripts.ipynb).

<h2> MongoDB Database Schema </h2>

The MongoDB Database Schema is available [here](https://raw.githubusercontent.com/baliga-lab/egrin2-tools/master/assemble/mongo_schema.ipynb)

<h2> About this wiki </h2>

This "*Wiki*" is an iPython notebook, which means that code, visualizations, and other neat stuff are directly embedded. The documents will teleport you to quick results and predictions or, if you need to go deeper, they will help guide you towards mastery. You can download these files or copy snippets of code, modify them, and run them on your machine to make them do what you want. Think of it as a living template.

*Fancy.* I know.

<h2> Credits </h2>

The tools were developed by [Aaron Brooks](http://www.aaronbrooks.info/), [David Reiss](http://www.systemsbiology.org/David-Reiss), [Wei-ju Wu](http://github.com/weiju), and [Micheleen Harris](http://github.com/micheleenharris). 

Comments and questions can be addressed to [Wei-ju Wu](https://github.com/weiju) or directed to the cMonkey2 [developer](http://groups.google.com/d/forum/cmonkey-dev) or [user](http://groups.google.com/d/forum/cmonkey-users) discussion groups.  

Have fun!

> [Aaron Brooks](http://www.aaronbrooks.info/), Feb 2015
