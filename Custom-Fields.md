Custom Fields should extend `HoltBosse\Form\Field`.

a list of methods that can be overriden can be found in https://github.com/HoltBosse/form/blob/master/src/Field.php

## loadFromConfig

This method should be overriden for setting data to any properties you add. Please call `parent::loadFromConfig($config)` at the top of your overriden method so that the default properties are handled.

## display

This method is where you should render the field using properties from the object.

## validate

If you want to add some validation forced on every submit outside of filters