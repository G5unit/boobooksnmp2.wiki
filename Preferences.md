Preferences are shown in a Tabbed View. All settings are saved and applied
automatically upon change, there is no save button.
#### Query Table Time Field Format
Specifies the format for time display in the Query Results tabs.
Format is per http://unicode.org/reports/tr35/tr35-6.html#Date_Format_Patterns , default is: M/d/yy HH:mm:ss .

#### MIB Library
Boobooksnmp2 application runs on macOS in a sandbox(container), and as such has limited access to user files. For this reason MIB files are added to boobooksnmp2 MIB library, application copies these files into a location that boobooksnmp2 has access to. This location is designated by OSX user interface rules and is ~/Library/Containers/com.2martians.boobooksnmp2/Data/Library/Application Support . You should not manually add or remove files from this directory as that does not impact boobooksnmp2 library state. If file from this location is manually removed booboksnmp2 application will not be aware of this and will error when trying to load that MIB file.

You add MIB files to Boobooksnmp2 MIB library, and select which ones you want loaded by into MIB Tree. This enables us to have multiple versions of MIB files, and choose which ones are loaded. If you make changes to selection of files to be loaded into MIB tree, use the menu item MIB->Reload MIB Tree, or "Reload Tree" toolbar icon to reload the MIB tree so changes made take effect.

Use drag and drop to sort MIB files library. Order in which files are listed here is the order MIB files are read in by libnetsnmp. 

Per libnetsnmp behavior, last file read in that defines a SNMP Module replaces any previous Module definition loaded.

If present, MIB file load errors are reported in Log View. Level of output depends on Log Level set in Preferences. Errors are reproted in order MIB files are read in and is a good
way to troubleshoot MIB files, as well as load order.
* Log View is not shown by default, and can be access via menu item View->Open Log Tab, or corresponding toolbar button. Boobooksnmp2 suppresses load error reporting when application starts and does the initial load of MIB library. To view any errors, open a Log view tab, and reload the tree. This will display all errors reported during load time, per the error level reporting setting.

Having an error reported that "module could not be found" does not necessarily mean module was not loaded. boobooksnmp2 application, via libnetsnmp, attempts to adopt (orphaned) modules at the end of reading in all MIB files.