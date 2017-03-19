# SCexport #

## Contents ##

1. [Introduction](#markdown-header-introduction)  
2. [Requirements](#markdown-header-requirements)
3. [Options](#markdown-header-options)  
  * [Context Menu](#markdown-header-context-menu)  
  * [Advanced Options Dialog](#markdown-header-advanced-options)
3. [XML Project Configuration File](#markdown-header-xml-project-configuration-file)  
  * [FilenameScheme](#markdown-header-filenamescheme)  
  * [PostExportHook](#markdown-header-postexporthook)  
  * [XML Replacement Strings](#markdown-header-xml-replacement-strings)  
  * [Export Hook examples](#markdown-header-post-export-hooks-examples)
5. [Keyboard Shortcuts](#markdown-header-keyboard-shortcuts)

------------------------
## Introduction ##
------------------------

SCexport is a revit add-in I created to speed up and standardize file exports from whithin a Revit model.

Select which sheets you want to print/export and grab a beer while you wait.

![SCexport main form](scexport_main_form.png)

SCexport can export the following files

* PDF (using Adobe Acrobat, if insalled)
* DWG
* DGN (currently disabled)
* DWF 

Other useful functions are:

* Assign revisions to multiple sheets.
* Quickly open and move back/forward through sheets.
* Print.

------------------------
## Requirements ##
------------------------

* Adobe Acrobat (optional for pdf export)
* [Ghostscript](http://www.ghostscript.com/download/gsdnld.html) (optional for alternate pdf export) 
* Postscript printer driver. I recommend [this](http://h20564.www2.hp.com/hpsc/swd/public/detail?sp4ts.oid=3338907&swItemId=pl_51340_6&swEnvOid=4063) (optional for alternate pdf export)

------------------------
## Options ##
------------------------

#### Context menu ####

Options that can be accessed via right clicking the main window.

![SCexport context menu](scexport_context_menu.png)

**Open Selected View.** Open all selected views (don't select too many unless you're getting a coffee)  
**Add Revision.** Add a selected revision to all selected views.  
**Copy Sheets.** Send all the selcted sheets to [SCopy](https://bitbucket.org/anicholas/scaddins/wiki/SCopy).  
**Remove Underlays from Views.** remove underlays from all views on all selected sheets. **be careful!**  
**Rename Selected Sheets.** Renames sheet numbers and/or names using [regular expressions].  (https://en.wikipedia.org/wiki/Regular_expression).  
**Fix Scale Bars.** If your project has any kind of scalebar parameter, SCexport can attempt to assign the correct scale to it by matching it with each sheets viewports. You will need to define the scalebar parameter(s) in the options dialog.  
**Create User Views.** Copy all the viewports on the selected sheets, remove their viewports and assign them to a defined view category.  
**Verifiy Sheets**. Check all sheets to make sure that the page size can be determined.  


------------------------
#### Advanced Options ####

![SCexport advanced options dialog](scexport_advanced_options.png)

**Create Project Config File**. This will create a generic project config file for the currently open file. See [XML Project Configuration File](#markdown-header-xml-project-configuration-file).  
**Text editor**. Notepad is boring for editing xml files, change that here.   
**Postscript Printer Name.** This is the printer driver used by Ghostscript to create pdf's, make sure this printer is set up to print to file.

------------------------
### XML Project Configuration File ###

Custom file name schemes can be created per Revit file, using the options menu or manually. 
This is a XML file, and it needs to be placed in the same folder as your Revit central file.  
Name the file:  
    *SCexport.xml*

------------------------
#### General File Formal ####

``` xml
  <SCexport>
    <FilenameScheme>
    <PostExportHook>
  </SCexport>
```

------------------------
#### FilenameScheme ####

``` xml
  <FilenameScheme name="name">
    <Format>"export name format string, see replacement string below"</Format> 
    <Hook>"hook name"</Hook>
    <Hook>"another hook"</Hook>
  </FilenameScheme>
```

FilenameScheme describes the format of exported files.

**name** Label to display in GUI.  

**Format** File name format.  
**Hook** Name of hook to run after an export.--


------------------------ 
#### PostExportHook ####

``` xml
    <PostExportHook name="convertToPng">
        <Command>C:\Temp\createPNG.bat</Command>
        <Args>$exportDir\$fullExportName.$fileExtension</Args>
        <SupportedFileExtensions>pdf</SupportedFileExtensions>
    </PostExportHook>
```

**name** The name of the hook, this is the name to use in the Hook node of [FilenameScheme](#markdown-header-filenamescheme)

**Command** Command to run.  
**Args** Arguments to pass to the above command - **see replacement string below**   
**SupportedFileExtensions** Space separated list of file extensions to run this hook on.  

------------------------
#### XML Replacement Strings ####

The following replacement strings can be used in the "Args" node of PostExportHook and the "Format" node of FilenameScheme:      
* **$height**  
* **$width**  
* **$fullExportName**  
* **$fullExportPath**  
* **$exportDir**  
* **$pageSize**  
* **$projectNumber**  
* **$sheetDescription**  
* **$sheetNumber**  
* **$sheetRevision**  
* **$sheetRevisionDate**  
* **$sheetRevisionDescription**  

------------------------ 
#### Post Export Hooks Examples ####
------------------------

*Tag pdf files*

``` xml
    <!--
        Tag pdf's after export   
        requirements:
        ExifTool http://owl.phy.queensu.ca/~phil/exiftool/
    -->
    <PostExportHook name="tagPdf">
        <Command>C:\exiftool\exiftool.exe</Command>
        <Args>-Title="$fullExportName - $sheetDescription" -Author="Scott Carver Pty Ltd" -Subject="$projectNumber" $exportDir\$fullExportName.$fileExtension</Args>
        <SupportedFileExtensions>pdf</SupportedFileExtensions>
    </PostExportHook>
```

*Rename dwg exports only*

``` xml
   <!--simple hook to rename dwg files with a _DWG suffix-->
    <PostExportHook name="aconexDWGSuffix">
        <Command>cmd.exe</Command>
        <Args> /C RENAME "$exportDir\$fullExportName.$fileExtension" "$fullExportName_DWG.$fileExtension"</Args>
        <SupportedFileExtensions>dwg</SupportedFileExtensions>
    </PostExportHook>
    
```

*Watermark pdf exports*

``` xml
    <!--
        add a watermark to pdf's
        requires: https://www.pdflabs.com/tools/pdftk-server/
    -->
    <PostExportHook name="watermark">
        <Command>"C:\Program Files (x86)\PDFtk Server\bin\pdftk.exe"</Command>
        <Args> "$exportDir\$fullExportName.$fileExtension" background "$exportDir\watermark.pdf" output "$exportDir\$fullExportName-WM.$fileExtension"</Args>
        <SupportedFileExtensions>pdf</SupportedFileExtensions>
    </PostExportHook>
```

*Convert pdf export to png files*

``` xml
    <!--
        convert each exported pdf to a transparent png

        requirements:
            imagemagick http://imagemagick.sourceforge.net/http/www/archives.html
            ghostscript http://www.ghostscript.com/download/

        place the following text in a script called C:\Temp\createPNG.bat:

        convert -size 1920x1080 xc:white temp.png
        convert -transparent white temp.png canvas.png
        convert -fuzz 10%% -transparent white -density 300 -resize x1080 %1 temp.png
        composite -gravity center temp.png canvas.png %1.png
    -->
    <PostExportHook name="convertToPng">
        <Command>C:\Temp\createPNG.bat</Command>
        <Args>$exportDir\$fullExportName.$fileExtension</Args>
        <SupportedFileExtensions>pdf</SupportedFileExtensions>
    </PostExportHook>
```

------------------------ 
## Keyboard Shortcuts
------------------------ 

* A     Select all
* C     Clear current filter
* D     Use _DELIVERABLES  as export folder
* J      Move selected row down
* K     Move selected row up
* L     Select *Latest* revision only
* N     Select none
* O    Open Selected Sheet(s)
* P     Preliminary issue(date revision)
* Q    Quit
* S     Select current sheet only
* T     Tip of the day
* V     Verify selected sheets
* X     Start Export
* 0-9  Filter main view by sheet number
* ?     Help, show keyboard shortcuts (this dialog)
* /     Advanced search  


 