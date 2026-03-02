# Setup to run notebook against Databricks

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



