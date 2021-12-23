## 5. Download your All Items report
In Talis Aspire, download a spreadsheet with all the relevant items

_Note: the Bulk Tool cannot update archived lists or items on archived lists_

I recommend saving a copy of the report, just in case you need to refer back to it.

## 6. Create your CSV file
The CSV file that you will upload to the Bulk Tools script tells it which items or lists to update, and how to update them. The CSV file must be in the correct format or the tool won't know what to do.

### Steps:
1. Create a new spreadsheet and paste in the relevant information from the All Items report (see guides below)
2. Once you are done, save the spreadsheet as a **.csv (comma delimited)** file.
3. Open the CSV file in Notepad to check it is formatted properly. You can edit and save the file within Notepad if you have erroneous commas etc.

CSV files have a row for each item to be updated, and a comma between each piece of information:
```csv
cellA1,cellB1,cellC1
cellA2,cellB2,cellC2
cellA3,cellB3,cellC3
```
Usually CSV files are created in Excel (or another spreadsheet program), but it's important to check the formatting in Notepad, as Excel will not show you where the commas are...

CSV files must _not_ have column headings.

_Note: Anywhere that **Item Link** is mentioned in the guides below, the **Item ID** will also work. Item ID is the string of capital letters, dashes and numbers at the end of the Item Link._

### Change web address (URL Tool)
Replaces the URL in the Primary Web Address field, and makes the Online Resource Source 'web address'

CSV file will be in this format:
```csv
item link,current URL,new URL
```

To generate the new URL, you may be able to use [flash fill](https://support.microsoft.com/en-us/office/using-flash-fill-in-excel-3f9bcf1e-db93-4890-94a0-1578341f73f7) to extract  data (e.g. ISBN) from the old URL, and [concatenation](https://support.microsoft.com/en-us/office/combine-text-from-two-or-more-cells-into-one-cell-81ba0946-ce78-42ed-b3c3-21340eb164a6) to combine it with the base string of the new URL. Or you may have to paste/type them in manually...

### Remove web address (URL Tool)
Removes the Primary Web Address from an item.

If the Online Resource Source was 'web address', the updated items will no longer have a View Online button. If the Online Resource Source was 'OpenURL' or 'DOI', the View Online button should continue to use those.

CSV file will be in this format:
```csv
item link,current URL,
```
### Add web address (URL Tool)
Adds a Primary Web Address to an item, and makes the Online Resource Source 'web address'.

Will not be able to update items that already have a Primary Web Address (check this 23/12/2021 EW)

CSV file will be in this format:
```csv
item link,,new URL
```
### Change 'view online' to use OpenURL (openURL tool)
Makes the Online Resource Source 'OpenURL', regardless of what it's currently set to, or if it's blank.

Does not remove any web addresses from the item.

_Sucking eggs note: OpenURL searches your discovery service for the item's metadata, and displays the best match. If your discovery service is not set up in Talis Aspire, contact Talis Support._

CSV file will be in this format:
```csv
item link
```