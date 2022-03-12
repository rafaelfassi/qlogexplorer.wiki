`QLogExplorer` supports JSON format as follow:
```json
{"LogLevel":"INFO","DateTime":"28-12-2021 18:03:54.00274","LogMessage":"System initialized"}
{"LogLevel":"WARNING","DateTime":"28-12-2021 18:03:54.00301","LogMessage":"Not in UTC"}
{"LogLevel":"ERROR","DateTime":"28-12-2021 18:03:56.00885","LogMessage":"Exception caught"}
```
Please, notice that each log entry must be a JSON object having only attributes of the following types:

* String
* Signed integer
* Unsigned integer
* Floating point
* Boolean

__WARNING__ The columns recognition looks only at the first entry of the file, so if the first entry doesn't have all the fields, the missing fields must be added manually in the template.