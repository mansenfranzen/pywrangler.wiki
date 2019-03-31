**Tutorials**
* Applying a wrangler to your data

**How-to guides**
* Efficiently extract interval statistics from time series data

**Explanation**
* Considerations regarding the wrangler API

**Reference**
* API autodoc

**Description**

The pydata ecosystem provides a rich set of tools to tackle most data wrangling tasks with ease (e.g pandas, dask and pyspark). When dealing with data on a daily basis, however, one often encounters **problems which go beyond the common dataframe API usage**. They typically require a combination of multiple transformations and aggregations in order to achieve the desired outcome. For example, extracting intervals with given start and end values from raw time series is a non trivial task which is out of scope for native dataframe functionality. 

**pywrangler** accomplishes such requirements with care while exposing so called *data wranglers*. A data wrangler serves a specific use cases just like the one mentioned above. It takes one ore more input dataframes, applies a  computation which is usually built on top of existing dataframe API, and returns one ore more output dataframes.

**Why should I use pywrangler?**

- you deal with data wrangling problems which are beyond common dataframe API usage
- your daily workload does not allow you to write properly tested and documented code in regard to best practices
- you require different implementations for small data (pandas) and big data (dask and pyspark)

And you want tested, documented and benchmarked solutions? If that's the case, **pywrangler** might be what you're looking for.



**pywrangler** is a collection of *data wranglers* for the pydata ecosystem. When dealing with data on a daily basis, one often encounters problems which go beyond the standard dataframe API usage.    