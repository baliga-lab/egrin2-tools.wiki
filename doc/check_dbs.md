
<div align="right" vertical-align="middle" style="border: 2px solid;border-radius: 5px;background-color:lightgrey;padding:5px;padding-right:20px;padding-left:10px;">
        <a style="color:black;text-decoration:none;" title="Home" href="index">
            <img src="https://github.com/baliga-lab/egrin2-tools/blob/master/css/iconmonstr-christmas-house-icon.svg" height = "30" width = "30" style="display:inline">
        </a>
        &nbsp;
        <b>|</b>
        &nbsp;
        <a style="color:black;text-decoration:none;" title="Build" href=".//build">
            <img src="https://github.com/baliga-lab/egrin2-tools/blob/master/css/iconmonstr-puzzle-icon.svg" height = "30" width = "30" style="display:inline">
        </a>
        <a style="color:black;text-decoration:none;" title="Assemble" href=".//assemble">
            <img src="https://github.com/baliga-lab/egrin2-tools/blob/master/css/iconmonstr-puzzle-17-icon.svg" height = "30" width = "30" style="display:inline">
        </a>
        <a style="color:black;text-decoration:none;" title="Query" href=".//query">
            <img src="https://github.com/baliga-lab/egrin2-tools/blob/master/css/iconmonstr-flask-3-icon.svg" height = "30" width = "30" style="display:inline">
        </a>
</div>

<h1>Check available ensembles</h1>


    from pymongo import MongoClient
    import pandas as pd
    import datetime
    
    client = MongoClient(host="baligadev")
    dbs = {}
    for i in client.database_names():
        try:
            org = client[i].ensemble_info.find_one()["species"]
            if i not in dbs.keys() and org not in dbs.values():
                dbs[i] = org
        except Exception:
            pass
    
    dbs_df = pd.DataFrame().from_dict(dbs,'index').sort()
    dbs_df.index.name = "db_name"
    dbs_df.columns = ["organism"]
    
    print "Currently available databases include:\n"
    print "Database state retrieved: %s UTC" %  str(datetime.datetime.utcnow())
    
    dbs_df


    Currently available databases include:
    
    Database state retrieved: 2015-04-29 19:50:17.974488 UTC





<div style="max-height:1000px;max-width:1500px;overflow:auto;">
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>organism</th>
    </tr>
    <tr>
      <th>db_name</th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>eco_db</th>
      <td>             Escherichia_coli_K12</td>
    </tr>
    <tr>
      <th>mtu_db</th>
      <td> Mycobacterium_tuberculosis_H37Rv</td>
    </tr>
  </tbody>
</table>
<p>2 rows × 1 columns</p>
</div>




    
