# Structure of an LD Item Schema

An LD Item Schema is a JSON object containing key value pairs that describe each field.

```
{
   schema keys,
   [
      fields
   ]
}
```

## Schema Keys

<table>
<tr><th>Key</th><th>Required</th><th>Description</th></tr>
<tr><td>category</td><td>Yes</td><td>This acts as a descriptive grouping of items by category. For example, “org” category refers to all item types that make up an org. </td></tr>
<tr><td>type</td><td>Yes</td><td>Type of an item. For example, "User"</td></tr>

</table>

