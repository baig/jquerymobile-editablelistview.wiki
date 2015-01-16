# Editable Listview specific data attributes

## **`data-editable`**

Type: Boolean
Default: `false`

Required on the `ul` tag along with `data-role="listview"` for the list to be initialized as an [Editable Listview](http://baig.github.io/jquerymobile-editablelistview/).

## **`data-editable-type`**

Type: String
Default: `"simple"`
Possible values: `"simple"` | `"complex"`

Indicates the type of the editable listview.

* Simple Editable Listview has only one value per list item.

* Complex Editable Listview can have multiple values per list item and user is required to provide a custom form for entry of new list items.

## **`data-editable-form`**

Type: String

ID of the form to be used for the complex type. This value is required if `data-editable-type` is `complex`.
    
## **`data-title`**:

Type: String
Default: `"View list items"`

Title of the list when the list has at least one item to show.
    
5. **`data-empty-title`**: Title of the list when the lis tis empty. Default value is `No items to view`.
    
6. **`data-add-label`**: Label of the button when the list is empty. Default value is `Add`.
    
7. **`data-add-icon`**: Icon of the button when the list is empty. See [this](http://api.jquerymobile.com/icons/) page for the list of available icons. Default value is `plus`.
    
8. **`data-edit-label`**: Label of the Edit button. Default value is `Edit`.
    
9. **`data-edit-icon`**: Icon of the button when the list is not empty. See [this](http://api.jquerymobile.com/icons/) page for the list of available icons. Default value is `edit`.

10. **`data-done-label`**: Label of the button when the list is in edit mode. Default value is `Done`.
    
11. **`data-done-icon`**: Icon of the button when the list is in **edit** mode empty. See [this](http://api.jquerymobile.com/icons/) page for the list of available icons. Default value is `check`.
    
12. **`data-collapsed`**: A boolean value indicating whether the list will be collapsed or not when initialized. Default is "true"
    
13. **`data-collapsed-icon`**: Icon next to list title when the list is collapsed. See [this](http://api.jquerymobile.com/icons/) page for the list of available icons. Default value is `carat-r`.
    
14. **`data-expanded-icon`**: Icon next to list title when the list is expanded. See [this](http://api.jquerymobile.com/icons/) page for the list of available icons. Default value is `carat-d`.
    
15. **`data-enhanced`**: A boolean value indicating whether the DOM has already been enhanced or not. If so, then all the required DOM structure along with relevant CSS classes and corresponding data attributes must be present. Default value is `false`.

16. **`data-item-name`**: The name of the variable to hold the value of input fields of the linked form.

17. **`data-item-icon`**: A boolean value indicating whether to show default `carat-r` icon for list items. Default value is `false`.

18. **`data-item-template`**: HTML string to be used to render list item. Use `%%` as a placeholder for the value.

19. **`data-add-button`**: Indicates the button to insert the new list items in complex type.

20. **`data-clear-button`**: Indicates the button to clear input fields in the form in complex type.