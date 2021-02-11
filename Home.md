# gluestick docs

gluestick is still under development. Functions are subject to change behavior, and documentation will be updated accordingly.

This document serves as an initial set of  documentation - it will be improved in the near future. It contains:
* a list of recipes - walkthroughs using gluestick for various purposes, developed by the [hotglue](https://hotglue.xyz) team.
* a list of functions currently supported in gluestick, along with a description and example usage

## Links
* [Source]
* [Wiki]
* [Issues]
* [Slack](https://bit.ly/2KBGGq1) - if you need assistance or have questions, feel free to join the hotglue Slack and talk to our team!

## Recipes
* [Basic Data Cleansing + Transformations](https://github.com/hotgluexyz/recipes/blob/master/src/basic.ipynb)
* [Building an MRR Report from Quickbooks Data](https://github.com/hotgluexyz/recipes/blob/master/src/mrr.ipynb)
* [Standardizing Salesforce Data](https://github.com/hotgluexyz/recipes/blob/master/src/salesforce.ipynb)
* [Standardizing Quickbooks Data](https://github.com/hotgluexyz/recipes/blob/master/src/quickbooks.ipynb)

## Functions
* [read_csv_folder](#read_csv_folder)
* [json_tuple_to_cols](#json_tuple_to_cols)
* [rename](#rename)
* [explode_json_to_rows](#explode_json_to_rows)
* [explode_json_to_cols](#explode_json_to_cols)
* [array_to_dict_reducer](#array_to_dict_reducer)

***

### read_csv_folder

Convenience method to read a set of CSV files in a folder, based on the read_csv(). This method assumes that the files are being pulled in a stream and follow a naming convention with the stream/ entity / table name is the first word in the file name for example; Account-20200811T121507.csv is for an entity called "Account".

```py
read_csv_folder(path, converters={}, index_cols={})
    :param path: the folder directory
    :param converters: a dictionary with an array of converters that are passed to
    read_csv, the key of the dictionary is the name of the entity.
    :param index_cols: a dictionary with an array of
    index_cols, the key of the dictionary is the name of the entity.
    :return: a dict of pandas.DataFrames. the keys of which are the entity names
```

**Examples**

```py
    IN[31]: entity_data = read_csv_folder(CSV_FOLDER_PATH, index_cols={'Invoice': 'DocNumber'},
                        converters={'Invoice': {'Line': ast.literal_eval, 'CustomField': ast.literal_eval,
                                                'Categories': ast.literal_eval}})
    IN[32]: df = entity_data['Account']
```

***

### json_tuple_to_cols

Convert a column with a JSON tuple in it to two column (typically a name, value pair)

```py
json_tuple_to_cols(df, column_name, col_config={'cols': {'key_prop': 'Name', 'value_prop': 'Value'},
                                                    'look_up': {'key_prop': 'name', 'value_prop': 'value'}}):
    :param df: the data frame
    :param column_name: column with the json tuple
    :param col_config: conversion config
    :return: a modified dataframe
```

**Examples**
```py
     IN[51]: qb_lookup_keys = {'key_prop': 'name', 'value_prop': 'value'}
     IN[52]: invoices = json_tuple_to_cols(invoices, 'Line.DiscountLineDetail.DiscountAccountRef',
                              col_config={'cols': {'key_prop': 'Discount Details', 'value_prop': 'Discount %'},
                                          'look_up': qb_lookup_keys})
```

***

### rename

Renames columns in DataFrame using a json format

```py
rename(df, target_columns):
       :param df : dataframe
       :paramtarget_columns: the columns to rename as a dictionary
           .. versionadded:: 1.0.0
       df - a modified data frame
```

**Examples**

```py
       IN[52]: rename(df, )
       Out[52]:
       {'dict1.c': 1,
        'dict1.d': 2,
        'flat1': 1,
        'nested.d': 2,
        'nested.e.c': 1,
        'nested.e.d': 2}
```

***

### explode_json_to_rows

Explodes into multiple rows and expands into columns based on a column that has an array of JSON objects in it.

```py
def explode_json_to_rows(df, column_name, drop=True, **kwargs):
           :param df : the dataframe
           :param column_name: the column that has the JSON in it.
           :param drop: drop the source column in the result. Default is True
               .. versionadded:: 1.0.0
           df - a new data frame with the JSON line expanded into columns and rows
```

**Examples**

```py
           IN[52]: explode_json_to_rows(df, df['Line'] )
           an example of the line would be:
           [{"Id":"1","LineNum":"1","Amount":275,"DetailType":"SalesItemLineDetail","SalesItemLineDetail":{"ItemRef":{"value":"5","name":"Rock Fountain"},"ItemAccountRef":{"value":"79","name":"Sales of Product Income"},"TaxCodeRef":{"value":"TAX","name":null}},"SubTotalLineDetail":null,"DiscountLineDetail":null},{"Id":"2","LineNum":"2","Amount":12.75,"DetailType":"SalesItemLineDetail","SalesItemLineDetail":{"ItemRef":{"value":"11","name":"Pump"},"ItemAccountRef":{"value":"79","name":"Sales of Product Income"},"TaxCodeRef":{"value":"TAX","name":null}},"SubTotalLineDetail":null,"DiscountLineDetail":null},{"Id":"3","LineNum":"3","Amount":47.5,"DetailType":"SalesItemLineDetail","SalesItemLineDetail":{"ItemRef":{"value":"3","name":"Concrete"},"ItemAccountRef":{"value":"48","name":"Landscaping Services:Job Materials:Fountains and Garden Lighting"},"TaxCodeRef":{"value":"TAX","name":null}},"SubTotalLineDetail":null,"DiscountLineDetail":null},{"Id":null,"LineNum":null,"Amount":335.25,"DetailType":"SubTotalLineDetail","SalesItemLineDetail":null,"SubTotalLineDetail":{},"DiscountLineDetail":null}]
           Out[52]:
            Line.Id Line.LineNum  Line.Amount      Line.DetailType
Index
1037            1            1       275.00  SalesItemLineDetail
1037            2            2        12.75  SalesItemLineDetail
1037            3            3        47.50  SalesItemLineDetail
1037         None         None       335.25   SubTotalLineDetail
1036            1            1        50.00  SalesItemLineDetail
```

***

### explode_json_to_cols

Converts a JSON column that has an array value such as `[{"Name": "First", "Value": "John"}, {"Name": "Last", "Value": "Smith"}]` into a dataframe with a column for each value. Note that the new series produced from the JSON will be de-duplicated and inner joined with the index.

```py
def explode_json_to_cols(df, column_name, **kwargs):
               :param df : the dataframe
               :param column_name: the column that has the JSON in it.
               :param reducer: a reducer that will convert the array of JSON into a panda series
                   .. versionadded:: 1.0.0
               :return df - a new data frame with the JSON line expanded into columns and rows
```

**Examples**

```py
               IN[5]: explode_json_to_rows(df, df['ProductRef'] )
               an example of the ProductRef would be:
               {"value": "Hi Tea Chipper","name": "Product"},
               Out[5]:
                Product
    Index
    1037            Hi Tea Chipper
               """
```
***

### array_to_dict_reducer

Convert an array into a dictionary

```py
def array_to_dict_reducer(key_prop, value_prop):
    :param key_prop: property in dictionary for key
    :param value_prop: property in dictionary for value
    :return: a dictionary that has all the accumulated values
```

***

[Source]: https://github.com/hotgluexyz/gluestick
[Wiki]: https://github.com/hotgluexyz/gluestick/wiki
[Issues]: https://github.com/hotgluexyz/gluestick/issues