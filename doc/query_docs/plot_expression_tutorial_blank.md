

    # PLOT GENE EXPRESSION
    # prelims
    import query.egrin2_query as e2q
    import query.egrin2_plot as e2p
    import pymongo
    import plotly.plotly as py
    
    client = pymongo.MongoClient('baligadev')
    db = client['mtu_db']


    corem = 1 #CHANGE ME!!
    
    # find genes
    genes = e2q.find_corem_info(db, x=corem, x_type="corem_id", y_type="rows")
    
    # find conditions
    conditions = e2q.find_corem_info(db, x=corem, x_type="corem_id", y_type="conds")
    
    # get expression
    gene_expression = e2q.find_gene_expression(db, rows=genes.rows.tolist(), cols=conditions.conds.tolist())


    # plot
    plot = e2p.plotExpression(gene_expression, plot_type="line", ipynb=True, sort=False)
    py.iplot(plot)


    ---------------------------------------------------------------------------

    PlotlyLocalCredentialsError               Traceback (most recent call last)

    <ipython-input-6-9ee6fddff9b5> in <module>()
          1 # plot
          2 plot = e2p.plotExpression(gene_expression, plot_type="line", ipynb=True, sort=False)
    ----> 3 py.iplot(plot)
    

    /usr/local/lib/python2.7/dist-packages/plotly/plotly/plotly.pyc in iplot(figure_or_data, **plot_options)
        132     if 'auto_open' not in plot_options:
        133         plot_options['auto_open'] = False
    --> 134     res = plot(figure_or_data, **plot_options)
        135     urlsplit = res.split('/')
        136     username, plot_id = urlsplit[-2][1:], urlsplit[-1]  # TODO: HACKY!


    /usr/local/lib/python2.7/dist-packages/plotly/plotly/plotly.pyc in plot(figure_or_data, validate, **plot_options)
        184                 pass
        185     plot_options = _plot_option_logic(plot_options)
    --> 186     res = _send_to_plotly(figure, **plot_options)
        187     if res['error'] == '':
        188         if plot_options['auto_open']:


    /usr/local/lib/python2.7/dist-packages/plotly/plotly/plotly.pyc in _send_to_plotly(figure, **plot_options)
       1229                       cls=utils.PlotlyJSONEncoder)
       1230     credentials = get_credentials()
    -> 1231     validate_credentials(credentials)
       1232     username = credentials['username']
       1233     api_key = credentials['api_key']


    /usr/local/lib/python2.7/dist-packages/plotly/plotly/plotly.pyc in validate_credentials(credentials)
       1218     api_key = credentials.get('api_key')
       1219     if not username or not api_key:
    -> 1220         raise exceptions.PlotlyLocalCredentialsError()
       1221 
       1222 


    PlotlyLocalCredentialsError: 
    Couldn't find a 'username', 'api-key' pair for you on your local machine. To sign in temporarily (until you stop running Python), run:
    >>> import plotly.plotly as py
    >>> py.sign_in('username', 'api_key')
    
    Even better, save your credentials permanently using the 'tools' module:
    >>> import plotly.tools as tls
    >>> tls.set_credentials_file(username='username', api_key='api-key')
    
    For more help, see https://plot.ly/python.




    
