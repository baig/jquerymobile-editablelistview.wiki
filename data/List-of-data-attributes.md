<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Attributes you *should* specify](#attributes-you-should-specify)
  - [**`data-editable`**](#data-editable)
  - [**`data-editable-type`**](#data-editable-type)
  - [**`data-item-name`**](#data-item-name)
  - [**`data-editable-form`**](#data-editable-form)
  - [**`data-title`**](#data-title)
  - [**`data-empty-title`**](#data-empty-title)
  - [**`data-add-label`**](#data-add-label)
  - [**`data-add-icon`**](#data-add-icon)
  - [**`data-edit-label`**](#data-edit-label)
  - [**`data-edit-icon`**](#data-edit-icon)
  - [**`data-done-label`**](#data-done-label)
  - [**`data-done-icon`**](#data-done-icon)
- [Attributes you *can* specify](#attributes-you-can-specify)
  - [**`data-item-icon`**](#data-item-icon)
  - [**`data-collapsed`**](#data-collapsed)
  - [**`data-collapsed-icon`**](#data-collapsed-icon)
  - [**`data-expanded-icon`**](#data-expanded-icon)
  - [**`data-enhanced`**](#data-enhanced)
- [Attributes only for *complex* type](#attributes-only-for-complex-type)
  - [**`data-item-template`**](#data-item-template)
    - [%%](#%%)
  - [**`data-add-button`**](#data-add-button)
  - [**`data-clear-button`**](#data-clear-button)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Attributes you *should* specify

## **`data-editable`**

**Type:** [Boolean][bool]

**Default:** `false`

Required on the `ul` tag along with `data-role="listview"` for the list to be initialized as an [Editable Listview](http://baig.github.io/jquerymobile-editablelistview/).

## **`data-editable-type`**

**Type:** [String][str]

**Default:** `"simple"`

**Possible values:** `"simple"` | `"complex"`

Indicates the type of the editable listview.

* Simple Editable Listview has only one value per list item.

* Complex Editable Listview can have multiple values per list item and user is required to provide a custom form for entry of new list items.

## **`data-item-name`**

**Type:** [String][str]

**Default:** `""`

The name of the variable to hold the value of input fields of the linked form.

## **`data-editable-form`**

**Type:** [String][str]

**Default:** `""`

ID of the form to be used for the complex type. This value is required if `data-editable-type` is `complex`.
    
## **`data-title`**

**Type:** [String][str]

**Default:** `"View list items"`

Title of the list when it contains at least one item.
    
## **`data-empty-title`**

**Type:** [String][str]

**Default:** `"No items to view"`

Title of the list when it is empty.
    
## **`data-add-label`**

**Type:** [String][str]

**Default:** `"Add"`

Label of the button in the title header when the list is empty.
    
## **`data-add-icon`**

**Type:** [String][str]

**Default:** `"plus"`

Icon of the button when the list is empty. See [this][icons] page for the list of available icons.

## **`data-edit-label`**

**Type:** [String][str]

**Default:** `"Edit"`

Label of the Edit button.
    
## **`data-edit-icon`**

**Type:** [String][str]

**Default:** `"edit"`

Available Icons: see [this][icons] page

Icon of the button when the list is not empty. 

## **`data-done-label`**

**Type:** [String][str]

**Default:** `"Done"`

Label of the button when the list is in edit mode.
    
## **`data-done-icon`**

**Type:** [String][str]

**Default:** `"check"`

Available Icons: see [this][icons] page

Icon of the button when the list is in **edit** mode empty. See [this](http://api.jquerymobile.com/icons/) page for the list of available icons.

# Attributes you *can* specify

Optional data attributes that you can use to customize the listview.

## **`data-item-icon`**

**Type:** [Boolean][bool]

**Default:** `false`

A boolean value indicating whether to show default `carat-r` icon for list items.

## **`data-collapsed`**

**Type:** [Boolean][bool]

**Default:** `true`

Indicating whether the list will be collapsed or not when initialized.
    
## **`data-collapsed-icon`**

**Type:** [String][str]

**Default:** `"carat-r"`

Icon next to list title when the list is collapsed. See [this][icons] page for the list of available icons.
    
## **`data-expanded-icon`**

**Type:** [String][str]

**Default:** `"carat-d"`

Icon next to list title when the list is expanded. See [this][icons] page for the list of available icons.

## **`data-enhanced`**

**Type:** [Boolean][bool]

**Default:** `false` 

Indicating whether the DOM has already been enhanced or not. If so, then all the required DOM structure along with relevant CSS classes and corresponding data attributes must be specified.

# Attributes only for *complex* type

Following data attributes can only be specified when `data-editable-type` is `"complex"`.

## **`data-item-template`**

**Type:** [String][htmlstr]

HTML string to be used to render list item. Use `%%` as a placeholder for the value.

```H
data-item-template="<h3><span id='fruitName'>%%</span></h3>"
```

## **`data-add-button`**

**Type:** [Boolean][bool]

**Default:** `true` 

Indicates the button to insert the new list items in complex type.

## **`data-clear-button`**

**Type:** [Boolean][bool]

**Default:** `true` 

Indicates the button to clear input fields in the form in complex type.


[icons]: http://api.jquerymobile.com/icons/
[bool]: http://api.jquery.com/Types/#Boolean
[str]: http://api.jquery.com/Types/#String
[htmlstr]: http://api.jquery.com/Types/#htmlString