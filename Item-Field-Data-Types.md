| Data type | Underlying Java Type | ObjectiveC Type | SQL Type |
|-----------|----------------------|-----------------|----------|
| int | int | NSNumber wrapping value.intValue | INTEGER |
| decimal | double | NSDecimalNumber | FLOAT |
| boolean |boolean | NSNumber wrapping value.boolValue | BOOLEAN |
| date | java.util.Date | NSDate | TIMESTAMP without timezone |
| string,name,phone,email,url,refnum | String | NSString | citext |
| list | JsonArray | Either NSArray or NSDictionary of values depending on the JSON in the field’s value | Varies, Depending on ListElementType
| dimension | String, requires that “dimensionType” is specified as well. If the dimension is mapped onto a Java or Obj C enum, it must be specified in “dimensionClass” map. | NSString | VARCHAR |
| block | JsonObject, A block of key=value pairs that may be defined by an item schema specified in the “blockType” field on the schema.| | Varies, Depending on Block schema |