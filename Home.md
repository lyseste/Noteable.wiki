## Pages
* <a href="https://github.com/lyseste/Noteable/wiki/Version-History">Version History</a>

## Using template fields
Templates fields allows the user to automatically fetch data from other fields and input into a template using variables.

Start by using `$(FieldName)` to fetch the data in the field named FieldName. If multiple fields have the same name, the template will only fetch the value from the first field.

### Fetch field from another tab
If you want to specify which tab you want to fetch the value from, in cases where you have multiple fields with the same name in different tabs, you can use `$(TabName.FieldName)` to get the value from field FieldName in tab TabName.

### Using parameters to format values
You can format the input values using parameters. Currently the supported parameters are `csv`, `lines`, line numbers, `join:`, and `split:`.

* Use `$(FieldName|1)` to fetch only the first line of a note field. You can replace 1 with any number to get the value from that line.

* Use `$(FieldName|csv)` to join each line in a note field into a string of comma separated values.

* Use `$(FieldName|lines)` to convert a comma separated string into a list.

  * `csv` and `lines` are essentially deprecated with the addition of `join:` and `split:`, but can still be used for simplicity.

* Use `$(FieldName|join:)` to set a custom delimiter to join values from a list, into a string. Anything after `join:` will be used as a delimiter, so `join:,` will separate each listed value with comma, just like `csv`.

* Use `$(FieldName|split:)` to set a custom delimiter to split values from a string, into a list. Anything after `split:` will be used as a delimiter, so `split:,` will replace every comma in a string with a line break, just like `lines`.