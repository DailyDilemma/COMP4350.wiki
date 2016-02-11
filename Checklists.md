Completely Adding a New Field
-----------------------------
* Add the field or object to the entity framework code-first object(s)
* Annotate the new field/objects with the field's constraints (ie. Required, Type, MaxLength, etc.)
* Regenerate the database with the new field
* Write unit tests that include the field, update existing unit tests that relate to the field
* Create business logic to control custom behaviors (done in controllers)
* Add the field/object to the WebAPI controllers
* Add the field/object to the MVC controller
* Display the field in the View
* Style the field and verify the validation works
* If the field is editable, write an edit and save method for each.
