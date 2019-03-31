**Tutorials**
* Applying a wrangler to your data

**How-to guides**
* Efficiently extract interval statistics from time series data

**Explanation**
* Considerations regarding the wrangler API

**Reference**
* API autodoc

**Description**

The pydata ecosystem provides rich tools to tackle most wrangling tasks of varying data sizes with ease (including pandas, dask and pyspark). When dealing with data on a daily basis, however, one often encounters **situations which go beyond the common dataframe API usage**. Such problems typically require a combination of multiple transformations and aggregations in order to achieve the desired outcome. For example, extracting intervals with given start and end values from raw time series is a non trivial task which is out of scope for native dataframe functionality. 

**pywrangler** fills this gap by providing well tested and documented *data wranglers*. Each of them fulfills a specific the use case 


**pywrangler** is a collection of *data wranglers* for the pydata ecosystem. When dealing with data on a daily basis, one often encounters problems which go beyond the standard dataframe API usage.    