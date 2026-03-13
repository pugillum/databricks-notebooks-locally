# 🏗️ How this project was setup

This uses uv which can be setup using `uv init`

You need to find a package version that matches your cluster, versions can be found [here](https://pypi.org/project/databricks-connect/#history)

Then add databricks-connect:
```sh
uv add --dev databricks-connect==17.3.6 
```

To run a notebook:
```sh
uv add --dev ipykernel
```


# 🤷 How to use it

1. Ensure the databricks-connect matches the version of your cluster
2. Fill in the profile and cluster ID in the notebook
3. Run things in the notebook

This then runs your local machine as a driver linked to the workers of the cluster.

# 🛑 Limitations

This doesn't have everything that you have in the Databricks environment, so you cannot use:
- dbutils
- the display function

For dbutils if you want to see file info you can better use the databricks CLI

For displaying the output of a query you can use the very simple `.show()` function.
Alternatively you can conver to a pandas dataframe and use `.display()`.
Even better you can use `itables`

```python
%pip install itables

from itables import show
show(df.toPandas())
```

# Taking it further

If you get this setup in a repo in which you are already developing wheels
for Databricks jobs you will be able to import and run that code which
makes for a faster Databricks experience.  Do note that `databricks-connect`
can conflict with `pyspark`.

