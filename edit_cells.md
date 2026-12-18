# Working with Cells

## **Copying, Cutting and Pasting Cells**

### **Copying Cells**

To **copy** a cell, you should take the following steps:

1\) Select a cell or a range of cells you want to copy.

2\) Right-click on it and select the **Copy** option in the context menu.

![Copying, Cutting and Pasting Cells](.gitbook/assets/cut_copy_paste.png)

You can also copy the cell(s) via the **"**_Ctrl+C / Command+C_**"** shortcut.

### **Cutting Cells**

To **cut** a cell, you should take the following steps:

1\) Select a cell or a range of cells you want to cut.

2\) Right-click on it and select the **Cut** option in the context menu.

You can also cut a cell via the **"**_Ctrl+X / Command+X_**"** shortcut.

### **Pasting Cells**

To **paste** the copied/cut cell(s), you should take the following steps:

1\) Select the cell(s) you want to paste into.

2\) Right-click on it and select the **Paste** option in the context menu.

You can also paste a cell via the **"**_Ctrl+V / Command+V_**"** shortcut.

When you copy or move the cell(s), you also copy or move styles, applied formulas, and conditional formats with it.

### Special Paste

The widget allows you to perform a special paste. In this case, you can paste the following elements into the cell:

* **values** - paste only the values from the copied cell(s)
* **formulas** - paste only formulas, without values
* **styles** - paste only cell styles
* **conditional formats** - paste only the conditional formats.

To perform the **special paste**, you should take the following steps:

1. Copy a cell or a range of cells.
2. Select the cell you want to paste into.
3. Right-click on it and select the **Special paste** option in the context menu.
4. Select the paste option you need\*\*.\*\*

### Transposed Pasting

SpreadSheet allows you to flip the rows and columns of copied data when pasting. This lets you rearrange your dataset while preserving formatting. For example, converting horizontal headers into vertical lists and vice versa.

To **paste transposed** data, you should take the following steps:

1. Copy a cell or a range of cells.
2. Select the cell you want to paste into.
3. Right-click on it and select the **Special paste** option in the context menu.
4. Select the **Paste transposed** option.

Note the following behavior:

- If you **cut** the cells before pasting, the cut is treated as a copy and the original data is not removed.
- If the destination range is larger than the copied data, the data is repeated in a tile pattern to fill the available space.

<figure><img src=".gitbook/assets/paste_transposed.gif" alt="Transposed Pasting"><figcaption><p>Transposed Pasting</p></figcaption></figure>

## Fill a Cell Range Automatically <a href="#page-header" id="page-header"></a>

You can use the selection handle to fill a range in a certain direction. The range is filled with values that were either copied from the initial selected cell or determined by the pattern of selected cells. To fill in the data, you should take the following steps:

1\) Select the cell that contains the formula or the values that you want to fill in the cells next to it.

2\) Hover over the bottom right corner so that the cursor changes to a plus sign (**+**),

3\) Drag the selection handle across the cells you want to fill.

4\) When you let go, the data is automatically filled in cells.

<figure><img src=".gitbook/assets/drag_copying_spreadsheet.gif" alt=""><figcaption><p>Fill Data Automatically</p></figcaption></figure>

### Automatic Fill for Days and Months

You can also automatically fill in days of the week and month names. Both short and full formats are supported (e.g., Mon/Monday, Jan/January). Autofill for days and months is locale-based, meaning it depends on the current locale settings.

Autofill considers the case of the input. If the day or month name is entered entirely in lowercase or uppercase, the same casing is applied to the auto-filled cells. For all other input variations (e.g. MOn, MoNDay), casing follows the default formatting rules of the locale.

<figure><img src=".gitbook/assets/spreadsheet_days_months.gif" alt=""><figcaption><p>Autofill for Days and Months</p></figcaption></figure>

## Sorting Data

SpreadSheet lets you sort data within a selected range or sort the entire sheet by a column.

### Sort Range

To sort data within a selected range of cells:

1\) Select a range containing 2 or more rows.

2\) Click the **Sort Range** button in the **Edit** section of the toolbar and choose one of the options:

![Sort Range Button](.gitbook/assets/sort_range_button.png)

* **Ascending (A to Z)** - sorts the range in ascending order
* **Descending (Z to A)** - sorts the range in descending order
* **Custom Sort** - opens a dialog for configuring multi-level sorting by multiple columns

You can also right-click a selection of 2 or more rows and choose the desired option from the **Sort range** group in the context menu, or use **Edit** menu → **Sort** → **Sort range**.

An example of custom sorting via context menu is shown below:

<figure><img src=".gitbook/assets/custom_sorting.gif" alt=""><figcaption><p>Custom Sorting via Context Menu</p></figcaption></figure>

### Sort Sheet

To sort the entire sheet by a column:

1\) Select a cell or column to sort by. If no column is selected, the sheet is sorted by column A.

2\) Click the **Sort Sheet** button in the **Edit** section of the toolbar and choose the sorting direction, or use **Edit** menu → **Sort** → **Sort sheet**.

![Sort Sheet Button](.gitbook/assets/sort_sheet_button.png)


## Viewing Cell Range Statistics

You can view statistics for the highlighted cell range in the selector at the bottom of SpreadSheet, next to the zoom in/out controls.

The selector displays the following values: **Sum**, **Average**, **Min**, **Max**, **Count** and **Numerical Count**.

![Cell Range Statistics](.gitbook/assets/cells_range_statistics.png)

*  **Sum**, **Average**, **Min**, and **Max** calculations use numeric data only; text and empty cells are ignored.
*  **Count** reflects the number of non-empty cells.
*  **Numeric Count** returns the number of cells with numeric data.

You can choose which metric is displayed when the selector is collapsed.

<figure><img src=".gitbook/assets/cells_statistics.gif" alt="Statistics Select" width="200"></figure>

## Adding Filters and Dropdown Lists into Cells


### Adding a Filter

You can add filters for cells of a column. While selecting an option in the added filter, the whole grid data will be filtered according to the value of this option.

![Filtering Cells](.gitbook/assets/cell_with_filter.png)

To filter data:

1\) Select the necessary range of cells in a column.

![Selecting Cells for Filtering](.gitbook/assets/select_for_filtering.png)

2\) Choose one of the following options:

* Click the **Create filter** button in the **Edit** section to add a filter into the top cell of the selected range.

![Create Filter Button](.gitbook/assets/create_filter_button.png)

* Right-click the selected range and select the _Create filter_ option in the context menu.

![Create Filter Option](.gitbook/assets/create_filter_option.png)

A filter with options (cells' values from the range) will appear in the top cell of the selected range.

3\) Click on any filter option to filter data in the grid.

The image below shows a table filtered by the _Europe_ option from the filter.

![Filtered Table](.gitbook/assets/filtered_sheet.png)

### Adding a Dropdown List

You can add a dropdown list with arbitrary options into a cell of a sheet.

![Adding Dropdown List](.gitbook/assets/add_cell_editor.png)

It's really easy to do:

1\) Select a cell to add a dropdown menu into.

2\) Click the **Add dropdown** button in the **Edit** section.

![Add Dropdown](.gitbook/assets/add_cell_editor.png)

3\) In the appeared popup, choose where the options of the dropdown list come from in the **Data source** field:

* **Range** - the values of a range of cells. Type the reference to the range as a pair of the starting and ending cells as A2:A5, or select a range of cells in a sheet and the reference will appear in the input automatically.

<figure><img src=".gitbook/assets/add_dropdown_spreadsheet.png" alt=""><figcaption><p>Add Dropdown Popup</p></figcaption></figure>

* **List of values** - the options you type.

<figure><img src=".gitbook/assets/add_dropdown_list.png" alt=""><figcaption><p>List of Values</p></figcaption></figure>

To add options, type an option into the **Data** field and click the plus icon to add a field for the next option. To remove an option, click the minus icon next to it.

<figure><img src=".gitbook/assets/add_dropdown_list_options.png" alt=""><figcaption><p>Adding Options</p></figcaption></figure>

Repeated values are shown in the dropdown list only once.

4\) To add an empty option to your list, check the **Empty** **option** checkbox.

5\) To sort the options in ascending order, check the **Sort options** checkbox. Leave it unchecked to keep the options in their original order.

6\) Click the **Save** button to add a dropdown list into a cell.

### Removing Filters and Dropdown Lists

To remove a filter/filters:

1\) Select cells with filters/dropdown lists.

2\) Click the **Clear** button in the **Edit** section of the toolbar.

3\) Select the _Clear dropdowns and filters_ option in the dropdown list.

![Clear Filters via Toolbar](.gitbook/assets/clear_dropdowns_filters_button.png)

Or:

1\) Select cells with filters/dropdown lists.

2\) Right-click the selected cell/cells to call the context menu.

3\) Select _Clear_->_Dropdowns and filters_.

![Clear Filters via Context Menu](.gitbook/assets/clear_dropdowns_filters_option.png)

## Locking a Cell

You can lock a cell to forbid editing its content. Locked cells will be marked with small orange locks in the bottom right corner. You can neither set the mouse cursor inside of them, nor change their values.

To lock/unlock cells, you can use one of the two available ways:

* Select a cell or several cells you want to lock and click the **Lock/unlock cell** button in the **Edit** section.

![Locking Cells via Toolbar](.gitbook/assets/lock_cell_button.png)

* Right-click a selected cell or a range of cells and choose the **Lock/unlock cell** option in the context menu.

![Locking Cells via Context Menu](.gitbook/assets/lock_cells_option.png)

## Adding Link into a Cell

It is possible to add a link to an external resource or a specific cell.

![Adding Link to a Cell](.gitbook/assets/cell_with_link.png)

To insert a link into a cell:

1\) Select a cell to add a link into.

2\) Choose one of the following options:

* Click the **Add link** button in the **Edit** section:

![Adding Link via Toolbar](.gitbook/assets/add_link_button.png)

* Right-click a cell and select the **Add link** option in the context menu.

![Adding Link via Context Menu](.gitbook/assets/add_link_option.png)

3\) In the appeared popup enter the text of the link in the first line and insert the link into the second line:

![Add Link Popup](.gitbook/assets/add_link_popup.png)

If you want to add the link to a specific cell, use "#" before the cell reference:

<figure><img src=".gitbook/assets/link_via_hashtag.png" alt=""><figcaption><p>Link to a Specific Cell</p></figcaption></figure>

4\) Click the **Save** button to apply changes.

## Adding Image in a Cell

You can add an image into a cell to illustrate data in the spreadsheet.

To insert an image into a cell:

1\) Select a cell to add an image into.

2\) Click the **Image** button in the **Insert** section:

![Adding Image](.gitbook/assets/image_button.png)

3\) In the appeared popup insert a link to the image or select a file from the computer:

![Add Image Popup](.gitbook/assets/add_image_popup.png)

4\) Click the **Save** button to apply changes.

## Adding Sparkline in a Cell

You can add a graph (sparkline) into a cell to display tendencies of data values changing in a range of cells.

To insert a graph into a cell:

1\) Select a cell to add a graph into.

2\) Click the **Graph** button in the **Insert** section:

![Adding Sparkline](.gitbook/assets/graph_button.png)

3\) In the appeared popup enter sparkline configuration:

* choose the type of the line
* set the cell range
* select the color of the graph or two colors (for positive and negative values) for the Bar type

![Add Sparkline Popup](.gitbook/assets/add_graph_popup.png)

For the Pie and Donut types, the color is optional. By default, the color isn't set and the sections of the graph get the colors of the standard palette:

![Pie Sparkline with Standard Palette](.gitbook/assets/sparkline_pie_default_colors.png)

If you select a color, the sections get the shades of this color:

![Pie Sparkline with Set Color](.gitbook/assets/sparkline_pie_set_color.png)

4\) Click the **Save** button to apply changes.

## Adding Comments in a Cell

You can add comments for a cell. To insert comments into a cell:

1\) Select a cell to add comments into.

2\) Choose one of the following options:

* Click the **Comment** button in the **Insert** section:

![Adding Comments](.gitbook/assets/comments_button.png)

* Right-click a cell and select the **Comment** option in the context menu.

![Adding Comment via Context Menu](.gitbook/assets/add_comment_option.png)

3\) In the appeared popup enter a text of the comment:

![Add Comments Popup](.gitbook/assets/add_comment_text.png)

4\) Click any cell outside the textarea to save the comment.

You can change the size of the comment popup by dragging the resizer handle in the right bottom corner.

![Resize Comment Popup](.gitbook/assets/comment_resizer.png)

## Adding Checkboxes and Radio Buttons into a Cell

You can add checkboxes and radio buttons into cells.&#x20;

<figure><img src=".gitbook/assets/checkbox_radio.png" alt=""><figcaption><p>Adding Checkboxes and Radio Buttons </p></figcaption></figure>

To insert a checkbox or a radio button into a cell:

1\) Select a cell to add a checkbox or a radio button into.

2\) Choose one of the following options:

* Click the **Controls** button in the **Insert** section of the toolbar and select **Add checkbox** or **Add radio group**:

<figure><img src=".gitbook/assets/controls_button.png" alt=""><figcaption><p>Adding Checkboxes and Radio Buttons via Toolbar</p></figcaption></figure>

* Click the **Insert** option in the menu and select **Controls->Add checkbox** or **Add radio group:**

<figure><img src=".gitbook/assets/menu_controls_1.png" alt=""><figcaption><p>Adding Checkboxes and Radio Buttons via Menu</p></figcaption></figure>

## Validating Cells Content

You can add a validation rule for the content of a cell. A validation rule can be added to a cell via the **Validation** button on the Toolbar:

<figure><img src=".gitbook/assets/adding_validation_toolbar.png" alt=""><figcaption><p>Validation Button Options</p></figcaption></figure>

or via the Menu or Context Menu options. A click on the "Add data validation" option will open a dialog popup:

<figure><img src=".gitbook/assets/validation_rules_dialog.png" alt=""><figcaption><p>Validation Rules Dialog</p></figcaption></figure>

This popup contains a set of validation rule types and their attrubutes. After you add a validation rule to a cell, a click on it will call a textarea with the rule details:

<figure><img src=".gitbook/assets/validation_cell_popup.png" alt=""><figcaption><p>Validation Cell Popup</p></figcaption></figure>

A validation rule can have one of the following types:

* "any" (a cell can have any content)
* "date"
* "number"
* "text"
* "textLength"
* "range" (to validate data among a range of cells)

Depending on the **type** of the rule, it can have the following attributes:

* **Integers only** - (for the _number_ type) for accepting only integer numbers
* **Ignore empty** - to ignore/ not ignore empty cells
* **Condition** - the condition that will be applied. Depending on the rule type, may include the following values:
  * greater
  * less
  * greater or equal
  * less or equal
  * equal
  * not equal
  * between
  * not between
  * contains
  * not contains
  * begins with
  * not begins with
  * ends with
  * not ends with
* **Value** - a value or an array of two values (for the rules like "between/not between") that should be compared to the value of the specified cell
* **Input message** - a popup with the text specified in this property will be shown on selection of a cell
* **Error handle** - the way of handling an error (in the corresponding confirm box):
  * "stop" - doesn't allow setting an incorrect value
  * "warning" - allows cancelling the set value
  * "information" - an box informing that the value is not valid
* **Error title** - the header of the confirm box with an error
* **Error message** - the text of the confirm box with an error

## Searching for and replacing data in cells

You can search for and replace data in cells. To provide the necessary parameters for searching and replacing data, click the **Find and Replace** button on the Toolbar and fill in the corresponding fields in the dialog popup:

<figure><img src=".gitbook/assets/find_replace_feature.png" alt=""><figcaption><p>Find and Replace Dialog</p></figcaption></figure>

The results of search are rendered in the lower part of the dialog window.

You can adjust the following searching criteria:

* search for data within a sheet, the whole book or a range of cells
* search among values or formulas
* search for results that match the case and/or match the entire cell contents

To search in a range of cells:

* select **Range** in the **Within** field
* click the **Range** field and select the cells in the sheet; the field shows the range reference, for example, `Sheet1!A1:C10`. You can also type the reference into the field
* click the **Find all** or **Find next** button

Spreadsheet searches only in the specified range. The **Replace all** button also changes data only in this range.

To replace data in a cell:

* select the necessary cell
* click the **Find and Replace** button and fill in the **Replace with** field&#x20;
* click the **Replace** button

To replace data in all cells:

* click the **Find and Replace** button and fill in the **Replace with** field&#x20;
* click the **Replace** **all** button
