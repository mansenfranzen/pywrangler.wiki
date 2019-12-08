```
def _preprocess_datetime(values):
    """Convert timestamp strings to datetime objects.

    """
    
    values = [dateutil.parser.parse(x) if isinstance(x, str) else x
              for x in values]
    
    return values

def _preprocess_float(values):
    """Ensure numeric values are casted to float.
    
    """
    
    values = [float(x) for x in values
              if not isinstance(x, NullValue)]
    
    return values

Null = object()

class ConverterPandas:
    """Resembles pandas conversion methods as composite Column. 
    Takes care of pandas specifics like NULL values as np.NaN.
    
    """
    
    def __init__(self, parent):
        self.parent = parent
        self.requires_nan = parent.has_nan or parent.has_null
        
    @property
    def sanitized(self):
        """Replaces any Null values with np.NaN to conform pandas
        missing value convention.
        
        """
        
        return [np.NaN if x is Null else x
                for x in self.parent.values]
        
    def __call__(self):
        return getattr(self, "_convert_" + self.parent.dtype)()
        
    def _convert_bool(self):
        if self.requires_nan:
            dtype = "float"
        else:
            dytpe = "bool"
            
        return pd.Series(self.sanitized, dtype=dtype)
    
    def _convert_int(self):
        """Since pandas 0.24.0 exists `arrays.IntegerArray` which could be used 
        as an nullable interger dtype. However, this is still experimental (0.25.3) and
        hence is not used yet.
        
        """
        
        if self.requires_nan:
            dtype = "float"
        else:
            dytpe = "int"
            
        return pd.Series(self.sanitized, dtype=dtype)
    
    def _convert_float(self):
        return pd.Series(self.sanitized, dtype="float")
    
    def _convert_string(self):
        return pd.Series(self.sanitized, dtype="object")
    
    def _convert_datetime(self):
        return pd.to_datetime(self.sanitized)
        
        

class ColumnData:
    
    def __init__(self, name, dtype, values):
        self.name = name
        self.dtype = dtype
        self.values = values
        
        self.has_null = any([x is np.NaN for x in values])
        self.has_nan = any([x is np.NaN for x in values])
        
        self.to_pandas = ConverterPandas(self)

c = ColumnData(name="dummy", dtype="datetime", values=["2019-01-01", Null, np.NaN])

c.to_pandas()
```