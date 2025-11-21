The logic property of a field determines how the form class handles conditionally showing (and requiring) a field dependant on other fields.

## Sample

Starting off with a sample to give context for futher down.

```json
"logic":[
    [
        {
            "field": "fieldname",
            "test": "==",
            "value": "fieldvalue"
        }
    ]
]
```

## AND/OR

AND and OR logic conditions are handled based on where the logic test object is placed.

### AND

Multiple AND logic tests should be placed in the inner most array as so:

```json
"logic":[
    [
        {
            "field": "fieldname",
            "test": "==",
            "value": "fieldvalue"
        },
        {
            "field": "fieldname",
            "test": "==",
            "value": "fieldvalue"
        }
    ]
]
```

### OR

Multiple OR logic tests should be placed in the outer most array as so:

```json
"logic":[
    [
        {
            "field": "fieldname",
            "test": "==",
            "value": "fieldvalue"
        }
    ],
    [
        {
            "field": "fieldname",
            "test": "==",
            "value": "fieldvalue"
        }
    ]
]
```

## Logic tests

logic tests are comprised of an object with three properties:

* `field`: The Field the logic test is targeting. For Example the logic inside of a pdf file picker would have a value of `typeselector` as the field name of another field in the form to check its value to be shown or not.
* `test`: A logical operator, the following are supported: `==`, `===`, `!=`, `!==`, `>`, `>=`, `<`:, `<=`. Please see the [MDN docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_operators#comparison_operators) for more details.
* `value`: What the fieldnames value should be in order to trigger.

```json
{
    "field": "fieldname",
    "test": "==",
    "value": "fieldvalue"
}
```