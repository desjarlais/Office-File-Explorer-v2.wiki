There are scenarios with Word documents where users will try to open the file and they will get an error, typically it will say "Word found unreadable content..." and it will not open in the Word application.  

![image](https://github.com/desjarlais/desjarlais.github.io/blob/17265a94f9c0cc450c3ac8a35823e12e6476e46e/img/WordUnreadableContentError.jpg)

The idea for this feature is to scan the document and check for sequences of known corruptions in a file.  Once it finds a particular sequence of bad xml, it will modify that particular sequence to the correct xml sequence so the file will be able to open in Word without the error.  The following checks can be made on a file for known corruptions:

# Word

## Fix Bookmarks
Runs multiple corrupt bookmark scenarios on each file. The following scenarios are checked and corrected if found:

Missing bookmark tags. Bookmarks need a Start and End tag, this checks for scenarios where one of these is missing. The bookmark is removed, I don't know of a way to know where the missing tag would be located. It can technically be almost anywhere in a file, so removing seems the safest option.
Bookmarks can't exist inside a plain text content control, removes those if found
Missing bookmark tags in content control. Similar to 1, but checks inside a content control.

## Fix Revisions
There are times when a revision will have a Text tag inside a DeletedRun tag, which is not allowed.  This will check for the scenario and replace the "Text" tag with the correct "DeletedText" tag.

## Fix Comment Field Codes

## Fix Endnotes
There are times when endnotes contains thousands of individual endnotes, which is not a problem per se, but can cause some perf issues.  This checks for that scenario, using a generic 1000 count and if there are more than 1000 runs in the endnotes, delete all but the first one.

## Fix List Templates
This is not necessarily corruption, but there is a known issue where the List Templates created by Word can build up in the document over time and become orphaned.  Each time you apply a bulleted list for example, a new List Template is created and if you delete the bulleted list, the List Template stays in the file.  This will remove any orphaned List Templates.

## Fix Comments
This checks for orphaned comment references. Sometimes, there is a reference to a comment in the document, but the comment it points to is no longer in the document. This will delete the orphan comment reference.

## Fix List Styles
There are times when list level number styles have "Normal" style applied (typically only levels 1-3 have this incorrect name applied), instead of the actual list level style name.  This checks for numbering that has "Normal" applied and applies a default based on the indent level.  So a level 1 paragraph list style name of "Normal" will become "ListBullet".  Level 2 will become "ListBullet2" and Level 3 will become "ListBullet3".

## Fix Corrupt Zip Item

## Fix Comment Hyperlinks
There are times when @mention styles in comments are corrupted and missing the middle field code tag.  This will check for that condition and add it back in.

## Fix Content Controls
There are times when a plain text content control is nested within another content control, which is not allowed.  This looks for those plain text controls and removes them.

## Fix Comment Range
There are times when a comment/comment reference is inside a plain text content control, which is not allowed.  This fix will move that comment reference to before the content control instead of inside it.

## Fix Corrupt Math Equations
There is a scenario where accents are added to the subscript node, not oMath.  Accent is not allowed in subscript elements, so this will check for the scenario and delete it.

## Fix Corrupt Tables

## Fix Hyperlinks
There are times when a hyperlink will have a field code end tag inside it, but no begin tag, which is not allowed.  This checks for the scenario and moves the hyperlink above the field code.

## Fix Corrupt Table Cells
Runs multiple corrupt table cell scenarios:

If the table cell is missing a paragraph tag, it is corrupt and this checks for that and adds a generic paragraph tag to the cell
There are times when a table cell has the gridSpan element set to a number larger than the number of columns, which causes Word to essentially create those columns during render which can create a lot of white space that might not be intentional. This sets the value back to 1.

## Fix Textboxes
Some textboxes get duplicated throughout a file in such a way that the textbox id is the same.  This can cause a subsequent error when a save is attempted in the document because the id's should be unique.  This will check the textboxes for duplicate id's and create a new id value to fix those objects.

# PowerPoint

## Fix Notes Page Size
There are times when Notes pages have the placeholders moved off the physical page, this will reset each value back to the defaults.

## Fix Notes Page Size (Custom)
There are times when Notes pages have the placeholders moved off the physical page, this will reset each value back to the defaults.  The difference here though is you can specify and existing PowerPoint file to use as the values to change placeholder value to, instead of using defaults.

# Excel

## Remove Strict Format
Removes the "Strict" marker on Excel (.xlsx) files.

## Fix Comment Notes
There are times when Comment Notes are really large and this reduces those notes to a much smaller size to reduce hangs in Excel when coauthoring the files.

## Fix Corrupt Vml Drawings
There are times when Vml Drawings have incomplete data written into the x:ClientData object, this fix checks for these incomplete objects and removes them.
