An overview of https://github.com/HoltBosse/form/blob/master/src/Field.php

# Field params

* `type`: The field name defined when the field was [registered](https://github.com/holtbosse/form/wiki/Getting-Started).
* `name`: The name of the field, typically used as the fields html name and the key when submitted. Also used as the key of the field inside of a formobject->fields. Preferable should be `^[a-z]+$`.
* `id`: The html attribute id of the element, defaults to name value if not set (Preferred).
* `save`: A boolean flag used for marking if the field should be saved for any use (in this package specifically json encoding). Defaults to true.
* `label`: Label shown above the field displayed to the user.
* `required`: Boolean, used in validation checks and also the html client side validation. Defaults to false.
* `description`: String, shown under the field to give the user help text.
* `filter`: Validation rules, see https://github.com/holtbosse/form/wiki/Validation for more information.
* `default`: Default value for the field, if you want it to be set to something on load.
* `maxlength`: Used for html client side validation of how long the field is as well as once submitted. Defaults to 99999.
* `minlength`: Used for html client side validation of how long the field is as well as once submitted. Defaults to 0.
* `placeholder`: placeholder text show on the client till a value is inputted/selected.
* `logic`: Rules for conditionally showing a field or now, see https://github.com/holtbosse/form/wiki/Logic for more information.
* `nowrap`: Boolean for if the field should be wrapped in a form with the default html elements. Defaults to false.
* `form`: Allows setting the html form attribute.