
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

## EGRIN2.0 MongoDB query using `coremFinder`

### In a nutshell

**Corems** or <u>condition-specific co-regulated modules</u> are sets of genes that are tightly co-expressed in a condition-specific manner and whose expression is often controlled by common transcriptional regulators.

*Expert note: A different perspective on `corems` is that they are highly-refined, reproducibly-detected, biclusters that violate some constraints imposed on cMonkey-detected biclusters.*

`coremFinder` mines information about corems that are detected by EGRIN 2.0. 

Typically, about half of the genes in the genome may be discovered in corems. For this subset of genes, the `coremFinder` function can return information about the corem, including:

- gene composition
- condition-specific activity
- edges contained in corem

This function can be combined with the [`agglom` function](basic_mining_agglom) to drive analysis of EGRIN 2.0 ensembles beyond genes contained in corems.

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

### `find_corem_info()` function

The `find_corem_info()` function is very similar to the [`agglom()` function](basic_mining_agglom). Basically, it co-associates information about corems, where the infomration supplied and retrieved is modulated by defining the arguments: `x`, `x_type`, and `y_type`. 

The function returns the requested information about a corem.

You can find out more about this function and its parameters by issuing the following commmand:


    ?e2q.find_corem_info

#### Example 1: Find corem genes

The most straightforward way to use `coremFinder` is to find genes contained in a corem.

For example, to find all genes in *E. coli* corem `#1` we would type:


    corem_1 = e2q.find_corem_info(db, x=1, x_type="corem", y_type="genes")
    corem_1




<div style="max-height:1000px;max-width:1500px;overflow:auto;">
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>genes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td> b3317</td>
    </tr>
    <tr>
      <th>1</th>
      <td> b3320</td>
    </tr>
    <tr>
      <th>2</th>
      <td> b3319</td>
    </tr>
    <tr>
      <th>3</th>
      <td> b3313</td>
    </tr>
    <tr>
      <th>4</th>
      <td> b3315</td>
    </tr>
    <tr>
      <th>5</th>
      <td> b3318</td>
    </tr>
    <tr>
      <th>6</th>
      <td> b3314</td>
    </tr>
    <tr>
      <th>7</th>
      <td> b3321</td>
    </tr>
    <tr>
      <th>8</th>
      <td> b3316</td>
    </tr>
  </tbody>
</table>
<p>9 rows × 1 columns</p>
</div>



There are several things to note in this query.

First the arguments:
- `x` specfies the query. This can be `gene(s)`, `condition(s)`, `GRE(s)`, or `edge(s)`. `x` can be a single entity or a list of entitites of the same type. 
- `x_type` indicates the type of `x`. This can include `gene`, `condition`, `gres`, and `edges`. Basically: "what is x?" The parameter typing is pretty flexible, so - for example - `rows` can be used instead of `genes`.
- `y_type` is the type of. Again, `genes`, `conditions`, `gres`, or `edges`. 
- `host` specifies where the MongoDB database is running. In this case it is running on a machine called `baligadev`. If you are hosting the database locally this would be `localhost`
- `db` is the name of the database you want to perform the query in. Typically databases are specified by the three letter organism code (e.g., **eco**) followed by **_db**. A list of maintained databases is available <a href="../check_dbs">here</a>.

Also notice that corems (like GREs) are named as integer values. 

It should also be noted that corems are ordered by their weighted-density. Thus, corem `#1` is the most densly connected corem in the network. Basically, this means that each gene in the corem is co-discovered frequently in biclusters with every other gene in that corem (strongly connected subnetwork). 

Here we see that if we translate the names of these genes, we find that they are part of a ribosomal operon, which makes sense in light of the fact that ribosomal genes are tightly co-expressed.


    e2q.row2id_batch(db, corem_1.genes.tolist(), return_field="name")




    [u'rplB',
     u'rplC',
     u'rplD',
     u'rplP',
     u'rplV',
     u'rplW',
     u'rpsC',
     u'rpsJ',
     u'rpsS']



#### Example 2: Find corems for a specific gene

More commonly, you want to know the corems to which a particualr gene belongs.

This can be accomplished by changing `x`, `x_type`, and `y_type`, as follows:


    carA_corems = e2q.find_corem_info(db, x="carA", x_type="gene", y_type="corems")
    carA_corems




<div style="max-height:1000px;max-width:1500px;overflow:auto;">
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>corems</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td> 107</td>
    </tr>
    <tr>
      <th>1</th>
      <td> 471</td>
    </tr>
    <tr>
      <th>2</th>
      <td> 835</td>
    </tr>
    <tr>
      <th>3</th>
      <td> 847</td>
    </tr>
  </tbody>
</table>
<p>4 rows × 1 columns</p>
</div>



We can see from this query that *carA* belongs to four corems. We could retrieve the genes in these corems like in `Example 1`:


    e2q.find_corem_info(db, x=carA_corems.corems.tolist(), x_type="corems", y_type="genes")




<div style="max-height:1000px;max-width:1500px;overflow:auto;">
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>genes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0 </th>
      <td> b0002</td>
    </tr>
    <tr>
      <th>1 </th>
      <td> b0003</td>
    </tr>
    <tr>
      <th>2 </th>
      <td> b0004</td>
    </tr>
    <tr>
      <th>3 </th>
      <td> b0032</td>
    </tr>
    <tr>
      <th>4 </th>
      <td> b0033</td>
    </tr>
    <tr>
      <th>5 </th>
      <td> b0197</td>
    </tr>
    <tr>
      <th>6 </th>
      <td> b0198</td>
    </tr>
    <tr>
      <th>7 </th>
      <td> b0273</td>
    </tr>
    <tr>
      <th>8 </th>
      <td> b0287</td>
    </tr>
    <tr>
      <th>9 </th>
      <td> b0336</td>
    </tr>
    <tr>
      <th>10</th>
      <td> b0337</td>
    </tr>
    <tr>
      <th>11</th>
      <td> b0522</td>
    </tr>
    <tr>
      <th>12</th>
      <td> b0523</td>
    </tr>
    <tr>
      <th>13</th>
      <td> b0572</td>
    </tr>
    <tr>
      <th>14</th>
      <td> b0573</td>
    </tr>
    <tr>
      <th>15</th>
      <td> b0750</td>
    </tr>
    <tr>
      <th>16</th>
      <td> b0754</td>
    </tr>
    <tr>
      <th>17</th>
      <td> b0775</td>
    </tr>
    <tr>
      <th>18</th>
      <td> b0776</td>
    </tr>
    <tr>
      <th>19</th>
      <td> b0777</td>
    </tr>
    <tr>
      <th>20</th>
      <td> b0778</td>
    </tr>
    <tr>
      <th>21</th>
      <td> b0860</td>
    </tr>
    <tr>
      <th>22</th>
      <td> b0907</td>
    </tr>
    <tr>
      <th>23</th>
      <td> b0908</td>
    </tr>
    <tr>
      <th>24</th>
      <td> b0931</td>
    </tr>
    <tr>
      <th>25</th>
      <td> b0945</td>
    </tr>
    <tr>
      <th>26</th>
      <td> b1062</td>
    </tr>
    <tr>
      <th>27</th>
      <td> b1761</td>
    </tr>
    <tr>
      <th>28</th>
      <td> b1849</td>
    </tr>
    <tr>
      <th>29</th>
      <td> b2103</td>
    </tr>
    <tr>
      <th>30</th>
      <td> b2104</td>
    </tr>
    <tr>
      <th>31</th>
      <td> b2312</td>
    </tr>
    <tr>
      <th>32</th>
      <td> b2313</td>
    </tr>
    <tr>
      <th>33</th>
      <td> b2476</td>
    </tr>
    <tr>
      <th>34</th>
      <td> b2497</td>
    </tr>
    <tr>
      <th>35</th>
      <td> b2499</td>
    </tr>
    <tr>
      <th>36</th>
      <td> b2500</td>
    </tr>
    <tr>
      <th>37</th>
      <td> b2557</td>
    </tr>
    <tr>
      <th>38</th>
      <td> b2600</td>
    </tr>
    <tr>
      <th>39</th>
      <td> b2601</td>
    </tr>
    <tr>
      <th>40</th>
      <td> b2818</td>
    </tr>
    <tr>
      <th>41</th>
      <td> b2838</td>
    </tr>
    <tr>
      <th>42</th>
      <td> b2913</td>
    </tr>
    <tr>
      <th>43</th>
      <td> b2942</td>
    </tr>
    <tr>
      <th>44</th>
      <td> b3008</td>
    </tr>
    <tr>
      <th>45</th>
      <td> b3089</td>
    </tr>
    <tr>
      <th>46</th>
      <td> b3172</td>
    </tr>
    <tr>
      <th>47</th>
      <td> b3212</td>
    </tr>
    <tr>
      <th>48</th>
      <td> b3213</td>
    </tr>
    <tr>
      <th>49</th>
      <td> b3359</td>
    </tr>
    <tr>
      <th>50</th>
      <td> b3654</td>
    </tr>
    <tr>
      <th>51</th>
      <td> b3769</td>
    </tr>
    <tr>
      <th>52</th>
      <td> b3770</td>
    </tr>
    <tr>
      <th>53</th>
      <td> b3771</td>
    </tr>
    <tr>
      <th>54</th>
      <td> b3772</td>
    </tr>
    <tr>
      <th>55</th>
      <td> b3774</td>
    </tr>
    <tr>
      <th>56</th>
      <td> b3824</td>
    </tr>
    <tr>
      <th>57</th>
      <td> b3829</td>
    </tr>
    <tr>
      <th>58</th>
      <td> b3941</td>
    </tr>
    <tr>
      <th>59</th>
      <td> b3956</td>
    </tr>
    <tr>
      <th></th>
      <td>...</td>
    </tr>
  </tbody>
</table>
<p>75 rows × 1 columns</p>
</div>



####Example 3: Logical operations

Similar to the `agglom` function we can implement logical operations. For example, if we wanted to know the genes that belonged to *all* of the corems in which *carA* is a member we would simply set `logic = "and"`


    e2q.find_corem_info(db, x=carA_corems.corems.tolist(), x_type="corems", y_type="genes", logic="and")




<div style="max-height:1000px;max-width:1500px;overflow:auto;">
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>genes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0 </th>
      <td> b0032</td>
    </tr>
    <tr>
      <th>1 </th>
      <td> b0033</td>
    </tr>
    <tr>
      <th>2 </th>
      <td> b0197</td>
    </tr>
    <tr>
      <th>3 </th>
      <td> b0198</td>
    </tr>
    <tr>
      <th>4 </th>
      <td> b0287</td>
    </tr>
    <tr>
      <th>5 </th>
      <td> b2500</td>
    </tr>
    <tr>
      <th>6 </th>
      <td> b2600</td>
    </tr>
    <tr>
      <th>7 </th>
      <td> b2601</td>
    </tr>
    <tr>
      <th>8 </th>
      <td> b3769</td>
    </tr>
    <tr>
      <th>9 </th>
      <td> b3770</td>
    </tr>
    <tr>
      <th>10</th>
      <td> b3771</td>
    </tr>
    <tr>
      <th>11</th>
      <td> b3772</td>
    </tr>
    <tr>
      <th>12</th>
      <td> b3956</td>
    </tr>
    <tr>
      <th>13</th>
      <td> b4005</td>
    </tr>
    <tr>
      <th>14</th>
      <td> b4006</td>
    </tr>
    <tr>
      <th>15</th>
      <td> b4064</td>
    </tr>
    <tr>
      <th>16</th>
      <td> b4246</td>
    </tr>
    <tr>
      <th>17</th>
      <td> b4488</td>
    </tr>
  </tbody>
</table>
<p>18 rows × 1 columns</p>
</div>



Notice that only 17 out of the 75 genes in these four corems are present in every one of the four corems

#### Example 4: Corem discovery based on experimental conditions

Similar to the gene example above, corems can be discovered based on the experimental conditions in which the genes in a corem are co-regulated as well. For example, the experimental conditions associated with corem `#1` can be discovered by changing the `y_type` supplied to one of the previous commands. Since there are many conditions, we will only display the first 10.


    corem_1_conditions = e2q.find_corem_info(db, x=1, x_type="corem", y_type="conditions")
    corem_1_conditions[0:10]




<div style="max-height:1000px;max-width:1500px;overflow:auto;">
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>conditions</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>           str_ctrl_0m</td>
    </tr>
    <tr>
      <th>1</th>
      <td>     str_str_K_relA_M9</td>
    </tr>
    <tr>
      <th>2</th>
      <td>    str_ctrl_K_relA_M9</td>
    </tr>
    <tr>
      <th>3</th>
      <td>           str_ctrl_M9</td>
    </tr>
    <tr>
      <th>4</th>
      <td> W3110_wt_luxS_glucose</td>
    </tr>
    <tr>
      <th>5</th>
      <td>  W3110_K_luxS_glucose</td>
    </tr>
    <tr>
      <th>6</th>
      <td>       suspension_24hr</td>
    </tr>
    <tr>
      <th>7</th>
      <td>       suspension_15hr</td>
    </tr>
    <tr>
      <th>8</th>
      <td>          biofilm_15hr</td>
    </tr>
    <tr>
      <th>9</th>
      <td>        str_str_LV_20m</td>
    </tr>
  </tbody>
</table>
<p>10 rows × 1 columns</p>
</div>



Likewise, we could retrieve all of the other corems that are also "active" in the first 10 conditions annotated to corem `#1` by: 


    e2q.find_corem_info(db, x=corem_1_conditions.conditions[0:10].tolist(), x_type="conditions", y_type="corems", logic="and")




<div style="max-height:1000px;max-width:1500px;overflow:auto;">
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>corems</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0 </th>
      <td>   1</td>
    </tr>
    <tr>
      <th>1 </th>
      <td>   3</td>
    </tr>
    <tr>
      <th>2 </th>
      <td>  45</td>
    </tr>
    <tr>
      <th>3 </th>
      <td>  46</td>
    </tr>
    <tr>
      <th>4 </th>
      <td>  55</td>
    </tr>
    <tr>
      <th>5 </th>
      <td>  74</td>
    </tr>
    <tr>
      <th>6 </th>
      <td>  76</td>
    </tr>
    <tr>
      <th>7 </th>
      <td> 104</td>
    </tr>
    <tr>
      <th>8 </th>
      <td> 111</td>
    </tr>
    <tr>
      <th>9 </th>
      <td> 114</td>
    </tr>
    <tr>
      <th>10</th>
      <td> 117</td>
    </tr>
    <tr>
      <th>11</th>
      <td> 119</td>
    </tr>
    <tr>
      <th>12</th>
      <td> 120</td>
    </tr>
    <tr>
      <th>13</th>
      <td> 135</td>
    </tr>
    <tr>
      <th>14</th>
      <td> 139</td>
    </tr>
    <tr>
      <th>15</th>
      <td> 145</td>
    </tr>
    <tr>
      <th>16</th>
      <td> 151</td>
    </tr>
    <tr>
      <th>17</th>
      <td> 311</td>
    </tr>
    <tr>
      <th>18</th>
      <td> 344</td>
    </tr>
    <tr>
      <th>19</th>
      <td> 391</td>
    </tr>
    <tr>
      <th>20</th>
      <td> 392</td>
    </tr>
    <tr>
      <th>21</th>
      <td> 402</td>
    </tr>
    <tr>
      <th>22</th>
      <td> 410</td>
    </tr>
    <tr>
      <th>23</th>
      <td> 416</td>
    </tr>
    <tr>
      <th>24</th>
      <td> 432</td>
    </tr>
    <tr>
      <th>25</th>
      <td> 477</td>
    </tr>
    <tr>
      <th>26</th>
      <td> 493</td>
    </tr>
    <tr>
      <th>27</th>
      <td> 559</td>
    </tr>
    <tr>
      <th>28</th>
      <td> 560</td>
    </tr>
    <tr>
      <th>29</th>
      <td> 570</td>
    </tr>
    <tr>
      <th>30</th>
      <td> 572</td>
    </tr>
    <tr>
      <th>31</th>
      <td> 576</td>
    </tr>
    <tr>
      <th>32</th>
      <td> 578</td>
    </tr>
    <tr>
      <th>33</th>
      <td> 579</td>
    </tr>
    <tr>
      <th>34</th>
      <td> 585</td>
    </tr>
    <tr>
      <th>35</th>
      <td> 595</td>
    </tr>
    <tr>
      <th>36</th>
      <td> 629</td>
    </tr>
    <tr>
      <th>37</th>
      <td> 647</td>
    </tr>
    <tr>
      <th>38</th>
      <td> 650</td>
    </tr>
    <tr>
      <th>39</th>
      <td> 655</td>
    </tr>
    <tr>
      <th>40</th>
      <td> 665</td>
    </tr>
    <tr>
      <th>41</th>
      <td> 693</td>
    </tr>
    <tr>
      <th>42</th>
      <td> 749</td>
    </tr>
    <tr>
      <th>43</th>
      <td> 768</td>
    </tr>
    <tr>
      <th>44</th>
      <td> 770</td>
    </tr>
    <tr>
      <th>45</th>
      <td> 811</td>
    </tr>
    <tr>
      <th>46</th>
      <td> 832</td>
    </tr>
    <tr>
      <th>47</th>
      <td> 835</td>
    </tr>
    <tr>
      <th>48</th>
      <td> 836</td>
    </tr>
    <tr>
      <th>49</th>
      <td> 837</td>
    </tr>
    <tr>
      <th>50</th>
      <td> 840</td>
    </tr>
    <tr>
      <th>51</th>
      <td> 884</td>
    </tr>
    <tr>
      <th>52</th>
      <td> 886</td>
    </tr>
    <tr>
      <th>53</th>
      <td> 889</td>
    </tr>
    <tr>
      <th>54</th>
      <td> 891</td>
    </tr>
    <tr>
      <th>55</th>
      <td> 917</td>
    </tr>
  </tbody>
</table>
<p>56 rows × 1 columns</p>
</div>



Thus there are 55 corems that are co-regulated in all of the (first) ten conditions in which the genes in corem `#1` are also co-regulated. 

#### Example 4: Edges

Technically, corems are "link-communities", meaning that they are sets of edges, where the edge is a co-regulatory assocaition between two genes (nodes). This is why a single gene (node) can belong to multiple corems (link-communities).

To retrieve that actual `edges` that define a corem, set `y_type` to `"edges"`:


    e2q.find_corem_info(db, x=1, x_type="corem", y_type="edges")




<div style="max-height:1000px;max-width:1500px;overflow:auto;">
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>edges</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0 </th>
      <td> b3313-b3314</td>
    </tr>
    <tr>
      <th>1 </th>
      <td> b3313-b3315</td>
    </tr>
    <tr>
      <th>2 </th>
      <td> b3313-b3316</td>
    </tr>
    <tr>
      <th>3 </th>
      <td> b3313-b3317</td>
    </tr>
    <tr>
      <th>4 </th>
      <td> b3313-b3318</td>
    </tr>
    <tr>
      <th>5 </th>
      <td> b3313-b3319</td>
    </tr>
    <tr>
      <th>6 </th>
      <td> b3313-b3320</td>
    </tr>
    <tr>
      <th>7 </th>
      <td> b3313-b3321</td>
    </tr>
    <tr>
      <th>8 </th>
      <td> b3314-b3315</td>
    </tr>
    <tr>
      <th>9 </th>
      <td> b3314-b3316</td>
    </tr>
    <tr>
      <th>10</th>
      <td> b3314-b3317</td>
    </tr>
    <tr>
      <th>11</th>
      <td> b3314-b3318</td>
    </tr>
    <tr>
      <th>12</th>
      <td> b3314-b3319</td>
    </tr>
    <tr>
      <th>13</th>
      <td> b3314-b3320</td>
    </tr>
    <tr>
      <th>14</th>
      <td> b3314-b3321</td>
    </tr>
    <tr>
      <th>15</th>
      <td> b3316-b3315</td>
    </tr>
    <tr>
      <th>16</th>
      <td> b3317-b3315</td>
    </tr>
    <tr>
      <th>17</th>
      <td> b3317-b3316</td>
    </tr>
    <tr>
      <th>18</th>
      <td> b3318-b3315</td>
    </tr>
    <tr>
      <th>19</th>
      <td> b3318-b3316</td>
    </tr>
    <tr>
      <th>20</th>
      <td> b3318-b3317</td>
    </tr>
    <tr>
      <th>21</th>
      <td> b3318-b3320</td>
    </tr>
    <tr>
      <th>22</th>
      <td> b3319-b3315</td>
    </tr>
    <tr>
      <th>23</th>
      <td> b3319-b3316</td>
    </tr>
    <tr>
      <th>24</th>
      <td> b3319-b3317</td>
    </tr>
    <tr>
      <th>25</th>
      <td> b3319-b3318</td>
    </tr>
    <tr>
      <th>26</th>
      <td> b3319-b3320</td>
    </tr>
    <tr>
      <th>27</th>
      <td> b3320-b3315</td>
    </tr>
    <tr>
      <th>28</th>
      <td> b3320-b3316</td>
    </tr>
    <tr>
      <th>29</th>
      <td> b3320-b3317</td>
    </tr>
    <tr>
      <th>30</th>
      <td> b3321-b3315</td>
    </tr>
    <tr>
      <th>31</th>
      <td> b3321-b3316</td>
    </tr>
    <tr>
      <th>32</th>
      <td> b3321-b3317</td>
    </tr>
    <tr>
      <th>33</th>
      <td> b3321-b3318</td>
    </tr>
    <tr>
      <th>34</th>
      <td> b3321-b3319</td>
    </tr>
    <tr>
      <th>35</th>
      <td> b3321-b3320</td>
    </tr>
  </tbody>
</table>
<p>36 rows × 1 columns</p>
</div>




    
