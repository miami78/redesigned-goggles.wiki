# MVC Pattern
MVC Pattern stands for **Model-View-Controller Pattern**. This pattern is used to separate application's concerns.

* Model - Model represents an object carrying data. It can also have logic to update controller if its data changes.
* View - View represents the visualization of the data that model contains.
* Controller - Controller acts on both model and view. It controls the data flow into model object and updates the view whenever data changes. It keeps view and model separate.
  
_Overview of the MVC pattern_

![mvc](https://user-images.githubusercontent.com/25851637/91860613-8d58f400-ec74-11ea-9b17-c9998b4c7dff.jpg)


# View

The **view.js** component is what renders the view to the user and captures events and changes in the UI, triggering functions in the controller.js component.

-----

##### `View(template)`
A constructor that creates references to all areas of the HTML view, and attaches the HTML from template.js for DOM rendering.

`Parameters`

**template** (any)

----------

##### `View.render(viewCmd, parameter)`
This function defines the viewCommands object, which contains methods to update the view as needed. These methods are what are passed in as viewCmd, which is then passed to viewCommands[viewCmd] as the index, as shown below. 

`Parameters`

**viewCmd** (string) is used as a key to access the different render functions e.g. "removeItem"

**parameter** (any) provides data for the function e.g. an elementId(number) for the "removeItem" function

### Example
```render("showEntries", {id: 54321, completed: true, title: "Shower"});//parameter(object)```

```render("removeItem", 54321); //parameter(number) - id of element to be removed```

```render("updateElementCount", 5); //parameter(number) - number of active items```

```render("clearCompletedButton", {completed: 3, visible: true}); //parameter(object)```

```render("contentBlockVisibility", {visible: true}); //parameter(object)```

```render("toggleAll", {checked: false}); //parameter(object)```

```render("setFilter", "active"); //parameter(string) - "active", "completed" or ""```

```render("clearNewTodo"); //parameter(undefined) - no parameter required```

```render("elementComplete", {id: 54321, completed: true}); //parameter(object)```

```render("editItem", {id: 54321, title: "wash-uq"}); //parameter(object)```

```render("editItemDone", {id: 54321, title: "wash-up"}); //parameter(object)```

-----

	
##### `showEntries()`
Runs every time the list view needs to change the to-do items showing. Updates the items in visible list.

------

##### `removeItem()`
Runs every time a to-do item needs to be removed from the list. Removes the item from the view.

----
##### `updateElementCount()`
Runs every time a change is made to the list items, and updates the active count in the bottom of the UI.

-----

##### `clearCompletedButton()`
Runs each time a change on the total number of completed occurs. Determines whether the clear completed button will display or not.

------

##### `contentBlockVisibility()`
Runs each time a change occurs with the list items. Determines if the list block will display or not. Returns true until there are no to-do items to show.

------

##### `toggleAll()`
When the toggle all button is clicked, toggles the checkbox (hidden) for toggle all, which in turn triggers the Controller.


------

##### `setFilter()`
Runs whenever the view status changes, to determine which to-do items match the current status, and will display those items.

-----

##### `clearNewTodo()`
Will remove the text from the input field after a new to-do has been entered.

------

##### `elementComplete()`
Updates the checkbox and text of to-do to match the status of the item.

------

##### `editItem()`
Changes the to-do item clicked on, to become editable with focus on it and makes it editable.

-----
##### `editItemDone()`
Returns the state of the list item being edited, to a non-editable state.

--------

# Controller
The **controller.js** component is what communicates between the view and model. It will trigger methods in both *view.js* and *model.js* as needed, to keep the view and database up to date with user input and requests.

--------

##### `Controller(model, view)`
A constructor that creates a controller to communicate between the model and view components passed in by reference.

`Parameters`

**model** (object) The model instance

**view** (object) The view instance

---------

##### `Controller.setView(locationHash, null)`
Initializes the view on load, and set the route upon view change, passed in as locationHash. Then triggers Controller._updateFilterState. Options to pass in are all, active and complete. 

`Parameters`

**locationHash** (any)

**null** (string) '' | 'active' | 'completed'

----------

##### `Controller.showAll()`
Triggers Model.read() on the database of to-do items to be read, with no query parameter. Resulting in returning the entire database. Also passes the callback function view.render() which runs the viewCommand “showEntries” with the returned data .

------

##### `Controller.showActive()`
Triggers Model.read() on the database of to-do items to be read, with the query parameter of {completed: false}. Resulting in returning the active to-do objects. Also passes the callback function view.render() which runs the viewCommand “showEntries” with the returned data.

---------

##### `Controller.showCompleted()`
Triggers Model.read() on the database of to-do items to be read, with the query parameter of {completed: true}. Resulting in returning the completed to-do objects. Also passes the callback function view.render() which runs the viewCommand “showEntries” with the returned data.

--------

##### `Controller.addItem(title)`
Triggers Model.create() passing the trimmed value of the input field as the title of the new to-do item. It then clears the input field, and re-filters the database so that the new to-do item is included in the list view, if applicable.

-------

##### `Controller.editItem(id)`
Triggers Model.read() passing the ID of the to-do object to be edited, and View.render(‘editItem’) as a callback function. Will record any changes to an exiting to-do item in both the model and update the view to match.

`Parameters`

**title** (any)

-------

##### `Controller.editItemSave(id, title)`
Trims any white space from the beginning or end of the title after editing is complete. If there are any characters in edited title, triggers Model.update() passing the ID of the to-do object to be edited, and new title. Also triggers View.render(‘editItemDone’) as a callback function to update the view to match the updated model.

-------
	
##### `Controller.editItemCancel(id)`
Triggers Model.read() to return the original value of the to-do title, then triggers View.render(‘editItemDone’) to reset the view of the to-do to match the original value.

------

##### `Controller.removeItem(id)`
Finds the to-do item matching the ID passed, and triggers Model.remove() and View.render(‘removeItem’) to remove it from the database and view.

`Parameters`

**id** (number) The ID of the item to remove from the DOM and storage

--------

##### `Controller.toggleComplete(id, completed, silent, checkbox)`
For each ID passed in, triggers Model.update() to update the completed status of the item to match the completed status passed in. Then triggers the View.render(‘elementComplete’) to match view to database.

`Parameters`

**id** (number) The ID of the element to complete or incomplete

**completed** (any)

**silent** ((boolean | undefined)) Prevent re-filtering the todo items

**checkbox** (object) The checkbox to check the state of complete or not

-------

##### `Controller.toggleAll(completed)`
Triggers Model.read() passing in a completed status opposite to the current completed state, and a callback function of .forEach() to apply the new status to each to-do item in the database.

`Parameters`

**completed** (any)

----------

##### `_updateCount()`
Updates the pieces of the page which change depending on the remaining number of todos.

----------

##### `_filter(force)`
Re-filters the todo items, based on the active route.

**_filter**(force: (boolean | undefined))

`Parameters`

**force** ((boolean | undefined)) forces a re-painting of todo items.

---------

##### `_updateFilterState(currentPage)`
Simply updates the filter nav's selected states

**_updateFilterState**(currentPage: any)

`Parameters`

**currentPage** (any)

-------

# Model
The **model.js** component is what accesses and updates the local database via the *store.js* component.

------

##### `Model(storage)`
Constructor to create a Model instance, hooking up to the database passed. Triggers Store() in store.js component.

`Parameters`

**storage** (object) A reference to the client side storage class

----------

##### `Model.create(title, callback)`
Creates a new to-do item and writes it to the database by triggering Store.save() in store.js component.

`Parameters`

**title** (string?) The title of the task

**callback** (function?) The callback to fire after the model is created

---------

##### `Model.read(query, callback)`
Finds and returns an object(s) from the database, and performs the callback function passed, if any is passed. Done by triggering Store.find() in store.js component.

`Parameters`

**query** ((string | number | object)?) A query to match models against

**callback** (function?) The callback to fire after the model is found

### Example

```model.read(1, func); // Will find the model with an ID of 1```

```model.read('1'); // Same as above```

//Below will find a model with foo equalling bar and hello equalling world.
```model.read({ foo: 'bar', hello: 'world' });```

------

##### `Model.update(id, data, callback)`
Updates an existing to-do in the database, by passing an ID and triggering Store.save() in the store.js component.

`Parameters`

**id** (number) The id of the model to update

**data** (object) The properties to update and their new value

**callback** (function) The callback to fire when the update is complete.

---------

##### `Model.remove(id, callback)`
Finds an existing to-do object by the passed ID, and removes it from the database by triggering Store.remove() in the store.js component.

`Parameters`

**id** (number) The ID of the model to remove

**callback** (function) The callback to fire when the removal is complete.

---------

##### `Model.getCount(callback)`
Returns a count of completed, active and all to-do items in the database. This is done by triggering Store.findAll() in the store.js component.

-----

##### `removeAll(callback)`

## WARNING: Will remove ALL data from storage.

**removeAll**(callback: function)

`Parameters`

**callback** (function) The callback to fire when the storage is wiped.

----------

#### ` getCount(callback)`
Returns a count of all todos

**getCount**(callback: any)

`Parameters`

**callback** (any)

----------

# Store
Todo App uses *local storage* as it’s default database. However, it is also possible to access a remote database through AJAX calls. Access to either of these is through the **store.js** component. All data written to local storage from store.js is converted to a string prior saving. All data passed forward from the database is parsed back into an object.

-------

##### `Store(name, callback)`
Creates a new local storage database matching the name passed, if no local storage database already exists. If a callback function is passed, it should be an AJAX call to a remote database to use in the app.

`Parameters`

**name** (string) The name of our DB we want to use

**callback** (function) Our fake DB uses callbacks because in real life you probably would be making AJAX calls

--------

##### `Store.find(query, callback)`
Find results via query passed. This could be all completed to-dos, active to-dos, or an individual to-do via ID. The callback passed is a function that determines what is done with the objects found. 

`Parameters`

**query** (object) The query to match against (i.e. {foo: 'bar'})

**callback** (function) The callback to fire when the query has completed running

### Example
```db.find({foo: 'bar', hello: 'world'}, function (data) {```

 // data will return any items that have foo: bar and

 // hello: world in their properties

```});```

-------
	
##### `Store.findAll(callback)`
Returns all objects in the database and preforms the callback function passed in on them. 

`Parameters`

**callback** (function) The callback to fire upon retrieving data

----------

##### `Store.save(updateData, callback, id)`
Will create a new to-do object and save to the database, via object passed in as updateData. Alternatively, if an ID is passed in it will update the matched existing object with the updateData passed in.

`Parameters`

**updateData** (object) The data to save back into the DB

**callback** (function) The callback to fire after saving

**id** (number) An optional param to enter an ID of an item to update

---------

##### `Store.remove(id, callback)`
Remove the to-do item that matches ID passed in. Fires for individual removal as well as when using “clear Completed”.

`Parameters`

**id** (number) The ID of the item you want to remove

**callback** (function) The callback to fire after saving

---------
##### ` drop(callback)`

Will drop all storage and start fresh

**drop**(callback: function)

`Parameters`

**callback** (function) The callback to fire after dropping the data

--------

# Template	
In **template.js** the basic HTML structure is laid out for individual to-do items, the to-do list, the active items counter, and the clear completed button.

--------

##### `Template()`
Template() is a constructor that outlines the HTML for each individual to-do item. Each to-do is a list an `<li>` that has placeholders for the items unique ID, completed/active status and title.

--------

##### `Template.show(data)`
The to-do items are generated from the template here, with a for loop which runs over each to-do object in the database passed in. As each to-do is created from the template, replacing the placeholder values with its own values.

`Parameters`

**data** (object) The object containing keys you want to find in the template to replace.

`Returns`

**string**: HTML String of an element

### Example
`view.show({
id: 1,
title: "Hello World",
completed: 0,
});`

--------
##### `Template.itemCounter(activeTodos)`
This is the method that creates the counter at the bottom of the app, which displays the number of active items in the list. In addition, if the activeTodos passed in equal 1 then no “s” is applied to the string. Otherwise an “s” is applied to pluralize the string.

`Parameters`

**activeTodos** (number) The number of active todos.

#### Returns
**string**: String containing the count

---------

##### `Template.clearCompletedButton(completedTodos)`
This method determines if the “clear completed” button is generated or not. If there are any completed to-da items in the passed in completedTodos, then the button is generated. Else, an empty string is returned resulting in no button.

`Parameters`

**completedTodos** ([type]) The number of completed todos.

#### Returns
**string**: String containing the count

