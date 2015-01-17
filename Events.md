* __`change( event, data)`__

 triggered when you come out of the Edit mode.
 
 * event
   
   Type: [Event](http://api.jquery.com/Types/#Event)
   
   The original event object.
   
 * data
   
   Type: [Object](http://api.jquery.com/Types/#Object)
   
   The data object associated with this event and contains the following information.
   
   ```javascript
    { 
        items: // all the items in the list (Array of Strings in case of simple type; Array of Objects in case of complex type),
        added: // items inserted in the current edit session (String in case of simple type; ),
        length: size of array
    }
   ```


Remember "event name is the lowercase concatenation of the widget name and type" as documented [here](http://api.jqueryui.com/jQuery.widget/#method-_trigger). So the event name in this case would be __"listviewchange"__ unless you set a different namespace using `$.mobile.ns` option.




