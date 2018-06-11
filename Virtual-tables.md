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
        of the following: 'date', 'time', 'timestamp', 'blob'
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

## How to enable lazy string conversion

```bash
$ ./monetdb set embedpy_lazy_virt=<true|false> <database_name>
```

## BLOB example

```SQL
CREATE FUNCTION saveblob(n INT)
  RETURNS TABLE (status int)
  LANGUAGE PYTHON
{
  import numpy as np
  import pickle
  ma1 = np.random.randint(100, size=(n,n))
  ma2 = np.random.randint(100, size=(n,n))
  data = np.array([pickle.dumps(ma1), pickle.dumps(ma2)])
  _conn.registerTable({'i': data}, 'matrices', 'sys', options={'i': 'blob'})
  return 0
};

CREATE FUNCTION readblob(b BLOB)
  RETURNS TABLE(print STRING)
  LANGUAGE PYTHON
{
  import pickle
  return [str(pickle.loads(s)) for s in b]
};

SELECT * FROM saveblob(5);
SELECT * FROM matrices;
SELECT * FROM readblob(( SELECT * FROM matrices ));
```

```
+--------+
| status |
+========+
|      0 |
+--------+

+-----------------------------------------------------------------------------------------------------------------------------------+
| i                                                                                                                                 |
+===================================================================================================================================+
| 8003636E756D70792E636F72652E6D756C746961727261790A5F7265636F6E7374727563740A7100636E756D70790A6E6461727261790A71014B0085710243016 |
: 27103877104527105284B014B054B05867106636E756D70790A64747970650A71075802000000693871084B004B0187710952710A284B0358010000003C710B4E :
: 4E4E4AFFFFFFFF4AFFFFFFFF4B0074710C628943C826000000000000003F000000000000006100000000000000560000000000000029000000000000005800000 :
: 00000000035000000000000003E0000000000000051000000000000002C000000000000002100000000000000240000000000000029000000000000002B000000 :
: 0000000028000000000000000B000000000000000300000000000000140000000000000032000000000000000D000000000000003E00000000000000050000000 :
: 0000000500000000000000048000000000000001B00000000000000710D74710E622E                                                             :
| 8003636E756D70792E636F72652E6D756C746961727261790A5F7265636F6E7374727563740A7100636E756D70790A6E6461727261790A71014B0085710243016 |
: 27103877104527105284B014B054B05867106636E756D70790A64747970650A71075802000000693871084B004B0187710952710A284B0358010000003C710B4E :
: 4E4E4AFFFFFFFF4AFFFFFFFF4B0074710C628943C81C0000000000000021000000000000000E00000000000000580000000000000015000000000000003700000 :
: 000000000570000000000000000000000000000001E0000000000000036000000000000002F000000000000002700000000000000020000000000000038000000 :
: 000000001000000000000000000000000000000005000000000000002E00000000000000560000000000000021000000000000003400000000000000630000000 :
: 0000000070000000000000059000000000000000200000000000000710D74710E622E                                                             :
+-----------------------------------------------------------------------------------------------------------------------------------+

+--------------------------------------------------------------------------------------------+
| print                                                                                      |
+============================================================================================+
| [[38 63 97 86 41]                                                                          |
:  [88 53 62 81 44]                                                                          :
:  [33 36 41 43 40]                                                                          :
:  [11  3 20 50 13]                                                                          :
:  [62  5 80 72 27]]                                                                         :
| [[28 33 14 88 21]                                                                          |
:  [55 87  0 30 54]                                                                          :
:  [47 39  2 56 16]                                                                          :
:  [ 0  5 46 86 33]                                                                          :
:  [52 99  7 89  2]]                                                                         :
+--------------------------------------------------------------------------------------------+
```