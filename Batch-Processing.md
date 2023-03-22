# Description
This feature can be used to run the below set of features on a folder of files instead of opening all files individually.  It will open each file in the provided folder and run the feature / command for each file.  It has options for selecting the type of application for sorting purposes.  

# Features
## Change Attached Template (Word) - This feature will change the value of the attached template for Word documents.

## Add Custom Properties (Word, Excel, PowerPoint) - This will allow you to add a custom property to the collection of files listed in the window listbox

## Convert Strict To Non-Strict (Excel) - Removes the "Strict" marker on Excel (.xlsx) files.

## Fix Corrupt Bookmarks (Word) - Runs multiple corrupt bookmark scenarios on each file.  The following scenarios are checked and corrected if found:
1. Missing bookmark tags.  Bookmarks need a Start and End tag, this checks for scenarios where one of these is missing.  The bookmark is removed, I don't know of a way to know where the missing tag would be located.  It can technically be almost anywhere in a file, so removing seems the safest option.
2. Bookmarks can't exist inside a plain text content control, removes those if found
3. Missing bookmark tags in content control.  Similar to 1, but checks inside a content control.

## Remove PII On Save (PowerPoint) - Removes the Personally Identifiable Information for a PowerPoint file.

## Remove PII (Word) - Removes Personally Identifiable Information (PII) for a Word document.

## Set OpenByDefault = False (Word) - OpenByDefault tells Word to open the Document Information Pane (DIP) on open, this turns that off.

## Delete Custom Props (Word, Excel, PowerPoint) - Delete a specific custom property selected by the user

## Remove Custom Title Prop (Word) - There is a scenario where SharePoint property promotion will use the "Title" for the document from custom.xml instead of core.xml.  Removing the custom.xml title will allow SP to not change the title of the document.

## Fix Corrupt Revisions (Word) - There are times when a delete revision will have a non-revision Text tag, it needs to be a DeletedText tag and this corrects that scenario.

## Delete RequestStatus (Word, Excel, PowerPoint) - Removes a "RequestStatus" node from the SharePoint "documentManagement" custom xml file.
## Change Theme (Word, Excel, PowerPoint) - Change the Office Theme for files.
## Update Quick Part Namespaces (Word) - Known issue where content controls have a mismatch guid for the document library, typically this is a SP migration scenario or a move to a new document library which changes the server side guid.

## Fix Corrupt Hyperlinks (Excel) - There is a scenario where files from OpenText appear to be damaged and the url is some temp file path

## Fix Notes Page Size (PowerPoint) - There are times when Notes pages have the placeholders moved off the physical page, this will reset each value back to the defaults.

## Fix Table Grid Props (Word) - There are times when tables have more than one table grid property, which is not allowed, you can only have one.

## Fix Corrupt Comments (Word) - This checks for orphaned comment references.  Sometimes, there is a reference to a comment in the document, but the comment it points to is no longer in the document.  This will delete the orphan comment reference.

## Reset Bullet Tab Margins (PowerPoint) - There are times when margins are set to negative values and off the page, this will reset those margins back to the default.

## Check For Digital Signatures (Word, Excel, PowerPoint) - No actual changes to the file, just flags if the file has a digital signature or not

## Fix Footer Spacing (Word) - known issue where too many spaces in a footer can cause display issues, looks for large amounts of spaces and removes them.

## Remove Custom File Props (Word) - Deletes the custom file properties for a file.

## Fix Corrupt Table Cells (Word) - Runs multiple corrupt table cell scenarios:
1. If the table cell is missing a paragraph tag, it is corrupt and this checks for that and adds a generic paragraph tag to the cell
2. There are times when a table cell has the gridSpan element set to a number larger than the number of columns, which causes Word to essentially create those columns during render which can create a lot of white space that might not be intentional.  This sets the value back to 1.

## Remove Custom Xml (Word, Excel, PowerPoint) - Removes the customXml folder in the file.

## Fix Duplicate Custom Xml (Word) - There are times when duplicate "documentManagement" custom xml files exist in a file and this can cause an error in the File | Info pane.  The fix is to remove the reference to the duplicate xml file to prevent the error.