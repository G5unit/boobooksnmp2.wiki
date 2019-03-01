MIB tree displays Objects (OIDs) read in from MIB library files. MIB library is configured under Preferences.

Selecting an OID in the MIB tree will populate that object information in the OID info section below the MIB tree, including Module and MIB file OID definition comes from. To view the raw MIB file for a selected OID use menu item MIB->Open MIB file, or "Open MIB file" toolbar button. Raw file opens as text in the tab view, located to the right of the MIB tree.

#### Search
Search field above the MIB tree is used to search for an OID by string of characters.
Search function uses libnetsnmp "find_oid_in_tree()" function which searches for OIDs whose name begins with specified search string.

Search results returned are limited to 512 entries as User Interface performance degrades rapidly with larger search sets.

Selecting an object from the search results list will highlight it in MIB tree.
