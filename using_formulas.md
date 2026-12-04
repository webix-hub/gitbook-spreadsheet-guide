# Using Formulas for Math Calculations

Webix SpreadSheet supports simple math expressions and allows making calculations with the help of formulas. The following elements are allowed in formulas:

* numbers
* basic mathematical operators, which are: +, -, /, \*
* comparison operators: **<**, **>**, **<=**, **>=**, **<>**, **=**
* the **&** operator for connecting two or more text strings into a single text
* cell references
* Excel-like functions

## Adding a Formula

There are two ways you can add a formula.

To add formula manually:

1. Type the **=** sign in a cell to start the formula.
2. Type a combination of numbers and math operators:

* **+** - for adding
* **-**  - for subtracting
* **\*** - for multiplying
* **/** - for dividing

For example: =8+5, =8-5, =8\*5, =8/5.

You can also enter any Excel function after the "=" symbol, f.e. =SUM(C2:D2).

To add a formula from the list:

1. Select the cell where you want the formula to go.
2. Click the "Add formula" button. A popup window opens with a list of formulas and an input field.
3. In the input field, start typing the name of the desired formula. As you type, matching formulas will appear in a drop-down list.
4. Select the formula from the drop-down list once it appears.

![Adding a formula](.gitbook/assets/adding_formula_button.png)

In case the "methods" option is enabled in the SpreadSheet configuration, you can choose a formula by the category:

<figure><img src=".gitbook/assets/image.png" alt=""><figcaption><p>Adding a formula by category</p></figcaption></figure>

At the end press the **Enter** button to get the result of formula calculation.

You can show formulas in cells instead of values. To do it, click on the **Hide/show formulas** button in the **View** section.

## The List of Supported Functions

SpreadSheet can work with the Excel functions. For more details on these functions, please see the [documentation](https://support.microsoft.com/en-us/office/excel-functions-alphabetical-b3944572-255d-4efb-bb96-c6d90033e188) for Microsoft Excel.

You can find the full list of functions that are supported by SpreadSheet [here](https://docs.webix.com/spreadsheet__functions.html).

## Adding Named Range

You can specify a name for a particular range of cells and then use it in formulas for calculations. Thus, the formula will be easier to understand and work with.

To add a named range:

1\) Choose one of the ways below:

* Click the **Named ranges** button in the **Edit** section.

![Named Ranges Button](.gitbook/assets/named_ranges_button.png)

* Right-click any cell and select the _Named ranges_ option in the context menu.

![Named Range Option](.gitbook/assets/named_range_context_option.png)

* Click the arrow in the navigation input field to the left of the formula editor and select _Named ranges_ at the top of the list.

2\) In the opened popup specify the desired name and add cells that will be included in the range in one of the ways below:

* Type the reference to the range as a pair of the starting and ending cells as A2:A5
* Select a range of cells in a sheet and the reference will appear in the input automatically

_Adding a range named Delta for cells E3-E7_

![Named Range Popup](.gitbook/assets/named_range_popup.png)

3\) Click the **Save** button to save a new range. It will appear in the list of ranges in the left part of the popup.

![Saving New Named Range](.gitbook/assets/saved_named_range.png)

You can navigate between ranges using the dropdown list from the navigation input field:

<figure><img src=".gitbook/assets/range_select.png" alt=""><figcaption><p>Named Ranges List</p></figcaption></figure>

Note that this list will contain only ranges with the entire book scope or the current worksheet.

### Adding Named Range from Navigation Input

You can also add a named range without opening the popup:

1\) Select the cells that you want to include in the range.

2\) Type the range name in the navigation input field to the left of the formula editor.

_Adding a range named New\_range for cells C4-D6_

![Adding Named Range from Navigation Input](.gitbook/assets/named_range_navigation_input.png)

3\) Press **Enter**.

The new range gets the entire book scope, so you can use it on any sheet. To limit the range to one sheet, change its scope in the _Named ranges_ popup.

The range name can contain letters and the underscore, but no digits or spaces. Range names aren't case-sensitive: Asia and ASIA refer to the same range. If a range with the same name already exists, or the name is a cell reference like B2, Spreadsheet selects these cells instead of adding a new range.

Spreadsheet doesn't add the range and shows an error message in the following cases:

* no cells are selected
* more than one area is selected
* the name contains invalid characters

### Using Named Range in Formulas

After a named range is added into a list, you can use it as an argument in a function/formula. For example, the image below shows how a range named _Total_ for cells F2-F4 is used in the _SUM_ function:

![Using Named Range in Function](.gitbook/assets/using_named_range.png)

As a result, the values of the cells F2-F4 are summed up.

![Result of Using Named Range in Function](.gitbook/assets/named_range_result.png)

### Editing Named Range

To make changes in an existing named range:

1\) Click the **Named ranges** button

![Named Ranges Button](.gitbook/assets/named_ranges_button.png)

2\) Apply the necessary action by clicking the corresponding icon in the line with the named range in question:

* To edit the range, click the "pencil" icon.
* To delete the range, click the "basket" icon.

![Editing Icons for Named Range](.gitbook/assets/named_range_edit_icons.png)

### Finding Named Range in Spreadsheet

If you don't remember which cells a named range includes or which sheet it's on, you can find the range in the spreadsheet:

1\) Open the _Named ranges_ popup in one of the ways described in [Adding Named Range](#adding-named-range).

2\) Click the "magnifier" icon in the line with the necessary range.

Spreadsheet switches to the sheet with the range, scrolls to it and selects its cells. The popup stays open, so you can check other ranges the same way. To see the cells hidden behind the popup, drag the popup by its header.

_Finding the range named Asia_

![Finding Named Range in Spreadsheet](.gitbook/assets/named_range_find.png)

Note that the selection also fills the **Range** field of the popup with the address of the found range. If you were adding or editing a range at that moment, check the **Range** field before you click **Save**.
