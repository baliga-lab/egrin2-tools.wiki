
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

# Basic Mining

## EGRIN2.0 MongoDB query using `agglom`

### In a nutshell

### Set-up

*Make sure ./egrin-tools/ folder is in your python path*

You can do this on Mac/Linux by adding the path to you Bash Shell Startup Files, e.g. ~/.bashrc or ~/.bash_profile

for example in ~/.bash_profile add the following line:

`export PYTHONPATH=$PYTHONPATH:path/to/egrin2-tools/`

### Load required modules


    import query.egrin2_query as e2q
    import pymongo
    client = pymongo.MongoClient(host='baligadev')
    db = client['eco_db']

There are several dependencies that need to be satisfied, including:
- pymongo
- numpy
- pandas
- joblib
- scipy
- statsmodels
- itertools

### `agglom` function

The agglom function is the centerpiece for querying information in the ensemble. 

Using this function you can co-associate any two bicluster features across the entire ensemble: so - biclusters, genes, conditions, and GREs with biclusters, genes, conditions, or GREs.

If you stack multiple `agglom` calls you can quickly build very complex queries. 

The `agglom` function has a simple, universal format. Basically it needs an input (`x`), the type of that input (`x_type`), the desired output type (`y_type`), and some infomration about the location of the EGRIN 2.0 MongoDB. 

The function will output a table of pvalues that reports the signifigance for each element in your output query type.

Let's take a look at the function itself, then we will explore serveral examples:


    ?e2q.agglom

#### Example 1: find co-regulated genes

In this example, we will mine the ensemble for genes discovered in biclusters with the gene *E. coli* carbamoyl phosphate synthetase, carA (b0032)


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
      <th>b1062</th>
      <td> 152</td>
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
      <th>b0337</th>
      <td> 154</td>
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
      <th>b4245</th>
      <td> 169</td>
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
      <th>b0032</th>
      <td> 198</td>
      <td> 198</td>
      <td>  0.000000e+00</td>
      <td>  0.000000e+00</td>
      <td>  0.000000e+00</td>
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
      <th>b2476</th>
      <td> 142</td>
      <td> 198</td>
      <td> 3.783051e-300</td>
      <td> 4.073085e-298</td>
      <td> 3.665776e-297</td>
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
      <th>b2312</th>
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
      <th>b0198</th>
      <td>  54</td>
      <td> 198</td>
      <td>  3.086539e-77</td>
      <td>  9.647922e-76</td>
      <td>  2.990856e-74</td>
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
      <th>b0197</th>
      <td>  48</td>
      <td> 198</td>
      <td>  8.154522e-66</td>
      <td>  2.469291e-64</td>
      <td>  7.901732e-63</td>
    </tr>
    <tr>
      <th>b4013</th>
      <td>  46</td>
      <td> 198</td>
      <td>  4.011807e-62</td>
      <td>  1.143365e-60</td>
      <td>  3.887441e-59</td>
    </tr>
    <tr>
      <th>b0907</th>
      <td>  46</td>
      <td> 198</td>
      <td>  4.011807e-62</td>
      <td>  1.143365e-60</td>
      <td>  3.887441e-59</td>
    </tr>
    <tr>
      <th>b2600</th>
      <td>  45</td>
      <td> 198</td>
      <td>  2.673409e-60</td>
      <td>  7.401525e-59</td>
      <td>  2.590534e-57</td>
    </tr>
    <tr>
      <th>b2601</th>
      <td>  44</td>
      <td> 198</td>
      <td>  1.720887e-58</td>
      <td>  4.632054e-57</td>
      <td>  1.667539e-55</td>
    </tr>
    <tr>
      <th>b3212</th>
      <td>  43</td>
      <td> 198</td>
      <td>  1.069629e-56</td>
      <td>  2.801271e-55</td>
      <td>  1.036470e-53</td>
    </tr>
    <tr>
      <th>b3172</th>
      <td>  37</td>
      <td> 198</td>
      <td>  2.884778e-46</td>
      <td>  6.988374e-45</td>
      <td>  2.795350e-43</td>
    </tr>
    <tr>
      <th>b3958</th>
      <td>  37</td>
      <td> 198</td>
      <td>  2.884778e-46</td>
      <td>  6.988374e-45</td>
      <td>  2.795350e-43</td>
    </tr>
    <tr>
      <th>b3213</th>
      <td>  37</td>
      <td> 198</td>
      <td>  2.884778e-46</td>
      <td>  6.988374e-45</td>
      <td>  2.795350e-43</td>
    </tr>
    <tr>
      <th>b4254</th>
      <td>  36</td>
      <td> 198</td>
      <td>  1.385367e-44</td>
      <td>  3.196239e-43</td>
      <td>  1.342420e-41</td>
    </tr>
    <tr>
      <th>b2818</th>
      <td>  36</td>
      <td> 198</td>
      <td>  1.385367e-44</td>
      <td>  3.196239e-43</td>
      <td>  1.342420e-41</td>
    </tr>
    <tr>
      <th>b0004</th>
      <td>  34</td>
      <td> 198</td>
      <td>  2.840051e-41</td>
      <td>  6.254567e-40</td>
      <td>  2.752010e-38</td>
    </tr>
    <tr>
      <th>b4488</th>
      <td>  34</td>
      <td> 198</td>
      <td>  2.840051e-41</td>
      <td>  6.254567e-40</td>
      <td>  2.752010e-38</td>
    </tr>
    <tr>
      <th>b0860</th>
      <td>  32</td>
      <td> 198</td>
      <td>  4.953595e-38</td>
      <td>  1.043486e-36</td>
      <td>  4.800034e-35</td>
    </tr>
    <tr>
      <th>b0199</th>
      <td>  32</td>
      <td> 198</td>
      <td>  4.953595e-38</td>
      <td>  1.043486e-36</td>
      <td>  4.800034e-35</td>
    </tr>
    <tr>
      <th>b3714</th>
      <td>  31</td>
      <td> 198</td>
      <td>  1.943526e-36</td>
      <td>  3.843422e-35</td>
      <td>  1.883277e-33</td>
    </tr>
    <tr>
      <th>b2156</th>
      <td>  31</td>
      <td> 198</td>
      <td>  1.943526e-36</td>
      <td>  3.843422e-35</td>
      <td>  1.883277e-33</td>
    </tr>
    <tr>
      <th>b2152</th>
      <td>  31</td>
      <td> 198</td>
      <td>  1.943526e-36</td>
      <td>  3.843422e-35</td>
      <td>  1.883277e-33</td>
    </tr>
    <tr>
      <th>b2913</th>
      <td>  30</td>
      <td> 198</td>
      <td>  7.306285e-35</td>
      <td>  1.335810e-33</td>
      <td>  7.079791e-32</td>
    </tr>
    <tr>
      <th>b1101</th>
      <td>  30</td>
      <td> 198</td>
      <td>  7.306285e-35</td>
      <td>  1.335810e-33</td>
      <td>  7.079791e-32</td>
    </tr>
    <tr>
      <th>b0031</th>
      <td>  30</td>
      <td> 198</td>
      <td>  7.306285e-35</td>
      <td>  1.335810e-33</td>
      <td>  7.079791e-32</td>
    </tr>
    <tr>
      <th>b0273</th>
      <td>  30</td>
      <td> 198</td>
      <td>  7.306285e-35</td>
      <td>  1.335810e-33</td>
      <td>  7.079791e-32</td>
    </tr>
    <tr>
      <th>b3771</th>
      <td>  29</td>
      <td> 198</td>
      <td>  2.629355e-33</td>
      <td>  4.549723e-32</td>
      <td>  2.547845e-30</td>
    </tr>
    <tr>
      <th>b3959</th>
      <td>  29</td>
      <td> 198</td>
      <td>  2.629355e-33</td>
      <td>  4.549723e-32</td>
      <td>  2.547845e-30</td>
    </tr>
    <tr>
      <th>b3770</th>
      <td>  29</td>
      <td> 198</td>
      <td>  2.629355e-33</td>
      <td>  4.549723e-32</td>
      <td>  2.547845e-30</td>
    </tr>
    <tr>
      <th>b0002</th>
      <td>  28</td>
      <td> 198</td>
      <td>  9.049612e-32</td>
      <td>  1.538434e-30</td>
      <td>  8.769074e-29</td>
    </tr>
    <tr>
      <th>b3772</th>
      <td>  27</td>
      <td> 198</td>
      <td>  2.975709e-30</td>
      <td>  4.805771e-29</td>
      <td>  2.883462e-27</td>
    </tr>
    <tr>
      <th>b0003</th>
      <td>  27</td>
      <td> 198</td>
      <td>  2.975709e-30</td>
      <td>  4.805771e-29</td>
      <td>  2.883462e-27</td>
    </tr>
    <tr>
      <th>b3960</th>
      <td>  27</td>
      <td> 198</td>
      <td>  2.975709e-30</td>
      <td>  4.805771e-29</td>
      <td>  2.883462e-27</td>
    </tr>
    <tr>
      <th></th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
  </tbody>
</table>
<p>259 rows × 5 columns</p>
</div>



There are several things to note in this query.

First the arguments:
- `x` specfies the query. This can be `gene(s)`, `condition(s)`, `GRE(s)`, or `bicluster(s)`. `x` can be a single entity or a list of entitites of the same type. 
- `x_type` indicates the type of `x`. This can include `gene`, `condition`, `gres`, and `biclusters`. Basically: "what is x?" The parameter typing is pretty flexible, so - for example - `rows` can be used instead of `genes`.
- `y_type` is the type of. Again, `genes`, `conditions`, `gres`, or `biclusters`. 
- `host` specifies where the MongoDB database is running. In this case it is running on a machine called `baligadev`. If you are hosting the database locally this would be `localhost`
- `db` is the name of the database you want to perform the query in. Typically databases are specified by the three letter organism code (e.g., **eco**) followed by **_db**. A list of maintained databases is available <a href="../check_dbs">here</a>.

Also note the output:

This is a table of all genes that are frequently co-discovered in biclusters with b0032 (carA). They are sorted by their relative "enrichment" in the sample `x` (where lower pval = greater enrichment). This is quantified by the hypergeometric distribution. To account for multiple testing, two corrections are  included: Benjamini-Hochberg correction (`qval_BH`; less stringent) and Bonferrnoni correction (`qval_bonferroni`; more stringent). 
    

#### Example 2: what if gene names have different formats?

We can easily change the format of `x`, which makes it easy to specify genes in any format, e.g. NCBI annotation or common name. Let's try to include a list of genes with two different naming formats. This time we will only return the first few elements using `.head()`


    e2q.agglom(db, x=["b0032","pyrL","b0031"], x_type="genes", y_type= "genes").head()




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



Here, two of the genes are Blattner Ids (b****), while the other is a common name. This is no problem for the query.

The lookup table is pretty extensive for genes (it comes from MicrobesOnline) so anything from common name to GI number can be matched. Cool, huh?

#### Example 3: alternative logic

You can specify the type of logic to use in grouping your query. 

For example, do you want do find biclusters where all genes `x` in your query are present (`and` logic) or biclusters where at least one of the genes is present (`or` logic). You can change the logical grouping of your query by specifying the `logic` parameter. 

This parameter can take one of three values: `and`, `or`, or `nor`. By default the command uses `or` logic. 

Here we change the logic employed in the previous query to "and", meaning that a bicluster must contain **all** of the query genes. Notice how the values change.


    e2q.agglom(db, x=["b0032","pyrL","b0031"], x_type="genes", y_type="genes", logic="and").head()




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
      <th>b4246</th>
      <td> 25</td>
      <td> 198</td>
      <td> 0.000000e+00</td>
      <td> 0.000000e+00</td>
      <td> 0.000000e+00</td>
    </tr>
    <tr>
      <th>b0032</th>
      <td> 25</td>
      <td> 198</td>
      <td> 0.000000e+00</td>
      <td> 0.000000e+00</td>
      <td> 0.000000e+00</td>
    </tr>
    <tr>
      <th>b0031</th>
      <td> 25</td>
      <td> 198</td>
      <td> 0.000000e+00</td>
      <td> 0.000000e+00</td>
      <td> 0.000000e+00</td>
    </tr>
    <tr>
      <th>b4006</th>
      <td> 24</td>
      <td> 198</td>
      <td> 5.510260e-57</td>
      <td> 3.981163e-55</td>
      <td> 1.592465e-54</td>
    </tr>
    <tr>
      <th>b1062</th>
      <td> 23</td>
      <td> 198</td>
      <td> 2.604624e-53</td>
      <td> 1.075338e-51</td>
      <td> 7.527363e-51</td>
    </tr>
  </tbody>
</table>
<p>5 rows × 5 columns</p>
</div>



Logical operations can provide a substantial amount of power to your queries. For example, imagine that you not only want to know when *b0032*, *pyrL*, and *b0031* are co-regulated **but also when they are not**. This can be done using the logical operator `nor`.

#### Example 4: other associations

So far we have mined gene-gene co-associations, but there are other associations in the ensemble that are also available, including conditions, and GREs, and biclusters. 

Each of these can be accessed by changing the `x_type` and `y_type` parameter.

#### Conditions

For example to find conditions where these genes are co-regulated, we change `y_type` to `conditions`:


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



#### GREs

To discover GREs located upstream of these genes we change `y_type` to `gre`:


    e2q.agglom(db, x=["b0032","pyrL","b0031"], x_type="genes", y_type="gre", logic="or").head()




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
      <th>11 </th>
      <td> 187</td>
      <td> 231</td>
      <td> 9.726498e-267</td>
      <td> 5.252309e-265</td>
      <td> 5.252309e-265</td>
    </tr>
    <tr>
      <th>81 </th>
      <td>  42</td>
      <td>  48</td>
      <td>  2.936386e-64</td>
      <td>  7.928242e-63</td>
      <td>  1.585648e-62</td>
    </tr>
    <tr>
      <th>12 </th>
      <td>  41</td>
      <td> 211</td>
      <td>  6.248311e-26</td>
      <td>  1.124696e-24</td>
      <td>  3.374088e-24</td>
    </tr>
    <tr>
      <th>309</th>
      <td>  14</td>
      <td>  19</td>
      <td>  2.195152e-21</td>
      <td>  2.606271e-20</td>
      <td>  1.185382e-19</td>
    </tr>
    <tr>
      <th>197</th>
      <td>  16</td>
      <td>  27</td>
      <td>  2.413214e-21</td>
      <td>  2.606271e-20</td>
      <td>  1.303136e-19</td>
    </tr>
  </tbody>
</table>
<p>5 rows × 5 columns</p>
</div>



Note that GRE names in ensemble are integer values, thus GRE `#1` is simply called `1`

#### Biclusters

Finally: to return biclusters we change `y_type` to `bicluster`.


    e2q.agglom(db, x=["b0032","pyrL","b0031"], x_type="genes", y_type="bicluster", logic="or").head()

    WARNING:root:Will return bicluster _id. The results might surprise you...





<div style="max-height:1000px;max-width:1500px;overflow:auto;">
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>_id</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td> 54ee42396a208812a205295a</td>
    </tr>
    <tr>
      <th>1</th>
      <td> 54ee42396a208812a2052982</td>
    </tr>
    <tr>
      <th>2</th>
      <td> 54ee42826a208812a2052b61</td>
    </tr>
    <tr>
      <th>3</th>
      <td> 54ee42836a208812a2052ce0</td>
    </tr>
    <tr>
      <th>4</th>
      <td> 54ee430d6a208812a2053120</td>
    </tr>
  </tbody>
</table>
<p>5 rows × 1 columns</p>
</div>



Please note that this returns MongoDB `_id`s for the biclusters, which are not by themselves useful or informative. Rather, these `_id`s can be used in other queries (e.g. `fimoFinder`) or to query MongoDB directly.
