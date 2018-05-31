## Virtual tables Python API

```python
_conn.registerTable(data, tname, sname, cols=[], options={})
    """
    Registers a virtual table

    Parameters
    ----------
    data : dictionary
        Table data, keys are column names (str) and values NumPy arrays
        All arrays must be single dimensional, have the same number of elements
        and contain numerical values or strings or string objects
    tname : str
        Name to use to register the table (the name must not be already in use in
        the database)
    sname : str
        Name of the schema in which the table will be registered (the schema must
        be already existing)
    cols : list (optional, default is [])
        list of columns to register, allows registering only a subset of the arrays
        in the data dictionary, and allows specifying the columns order,
        values must be strings and must also appear as keys in data
    options : dictionary (optional, default is {})
        additional options to give, keys must be column names (str) and values one
        of the following: 'date', 'time', 'timestamp'
    """

_conn.persistTable(tname, sname, reload=False)
    """
    Persists a virtual table into a basetable

    After a call to this method, the persisted table should not be updated before
    a database restart has occured, unless reload was set to True

    Parameters
    ----------
    tname : str
        Name of the table to persist
    sname : str
        Name of the schema in which the table is registered
    reload : boolean (optional, default is False)
        If True, the persisted data is reloaded from the disk, allowing immediate
        update
    """

_conn.persistColumn(tname, sname, cname, reload=False)
    """
    Persists a single column of a virtual table

    After a call to this method, the persisted column should not be updated before
    a database restart has occured, unless reload was set to True

    Parameters
    ----------
    tname : str
        Name of the table
    sname : str
        Name of the schema in which the table is registered
    cname : str
        Name of the column to persist
    reload : boolean (optional, default is False)
        If True, the persisted data is reloaded from the disk, allowing immediate
        update
    """
```

## How to enable lazy string conversion (Experimental feature)

```bash
$ ./monetdb set embedpy_lazy_virt=<true|false> <database_name>
```