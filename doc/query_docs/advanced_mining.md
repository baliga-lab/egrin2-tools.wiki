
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
        <a style="color:black;text-decoration:none;" title="Assemble" href="_docs/assemble">
            <img src="https://github.com/baliga-lab/egrin2-tools/blob/master/css/iconmonstr-puzzle-17-icon.svg" height = "30" width = "30" style="display:inline">
        </a>
        <a style="color:black;text-decoration:none;" title="Query" href="query">
            <img src="https://github.com/baliga-lab/egrin2-tools/blob/master/css/iconmonstr-flask-3-icon.svg" height = "30" width = "30" style="display:inline">
        </a>
</div>

# Advanced Mining

## Customizing EGRIN2.0 MongoDB queries

### In a nutshell

Information hosted in the EGRIN 2.0 MongoDB databases can be used directly to extend EGRIN 2.0 queries and analysis. 

### Set-up

* As usual, make sure ./egrin-tools/ folder is in your python path*

You can do this on Mac/Linux by adding the path to you Bash Shell Startup Files, e.g. ~/.bashrc or ~/.bash_profile

for example in ~/.bash_profile add the following line:

`export PYTHONPATH=$PYTHONPATH:path/to/egrin2-tools/`

### Load required modules


    import query.egrin2_query as e2q
    import pymongo
    import pandas as pd
    
    client = pymongo.MongoClient(host='localhost')
    db = client['eco_db']

There are several dependencies that need to be satisfied, including:
- pymongo
- numpy
- pandas
- joblib
- scipy
- statsmodels
- itertools

### Run agglom function

#### Example 1: Find genes co-regulated in biclusters with the gene carA (b0032)


    carA_genes = e2q.agglom(db, x="b0032", x_type="genes", y_type="genes")


    carA_genes




<div style="max-height:1000px;max-width:1500px;overflow:auto;">
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>counts</th>
      <th>all_counts</th>
      <th>pval</th>
      <th>qval_BH</th>
      <th>qval_bonferroni</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>b0032</th>
      <td> 198</td>
      <td> 198</td>
      <td>  0.000000e+00</td>
      <td>  0.000000e+00</td>
      <td>  0.000000e+00</td>
    </tr>
    <tr>
      <th>b0033</th>
      <td> 173</td>
      <td> 198</td>
      <td>  0.000000e+00</td>
      <td>  0.000000e+00</td>
      <td>  0.000000e+00</td>
    </tr>
    <tr>
      <th>b4245</th>
      <td> 169</td>
      <td> 198</td>
      <td>  0.000000e+00</td>
      <td>  0.000000e+00</td>
      <td>  0.000000e+00</td>
    </tr>
    <tr>
      <th>b4244</th>
      <td> 167</td>
      <td> 198</td>
      <td>  0.000000e+00</td>
      <td>  0.000000e+00</td>
      <td>  0.000000e+00</td>
    </tr>
    <tr>
      <th>b0337</th>
      <td> 154</td>
      <td> 198</td>
      <td>  0.000000e+00</td>
      <td>  0.000000e+00</td>
      <td>  0.000000e+00</td>
    </tr>
    <tr>
      <th>b0336</th>
      <td> 153</td>
      <td> 198</td>
      <td>  0.000000e+00</td>
      <td>  0.000000e+00</td>
      <td>  0.000000e+00</td>
    </tr>
    <tr>
      <th>b1062</th>
      <td> 152</td>
      <td> 198</td>
      <td>  0.000000e+00</td>
      <td>  0.000000e+00</td>
      <td>  0.000000e+00</td>
    </tr>
    <tr>
      <th>b2476</th>
      <td> 142</td>
      <td> 198</td>
      <td> 3.783051e-300</td>
      <td> 4.073085e-298</td>
      <td> 3.665776e-297</td>
    </tr>
    <tr>
      <th>b2499</th>
      <td> 142</td>
      <td> 198</td>
      <td> 3.783051e-300</td>
      <td> 4.073085e-298</td>
      <td> 3.665776e-297</td>
    </tr>
    <tr>
      <th>b2312</th>
      <td> 141</td>
      <td> 198</td>
      <td> 5.664712e-297</td>
      <td> 4.574255e-295</td>
      <td> 5.489106e-294</td>
    </tr>
    <tr>
      <th>b2313</th>
      <td> 141</td>
      <td> 198</td>
      <td> 5.664712e-297</td>
      <td> 4.574255e-295</td>
      <td> 5.489106e-294</td>
    </tr>
    <tr>
      <th>b2557</th>
      <td> 141</td>
      <td> 198</td>
      <td> 5.664712e-297</td>
      <td> 4.574255e-295</td>
      <td> 5.489106e-294</td>
    </tr>
    <tr>
      <th>b0522</th>
      <td> 138</td>
      <td> 198</td>
      <td> 1.477589e-287</td>
      <td> 1.101372e-285</td>
      <td> 1.431783e-284</td>
    </tr>
    <tr>
      <th>b1849</th>
      <td> 136</td>
      <td> 198</td>
      <td> 2.280977e-281</td>
      <td> 1.578762e-279</td>
      <td> 2.210267e-278</td>
    </tr>
    <tr>
      <th>b4006</th>
      <td> 132</td>
      <td> 198</td>
      <td> 3.382871e-269</td>
      <td> 2.185335e-267</td>
      <td> 3.278002e-266</td>
    </tr>
    <tr>
      <th>b0523</th>
      <td> 129</td>
      <td> 198</td>
      <td> 3.043903e-260</td>
      <td> 1.843464e-258</td>
      <td> 2.949542e-257</td>
    </tr>
    <tr>
      <th>b3654</th>
      <td> 128</td>
      <td> 198</td>
      <td> 2.728256e-257</td>
      <td> 1.555106e-255</td>
      <td> 2.643680e-254</td>
    </tr>
    <tr>
      <th>b4246</th>
      <td> 126</td>
      <td> 198</td>
      <td> 1.964952e-251</td>
      <td> 1.057799e-249</td>
      <td> 1.904038e-248</td>
    </tr>
    <tr>
      <th>b2500</th>
      <td> 122</td>
      <td> 198</td>
      <td> 6.646122e-240</td>
      <td> 3.389522e-238</td>
      <td> 6.440093e-237</td>
    </tr>
    <tr>
      <th>b2497</th>
      <td> 112</td>
      <td> 198</td>
      <td> 4.061863e-212</td>
      <td> 1.967973e-210</td>
      <td> 3.935945e-209</td>
    </tr>
    <tr>
      <th>b4064</th>
      <td> 102</td>
      <td> 198</td>
      <td> 9.823972e-186</td>
      <td> 4.533061e-184</td>
      <td> 9.519429e-183</td>
    </tr>
    <tr>
      <th>b0945</th>
      <td>  96</td>
      <td> 198</td>
      <td> 1.511792e-170</td>
      <td> 6.658758e-169</td>
      <td> 1.464927e-167</td>
    </tr>
    <tr>
      <th>b4005</th>
      <td>  89</td>
      <td> 198</td>
      <td> 2.020583e-153</td>
      <td> 8.512805e-152</td>
      <td> 1.957945e-150</td>
    </tr>
    <tr>
      <th>b3941</th>
      <td>  58</td>
      <td> 198</td>
      <td>  3.940658e-85</td>
      <td>  1.591041e-83</td>
      <td>  3.818498e-82</td>
    </tr>
    <tr>
      <th>b3359</th>
      <td>  57</td>
      <td> 198</td>
      <td>  3.886443e-83</td>
      <td>  1.448447e-81</td>
      <td>  3.765963e-80</td>
    </tr>
    <tr>
      <th>b3829</th>
      <td>  57</td>
      <td> 198</td>
      <td>  3.886443e-83</td>
      <td>  1.448447e-81</td>
      <td>  3.765963e-80</td>
    </tr>
    <tr>
      <th>b4024</th>
      <td>  56</td>
      <td> 198</td>
      <td>  3.714681e-81</td>
      <td>  1.333158e-79</td>
      <td>  3.599526e-78</td>
    </tr>
    <tr>
      <th>b0908</th>
      <td>  55</td>
      <td> 198</td>
      <td>  3.440262e-79</td>
      <td>  1.149522e-77</td>
      <td>  3.333614e-76</td>
    </tr>
    <tr>
      <th>b3774</th>
      <td>  55</td>
      <td> 198</td>
      <td>  3.440262e-79</td>
      <td>  1.149522e-77</td>
      <td>  3.333614e-76</td>
    </tr>
    <tr>
      <th>b3008</th>
      <td>  54</td>
      <td> 198</td>
      <td>  3.086539e-77</td>
      <td>  9.647922e-76</td>
      <td>  2.990856e-74</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>b1603</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b0537</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b0070</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b3574</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b2000</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b1247</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b0854</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b0862</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b2255</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b2924</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b2018</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b0793</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b2290</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b0296</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b2552</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b1473</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b3237</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b3478</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b0450</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b2749</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b2599</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b3715</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b1286</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b3910</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b1913</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b2817</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b2252</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b3426</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b3666</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
    <tr>
      <th>b3954</th>
      <td>   3</td>
      <td> 198</td>
      <td>  3.154301e-02</td>
      <td>  1.180123e-01</td>
      <td>  1.000000e+00</td>
    </tr>
  </tbody>
</table>
<p>259 rows × 5 columns</p>
</div>



There are several things to note in this query.

First the arguments:
- `x` specfies the query. This can be gene(s), condition(s), GRE(s), or bicluster(s). `x` can be a single entity or a list of entitites of the same type. 
- `x_type` indicates the type of `x`. This can include gene, condition, gres, and biclusters. Basically: what is x? The parameter typing is pretty flexible, so - for example - `rows` can be used instead of `genes`.
- `y_type` is the type of. Again, genes, conditions, gres, or biclusters. 
- `host` specifies where the MongoDB database is running. In this case it is running on a machine called `primordial` (my box). If you are hosting the database locally this would be `localhost`
- `db` is the name of the database you want to perform the query in. Typically databases are specified by the three letter organism code (e.g., **eco**) followed by **_db**. 

Also note the output:

This is a table of all genes that are frequently co-discovered in biclusters with b0032 (carA). They are sorted by their relative "enrichment" in the sample `x` (where lower pval = greater enrichment). This is quantified by the hypergeometric distribution. To account for multiple testing, two corrections are  included: Benjamini-Hochber correction (`qval_BH`; less stringent) and Bonferrnoni correction (`qval_bonferroni`; more stringent). 
    

We can easily change the format of `x`, which makes it easy to specify genes in any format. Let's try to include a list of genes with two different naming formats. This time we will only return the first few elements using `.head()`


    e2q.agglom(db, x=["b0032","pyrL","b0031"], x_type="genes", y_type="genes").head()




<div style="max-height:1000px;max-width:1500px;overflow:auto;">
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>counts</th>
      <th>all_counts</th>
      <th>pval</th>
      <th>qval_BH</th>
      <th>qval_bonferroni</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>b4244</th>
      <td> 179</td>
      <td> 198</td>
      <td> 0</td>
      <td> 0</td>
      <td> 0</td>
    </tr>
    <tr>
      <th>b0033</th>
      <td> 180</td>
      <td> 198</td>
      <td> 0</td>
      <td> 0</td>
      <td> 0</td>
    </tr>
    <tr>
      <th>b4245</th>
      <td> 185</td>
      <td> 198</td>
      <td> 0</td>
      <td> 0</td>
      <td> 0</td>
    </tr>
    <tr>
      <th>b0031</th>
      <td> 198</td>
      <td> 198</td>
      <td> 0</td>
      <td> 0</td>
      <td> 0</td>
    </tr>
    <tr>
      <th>b4246</th>
      <td> 198</td>
      <td> 198</td>
      <td> 0</td>
      <td> 0</td>
      <td> 0</td>
    </tr>
  </tbody>
</table>
<p>5 rows × 5 columns</p>
</div>



The lookup table is pretty extensive for genes (it comes from MicrobesOnline) so anything from common name to GI number can be matched. Cool, huh?

You can also specify the type of logic to use in grouping your query. For example, do you want do find biclusters where all genes `x` in your query are present (`and` logic) or biclusters where at least one of the genes is present (`or` logic). You can change the logical grouping of your query by specifying the `logic` parameter. This parameter can take one of three values: `and`, `or`, or `nor`. By default the command uses `and` logic. 

Here we change the logic employed in the previous query. Notice how the values change.


    e2q.agglom(db, x=["b0032","pyrL","b0031"], x_type="genes", y_type="genes", logic="or").head()




<div style="max-height:1000px;max-width:1500px;overflow:auto;">
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>counts</th>
      <th>all_counts</th>
      <th>pval</th>
      <th>qval_BH</th>
      <th>qval_bonferroni</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>b4244</th>
      <td> 179</td>
      <td> 198</td>
      <td> 0</td>
      <td> 0</td>
      <td> 0</td>
    </tr>
    <tr>
      <th>b0033</th>
      <td> 180</td>
      <td> 198</td>
      <td> 0</td>
      <td> 0</td>
      <td> 0</td>
    </tr>
    <tr>
      <th>b4245</th>
      <td> 185</td>
      <td> 198</td>
      <td> 0</td>
      <td> 0</td>
      <td> 0</td>
    </tr>
    <tr>
      <th>b0031</th>
      <td> 198</td>
      <td> 198</td>
      <td> 0</td>
      <td> 0</td>
      <td> 0</td>
    </tr>
    <tr>
      <th>b4246</th>
      <td> 198</td>
      <td> 198</td>
      <td> 0</td>
      <td> 0</td>
      <td> 0</td>
    </tr>
  </tbody>
</table>
<p>5 rows × 5 columns</p>
</div>



Logical operations can provide a substantial amount of power to your queries. For example, imagine that you not only want to know when *b0032*, *pyrL*, and *b0031* are co-regulated **but also when they are not**. This can be done using the logical operator `nor`.

First we query for conditions where they are co-regulated:


    e2q.agglom(db, x=["b0032","pyrL","b0031"], x_type="genes", y_type="conditions", logic="or").head()




<div style="max-height:1000px;max-width:1500px;overflow:auto;">
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>counts</th>
      <th>all_counts</th>
      <th>pval</th>
      <th>qval_BH</th>
      <th>qval_bonferroni</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>rb_del_rpoS_biofilm</th>
      <td> 240</td>
      <td> 12921</td>
      <td> 2.849586e-13</td>
      <td> 7.228851e-11</td>
      <td> 1.327907e-10</td>
    </tr>
    <tr>
      <th>biofilm_24hr_del_yceP</th>
      <td> 239</td>
      <td> 12879</td>
      <td> 3.889790e-13</td>
      <td> 7.228851e-11</td>
      <td> 1.812642e-10</td>
    </tr>
    <tr>
      <th>ik_H2_T4</th>
      <td> 232</td>
      <td> 12380</td>
      <td> 4.653767e-13</td>
      <td> 7.228851e-11</td>
      <td> 2.168655e-10</td>
    </tr>
    <tr>
      <th>MG1063_uninduced_t180</th>
      <td> 232</td>
      <td> 12543</td>
      <td> 2.190004e-12</td>
      <td> 2.551355e-10</td>
      <td> 1.020542e-09</td>
    </tr>
    <tr>
      <th>rb_del_rpoS_exponential</th>
      <td> 226</td>
      <td> 12198</td>
      <td> 5.366065e-12</td>
      <td> 5.001173e-10</td>
      <td> 2.500586e-09</td>
    </tr>
  </tbody>
</table>
<p>5 rows × 5 columns</p>
</div>



Now we can compare these conditions to conditions that are exluded from biclusters where at least one of the genes is present:


    e2q.agglom(db, x=["b0032","pyrL","b0031"], x_type="genes", y_type= "conditions", logic="nor").head()




<div style="max-height:1000px;max-width:1500px;overflow:auto;">
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>counts</th>
      <th>all_counts</th>
      <th>pval</th>
      <th>qval_BH</th>
      <th>qval_bonferroni</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>har_S0_R_noIPTG</th>
      <td> 12933</td>
      <td> 13045</td>
      <td> 2.442307e-09</td>
      <td> 0.000001</td>
      <td> 0.000001</td>
    </tr>
    <tr>
      <th>MOPS_K_dps_stationary2</th>
      <td> 10149</td>
      <td> 10230</td>
      <td> 5.916970e-09</td>
      <td> 0.000001</td>
      <td> 0.000003</td>
    </tr>
    <tr>
      <th>BW25113_K_tnaA_30C_biofilm_indole_control</th>
      <td> 11308</td>
      <td> 11403</td>
      <td> 9.537266e-09</td>
      <td> 0.000001</td>
      <td> 0.000004</td>
    </tr>
    <tr>
      <th>MG1655_kanamycin_t60</th>
      <td> 11240</td>
      <td> 11337</td>
      <td> 5.362424e-08</td>
      <td> 0.000006</td>
      <td> 0.000025</td>
    </tr>
    <tr>
      <th>dilution_t3</th>
      <td> 12110</td>
      <td> 12219</td>
      <td> 1.446307e-07</td>
      <td> 0.000013</td>
      <td> 0.000067</td>
    </tr>
  </tbody>
</table>
<p>5 rows × 5 columns</p>
</div>



Understanding condition-specific co-regulation of gene modules is what EGRIN **2.0** is all about. Because MongoDB allows for flexible document structures, we've included options for rich experimental annotation. Providing details about what is going on in an experiment (metainformation) provides an additional layer of inquiry (and hopefully insight). In the next few examples, I  demonstrate how you might use the experimental annotations in interesting ways.

First, let's get an idea for what these experimental annotations might look like. Let's use the condition called `rb_del_rpoS_biofilm` that came up as a condition where *b0032*, *pyrL*, and *b0031* are co-regulated.

To do this we need to connect to the database.


    client = pymongo.MongoClient(host="localhost", port=27017 )

Now we can query the `col_info` collection in our database. Here I am just returning the field called `additional_info`, which is where we store all of the optional annotations. These annotations come directly from the M3D database. The full databse schema is available for your reference on the [wiki](https://github.com/baliga-lab/egrin2-tools/wiki/Database-Schema).


    client["eco_db"].col_info.find_one({"egrin2_col_name": "rb_del_rpoS_biofilm"}, {"_id": 0, "additional_info": 1})




    {u'additional_info': [{u'name': u'aeration',
       u'units': nan,
       u'value': u'assumed_anaerobic'},
      {u'name': u'ammonium_chloride', u'units': u'mM', u'value': u'9.52'},
      {u'name': u'ammonium_molybdate', u'units': u'mM', u'value': u'0.00000291'},
      {u'name': u'boric_acid', u'units': u'mM', u'value': u'0.000401'},
      {u'name': u'calcium_chloride', u'units': u'mM', u'value': u'0.0005'},
      {u'name': u'cobalt_chloride', u'units': u'mM', u'value': u'0.0000303'},
      {u'name': u'culture_temperature', u'units': u'Celsius', u'value': u'37'},
      {u'name': u'culture_type', u'units': nan, u'value': u'fed_batch'},
      {u'name': u'culture_vessel', u'units': nan, u'value': u'flow cell'},
      {u'name': u'cupric_sulfate', u'units': u'mM', u'value': u'0.00000961'},
      {u'name': u'experimenter', u'units': nan, u'value': u'Ito A'},
      {u'name': u'ferrous_sulfate', u'units': u'mM', u'value': u'0.01'},
      {u'name': u'glucose', u'units': u'mM', u'value': u'11.1'},
      {u'name': u'growth_phase', u'units': nan, u'value': u'biofilm'},
      {u'name': u'magnesium_chloride', u'units': u'mM', u'value': u'0.525'},
      {u'name': u'manganese(II)_chloride',
       u'units': u'mM',
       u'value': u'0.0000808'},
      {u'name': u'MOPS', u'units': u'mM', u'value': u'40'},
      {u'name': u'note',
       u'units': nan,
       u'value': u'channel dimensions: 1x4x40 mm, medium pumped thru at 0.25 mL/min, samples taken at 72 hrs'},
      {u'name': u'perturbation', u'units': nan, u'value': u'knockout'},
      {u'name': u'perturbation_gene', u'units': nan, u'value': u'rpoS'},
      {u'name': u'potassium_phosphate_monobasic',
       u'units': u'mM',
       u'value': u'1.32'},
      {u'name': u'potassium_sulfate', u'units': u'mM', u'value': u'0.276'},
      {u'name': u'RNA_prep_type', u'units': nan, u'value': u'RNeasy'},
      {u'name': u'RNA_stop_solution', u'units': nan, u'value': u'RNAprotect'},
      {u'name': u'sodium_chloride', u'units': u'mM', u'value': u'50'},
      {u'name': u'strain', u'units': nan, u'value': u'MG1655 del rpoS'},
      {u'name': u'structured_metadata', u'units': nan, u'value': u'complete'},
      {u'name': u'thiamine_HCl', u'units': u'mM', u'value': u'0.2964'},
      {u'name': u'tricine', u'units': u'mM', u'value': u'4'},
      {u'name': u'zinc_sulfate', u'units': u'mM', u'value': u'0.00000974'}]}



Notice that each optional annotation has `name`, `units`, and `value` fields. We can take advatage of this information and the nice query features of MongoDB to compose more powerful queries. 

For example, you might have noticed in our original query that several conditions with `biofilm` in their titles came up. Maybe our genes play some role in biofilm-related processes? Let's see if we can return all genes that are co-regulated in conditions where `growth_phase` is `biofim`. 

To do that we need to retrieve all of the conditions where `growth_phase` is `biofilm`. 


    biofilm_conds = pd.DataFrame(list(client["eco_db"].col_info.find({"additional_info.name": "growth_phase", "additional_info.value": "biofilm"}, {"_id": 0, "egrin2_col_name": 1})))


    print biofilm_conds.head()

             egrin2_col_name
    0         biofilm_K_yceP
    1  biofilm_K_yceP_indole
    2     biofilm_wt_glucose
    3         biofilm_K_trpE
    4         biofilm_K_tnaA
    
    [5 rows x 1 columns]



    biofilm_conds.count()




    egrin2_col_name    46
    dtype: int64



There are 46 conditions annotated as `biofilm`. Just for fun, let's say we wanted restrict these conditions to those where the strain used was *E. coli* K-12 MG1655. 


    biofilm_conds_MG1655 = pd.DataFrame(list(client["eco_db"].col_info.find({"$and": [{"additional_info.name": "strain", "additional_info.value": {"$regex": "MG1655" } }, { "additional_info.name": "growth_phase", "additional_info.value": "biofilm"}]}, {"_id":0, "egrin2_col_name": 1})))


    biofilm_conds_MG1655.head()




<div style="max-height:1000px;max-width:1500px;overflow:auto;">
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>egrin2_col_name</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>         MG1655_wt_24hr_biofilm</td>
    </tr>
    <tr>
      <th>1</th>
      <td> MG1655_wt_R1drd19_24hr_biofilm</td>
    </tr>
    <tr>
      <th>2</th>
      <td>            rb_del_rpoS_biofilm</td>
    </tr>
    <tr>
      <th>3</th>
      <td>                  rb_wt_biofilm</td>
    </tr>
    <tr>
      <th>4</th>
      <td>       bform_biofilm_attachment</td>
    </tr>
  </tbody>
</table>
</div>




    biofilm_conds_MG1655.count()




    egrin2_col_name    11
    dtype: int64



You can see that these 11 are a subset of the 46 originally returned. This query highlights some features of MongoDB queries. Here we've used a regular expression to find documents where the `strain` annotation contained the values `"MG1655"`. You can also find documents by value comparisons (e.g. equalities/inequalities). The document searching capabilities of MongoDB are pretty extensive. You can learn more about query operators in MongoDB [here](http://docs.mongodb.org/manual/reference/operator/query/). 

Now we can find the genes that are co-regulated in the 11 experiments where the `growth phase` was `biofilm`. Here I will use the `and` logical operator, which would be the most stringent criteria (i.e. all conditions must be present in the bicluster).


    biofilm_genes = e2q.agglom(db, x=biofilm_conds_MG1655.egrin2_col_name.tolist(), x_type="conditions", y_type="genes", logic="and")


    print biofilm_genes.head()

           counts  all_counts      pval   qval_BH  qval_bonferroni
    b3963       4         198  0.000005  0.001972         0.003943
    b2796       4         198  0.000005  0.001972         0.003943
    b3774       3         198  0.000116  0.002955         0.088654
    b4443       3         198  0.000116  0.002955         0.088654
    b3357       3         198  0.000116  0.002955         0.088654
    
    [5 rows x 5 columns]


We can restrict this list to genes that surpass a multiple testing correction at a qval threshold of 0.05.


    biofilm_genes_sig = biofilm_genes.qval_BH[biofilm_genes.qval_BH < 0.05]


    biofilm_genes_sig.shape[0]




    761



There are 761 genes that meet our criteria. Now we can see if our genes are in this list.


    "b0032" in biofilm_genes.qval_BH[biofilm_genes.qval_BH < 0.05]




    True




    e2q.row2id_batch(db, ["pyrL"], return_field = "egrin2_row_name")[0] in biofilm_genes.qval_BH[biofilm_genes.qval_BH < 0.05]




    False




    "b0031" in biofilm_genes.qval_BH[biofilm_genes.qval_BH < 0.05]




    False



So 1 out of 3 of our genes occur frequently in biolfim annotated conditions. Not very strong support for our hypothesis. 

In this example, however, we also see an example of name translation using the row2id_batch() function. Here we need to translate the common name *pyrL* to the name used in EGRIN 2.0, *b4246*. We did that as follows:


    print e2q.row2id_batch(db, ["pyrL"], return_field="egrin2_row_name")[0]

    b4246



    
