Preferences are shown in a Tabbed View. All settings are saved and applied
automatically upon change, there is no save button.
#### Query Table Time Field Format
Specifies the format for time display in the Query Results tabs.
Format is per http://unicode.org/reports/tr35/tr35-6.html#Date_Format_Patterns , default is: M/d/yy HH:mm:ss .

#### MIB Library
Boobooksnmp2 application runs on macOS in a sandbox(container), and as such has limited access to user files. For this reason MIB files are added to boobooksnmp2 MIB library, application copies these files into a location that boobooksnmp2 has access to. This location is designated by OSX user interface rules and is ~/Library/Containers/com.2martians.boobooksnmp2/Data/Library/Application Support . You should not manually add or remove files from this directory as that does not impact boobooksnmp2 library state. If file from this location is manually removed booboksnmp2 application will not be aware of this and will error when trying to load that MIB file.

You add MIB files to Boobooksnmp2 MIB library, and select which ones you want loaded by into MIB Tree. This enables us to have multiple versions of MIB files, and choose which ones are loaded. If you make changes to selection of files to be loaded into MIB tree, use the menu item MIB->Reload MIB Tree, or "Reload Tree" toolbar icon to reload the MIB tree so changes made take effect.

Use drag and drop to sort MIB files library. Order in which files are listed here is the order MIB files are read in by libnetsnmp. libnetsnmp is smart enough to detect when an object is being loaded into the tree that does not have a parent definition. These parentless objects (actually the whole MIB file object definition was found in) are queued to be re-read at the end, in case the parent object definition is read in later during loading/parsing MIB files process. One could certainly sort the order files are loaded and avoid numerous errors reported at load time.

Per libnetsnmp behavior, last file read in that defines a SNMP Module replaces any previous Module definition loaded.
