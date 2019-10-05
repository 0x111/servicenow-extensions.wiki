## GlideRecordExt [[GlideRecordExt.js](https://github.com/0x111/servicenow-extensions/blob/master/server/GlideRecordExt.js)]

This is an extension to the core/internal GlideRecord class. This is a single Script Include which you can create manually on your instance and use it on your instance freely.

This class introduces a couple of new methods which can ease development of your scripts on the platform and provide a more readable code with stricter background checks for error prone code writing. These are just a few advantages of using the extension instead of the base class.

This extension calls the core GlideRecord class in the background, this provides full compatibility with the platform and you do not need to modify anything on your end. This is simply for you to provide a way to not write that much repetitive code in an ideally optimal manner.

### `getOne(fieldName, sys_id)`
This method simulates the `get()` method. The first parameter can be a `sys_id`, the second parameter is optional. If you would like to, you can provide a `fieldName` and also a `sys_id` to search for a record that matches the conditions. You do not need to use the `run()` method in this case since we use the `GlideRecord.get()` api in the background so the query gets executed.

Example:
```javascript
var gr = new GlideRecordExt("incident");
gr.getOne();
```

***

### `getDBValue(fieldName)`
This is a helper to get the database value of a field. Mostly used internally inside the class.

***

### `getDBDisplayValue(fieldName)`
This is a helper to get the display value of a field. Mostly used internally inside the class.

***

### `where(fieldName, comp, value)`
This method calls `GlideRecord.addQuery()` in the background. This is just for an easier usage, it provides no advancements yet. Right now all 3 parameters are required, this is a difference between the original `GlideRecord.addQuery()` at the moment.

Example:

```javascript
var gr = new GlideRecordExt("incident");
gr.where("active", "!=", true);
gr.run();
```

***

### `equal(fieldName, value)`
This method calls `GlideRecord.addQuery()` in the background. This automatically assumes that the `fieldName` should equal the `value`. It is something like you would call `GlideRecord.addQuery("active", "=", true);` just shorter and more readable.

Example:

```javascript
var gr = new GlideRecordExt("incident");
gr.equal("active", true);
gr.run();
```

***

### `run()`
This calls the `GlideRecord.query()` in the background. This is just simply "renaming" it, I think run symbolizes better that a query should be run against the database than the original `query`. You've seen examples of this in the previous ones, please refer to one of them on how to use this.

***

### `getJSONObject(fields)`
This method returns a json object from the fields provided in the parameter. The method will check internally if the specific fields have a distinct database value and a display value (e.g. if they are a reference field for example) then this will be also provided in a form of an object at your disposal.

Example:
```javascript
var res = {};
var gr = new GlideRecordExt("incident");
gr.equal("active", true);
gr.run();
while(gr.next()) {
    res = gr.getJSONObject(["name", "number", "short_description"]);
    // res will now hold a json object of the fields passed in the parameter
}
```