In this demo we will show how to set up your first json file, create a form object, and display the form

## Json File

Create a json file `form.json` as follows:

```json
{
	"id": "my_form",
	"fields": [
		{
			"label":"My First Field",
			"name":"firstfield",
			"id":"firstfield",
			"type":"Text",
			"required":true,
			"filter":{
				"StringVal": [],
			}
		}
    ]
}
```

## PHP Snippet

```php
use HoltBosse/Form/Form;

//see https://github.com/holtbosse/form/wiki/Getting-Started
Form::registerField("Text", "HoltBosse\\Form\\Fields\\Input\\Input");

//see https://github.com/holtbosse/form/wiki/Instantiating-Form
$myFirstForm = new Form("/path/to/json/file/form.json");

//show the world our form
$myFirstForm->display();
```

## Run

Now if you visit the php page in your web browser, you should an input field with a name and id of first field. Congrats!