```
def _check_column_length(label, iterable, cols):
    """Helper function to raise error if provide `length` does
    not match length of given iterable.
    
    Parameters
    ----------
    label: str
        Label information that will be included in the error message.
    iterable: list
        The iterable to be checked.
    cols: int
        The actual check value.
        
    Returns
    -------
    None but raises error if check fails.
    
    """
    
    msg = "`{}` needs to have the same length as the number of columns. {} are given but {} are required."
    length = len(iterable)
    
    if length != cols:
        raise ValueError(msg.format(label, length, cols))

def _get_table_column_widths(df, widths):
    """Helper function to get table widths.
    
    Parameters
    ----------
    df: pd.DataFrame
        Represents the data to be printed.
    widths: int, list, dict, None
        An integer defines identical width for all columns.
        A list provides widths of all columns. Length has to map the number of columns.
        A dictionary provides individual widths for specified columns. Keys have to map column names.
        If a width is not provided, it will be infered from longest element.
    
    Returns
    -------
    widths: list
        Iterable with column widths.

    """
    rows, cols = df.shape
    
    lengths = df.T.reset_index().applymap(len)
    infered_widths = lengths.max(axis=1).tolist()
    
    if widths is None:
        widths = infered_widths
        
    elif isinstance(widths, int):
        widths = [widths] * cols
        
    elif isinstance(widths, list):
        _check_column_length("widths", widths, cols)
        
    elif isinstance(widths, dict):
        widths = [widths.get(col, infered_widths[idx]) 
                  for idx, col in enumerate(df.columns)]
    
    else:
        raise ValueError("Widths need to of type int, list or dict.")
        
    return widths


def _get_table_column_attribute(attribute, default, label, cols):
    """Helper function to get table string attributes like 
    alignment or format.
    
    Parameters
    ----------
    attribute: str, list, dict
        A string defines identical attribute for all columns.
        A list provides attribute of all columns. Length has to map the number of columns.
        A dictionary provides individual attributes for specified columns. Keys have to map column names.
    default: str
        The default value of the attribute.
    label: str
        The name of the attribute.
    cols: int
        The number of columns
        
    Returns
    -------
    attribute: list
        Iterable with column attributes.
        
    """
    
    if isinstance(attribute, str):
        attribute = [attribute] * cols
    elif isinstance(attribute, list):
        _check_column_length(label, attribute, cols)
    elif isinstance(attribute, dict):
        default = ["^"] * cols
        attribute = [attribute.get(col, default[idx]) 
                     for idx, col in enumerate(df.columns)]
    else:
        raise ValueError("`{}` need to of type str, list or dict.".format(label))
        
    return attribute


def table(df, widths=None, align_header="^", align_body="<", fmt_header="", fmt_body=""):
    """Creates table print representation with specified widths, alignments and formats.
    Column index represents header. Row index represents index.
    
    Multilevel indices are not supported.
    
    Parameters
    ----------
    df: pd.DataFrame
        Table content.
    widths: int, list, dict
        An integer defines identical width for all columns.
        A list provides widths of all columns. Length has to map the number of columns.
        A dictionary provides individual widths for specified columns. Keys have to map column names.
        If a width is not provided, it will be infered from longest element.
    align_header: str, list, dict
        A string defines identical alignment for all columns.
        A list provides alignment of all columns. Length has to map the number of columns.
        A dictionary provides individual alignment for specified columns. Keys have to map column names.
        If an alignment is not provided, it defaults to '^' (center).
    align_body: str, list, dict
        A string defines identical alignment for all columns.
        A list provides alignment of all columns. Length has to map the number of columns.
        A dictionary provides individual alignment for specified columns. Keys have to map column names.
        If an alignment is not provided, it defaults to '<' (left).
    fmt_header: str, list, dict
        A string defines identical format for all headers.
        A list provides format for all headers. Length has to map the number of columns.
        A dictionary provides individual format for specified headers. Keys have to map column names.
    fmt_body: str, list, dict
        A string defines identical format for all columns.
        A list provides format of all columns. Length has to map the number of columns.
        A dictionary provides individual format for specified columns. Keys have to map column names.
        
    """
    
    tpl = " {:{}{}{}} "
    rows, cols = df.shape
    
    widths = _get_table_column_widths(df, widths)
    align_header = _get_table_column_attribute(align_header, "^", "align_header", cols)
    align_body = _get_table_column_attribute(align_body, "<", "align_body", cols)
    fmt_header = _get_table_column_attribute(fmt_header, "", "fmt_header", cols)
    fmt_body = _get_table_column_attribute(fmt_body, "", "fmt_body", cols)
        
    line = "+".join(["-"*(width+2) for width in widths])
    line = "+" + line + "+"
    
    def templater(align, fmt):
        def join(values):
            kwargs = zip(values, align, widths, fmt)
            cells = [tpl.format(*kwarg) for kwarg in kwargs]
            row = "|".join(cells)
            return "|" + row + "|"
        return join
    
    tpl_header = templater(align_header, fmt_header)
    tpl_body = templater(align_body, fmt_body)
    
    header = tpl_header(df.columns)
    body = [tpl_body(values) for _, values in df.iterrows()]
    
    complete = [line, header, line] + body + [line]
    
    print(*complete, sep="\n")
```