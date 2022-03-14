Different systems may have different kind of log info, so a template can be created for each kind of log, having:

* Columns definition.
* Highlighters definition.
* Predefined search parameters.

To open a file, it's require to specify if the file is of JSON or TEXT type.  
When a template is saved, it will be include as another option to open the file.

![image](https://github.com/rafaelfassi/qlogexplorer/raw/master/screenshots/open-with-template.png)

As `QLogExplorer` is template oriented, even when the file is opened as JSON or TEXT, a temporary template is created to handle that file, so `Columns` can be defined, as well as `Highlighters` and `Predefined Filters`.  
Only the template name is required to save a template, so after defining a name, the save option will be enabled.

__WARNING__ If the template is not saved until the file to be closed, all the configurations applied will be lost.

## Columns

Log files used to store the entries in an organized way, and therefore columns can be defined to:

* Searching in only one specific column.
* Hide not interesting columns.
* Reorder the columns positions.

And also to define its data type to:

* Apply range filters.
* Merging files.

When the log is of JSON type, the columns recognition takes place automatically.  
For plain text files, a regular expression can be defined in the template to capture the columns.  
An an example, this regex `^([A-Z]+)\s+([0-9:.\s-]+?)\s+(0x[0-9A-F]+)\s+(.+)$` can be used to capture the columns of the following log:
```
INFO    2022-02-18 15:37:12.137 0xBF32 System initialized
WARNING 2022-02-19 15:37:13.427 0x52CB Not in UTC timezone
ERROR   2022-02-20 15:37:15.753 0xBF32 Payment gateway has returned 3456 code
```
Each captured group of the regex (starting from 1) is considered a column.  
For the example, the columns may be named as (**Level**, **Date Time**, **Thread**, **Message**) as follow:

![image](https://github.com/rafaelfassi/qlogexplorer/raw/master/screenshots/template-columns.png)

As the result:

![image](https://github.com/rafaelfassi/qlogexplorer/raw/master/screenshots/example-columns.png)

The regex could have provided the names of the columns as named groups: `^(?<Level>[A-Z]+)\s+(?<DateTime>[0-9:.\s-]+?)\s+(?<Thread>0x[0-9A-F]+)\s+(?<Message>.+)$`  
By using named groups the name of the columns are initially filled with it, and the maintenance of the template is more easy.

In the previous example the time format follows the ISO format, where the most significant info comes from left to right, and therefore it can be used for merging and range filtering.  
But, if the format of the column **Date Time** were like `18-02-2022 15:37:12.137`, it must to be defined as `Date Time` type having its format as `dd-MM-yyyy hh:mm:ss.z`. See [DateTime formats](https://github.com/rafaelfassi/qlogexplorer/wiki/Date-Time-Format).

In some cases the log entry may have line breaks as follow:
```
ERROR   2022-02-19 15:14:10.437 0xF1D2 DB Error: unique constraint violation at username:
INSERT INTO user (name, username, age)
VALUES ('John Constantine', 'john_constantine', 99)
```

In that case, the first line will match the regex, but the other two lines will not. To fix that, the column **Message** can be defined as the `no matches column`.

![image](https://github.com/rafaelfassi/qlogexplorer/raw/master/screenshots/template-no-match-column.png)

Now the content of all lines that don't match the regex will be placed in the **Message** column.

![image](https://github.com/rafaelfassi/qlogexplorer/raw/master/screenshots/example-no-match-column.png)

## Highlighters

Highlighters can be defined in the template to change the color of rows that contain entries that requires more attention.

![image](https://github.com/rafaelfassi/qlogexplorer/raw/master/screenshots/template-highlighters.png)

## Predefined search parameters

Each kind of log have specific entries that are frequently used to the log analysis, like start, shutdown, errors, warnings, etc...  
The template can have all the interesting entries saved and properly named to speed up the log analysis task.  

![image](https://github.com/rafaelfassi/qlogexplorer/raw/master/screenshots/template-filters.png)

It's a good idea to have the predefined search parameters starting with some prefix character, so by typing the prefix in the search filed, it will list all available predefined parameters. The `@` was used as prefix in the previous example.