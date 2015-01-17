## __`change(event, data)`__

Triggered when you come out of the Edit mode.
 
* event

  Type: [Event][event]

  The original event object.

* data

  Type: [Object][object]

  The data object associated with this event and contains the following information.

  ```javascript
  { 
    items: // all the items in the list (Array of Strings in case of simple type; Array of Objects in case of complex type),
    added: // items inserted in the current edit session (String in case of simple type; ),
    length: // size of array
  }
  ```

Remember "event name is the lowercase concatenation of the widget name and type" as documented [here][trigger]. So the event name in this case would be __"listviewchange"__ unless you specify a different namespace in `$.mobile.ns`.


[event]: http://api.jquery.com/Types/#Event
[object]: http://api.jquery.com/Types/#Object
[trigger]: http://api.jqueryui.com/jQuery.widget/#method-_trigger