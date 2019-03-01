MIB tree displays Objects (OIDs) read in from MIB library files. MIB library is configured under Preferences.

Selecting an OID in the MIB tree will populate that object information in the OID info section below the MIB tree, including Module and MIB file OID definition comes from. To view the raw MIB file for a selected OID use menu item MIB->Open MIB file, or "Open MIB file" toolbar button. Raw file opens as text in the tab view, located to the right of the MIB tree.


Loading MIBs
MIBs are loaded in the order listed in Preferences.  Use the Object "File" field to see which Module and MIB file OID definition comes from.<br>
<br>
If present, MIB file load errors are reported in Log View. Level of output depends on Log Level set in Preferences. Errors are repoted in order MIB files are read in and is a good
way to troubleshoot MIB files, as well as load order.<br>
Having an error reported that a module could not be found does not necesseraly mean that
Module was not loaded. Applciation (libnetsnmp) attempts to adopt Modules at the end of reading in all MB files, ones it could not at MIB file read time.

<h3><a name="Search"></a>Search</h3>
Search field above the MIB Object tree is used to search for an Object by string of characters.
Search function uses libnetsnmp "find_oid_in_tree()" function which searches for "^Begins with<seach string>".<br>
Selecting an object from the list will highlight it in MIB Object Tree.<br>
Search results returned are limited to 512 entries.<br>
