## Managing Projects (Add / Edit)
A Project is the highest level of organisation within ExSite9. Before a user can add files or folders they must first create a project. The project contains relevant details such as the __project owner__, __project description__, __collection type__, __project identifier__, __citation information__ etc. To create a project, you must complete the three mandatory fields (Project Name, Name & Email). The rest of the project details are optional. All data included in the project information will be included in any __submission packages__ generated from the project.

### Creating a local schema for a project

### Importing an existing schema to a project

## Managing Groups (Add / Rename / Delete / Create Group From)

Users can create groups within their project to more easily organise and structure files within a project. Groups are logical bandings of files and are meant to assist users to easily organise their files. Placing files within an ExSite9 group has no affect on the file location in the file system.

ExSite9 enables users to __add new groups__, __delete groups__, __rename groups__ and _create groups from other groups or files__ as needed.

### Accessing this feature

The __add group__ feature can be accessed by either of the two following methods:

* Select your project or a group > From the ExSite9 File menu select __Group__ > __New Group__ > Enter a name for the new group > Cick __Finish__  
* Select your project or a group > Right click and select __New Group__ > Enter a name for the new group > Cick __Finish__

The __delete group__ feature can be accessed by either of the two following methods:

* Select a group > From the ExSite9 File menu select __Group__ > __Delete Group__ > Cick __OK__ on the warning message
* Select a group > Right click and select __Delete Group__ > Cick __OK__ on the warning message 

The __rename group__ feature can be accessed by either of the two following methods:

* Select a group > From the ExSite9 File menu select __Group__ > __Rename Group__ > Enter the new name for the group > Cick __OK__  
* Select a group > Right click and select __Rename Group__ > Enter the new name for the group > Click __OK__

The __create group from__ feature can be accessed by either of the two following methods:

* Select a file/group/multiple files+groups > From the Exsite9 File menu select __Group__ > __Create Group From__ > Enter the name of the new group > Cick __OK__ 
* Select a file/group/multiple files+groups > Right click select __Create Group From__ > Enter the name of the new group > Cick __OK__


## Import Folder Structure 
Users can create a grouping hierarchy within their projects by using the __New Group__ feature. Alternatively if users wish to import an existing grouping hierarchy they can do so. 

### Accessing this feature

Users can __import a folder structure__ by doing the following:

* From the ExSite9 File menu select: __Folders__ > __Import Folder Structure__ > Select the folder to be imported add from file explorer > Click the __OK__ button 

This will create a grouping hierarchy identical to the one the user selected. The folder selected will be added to the __watched folder list__ for monitoring. The files within the group (and any subgroups) will be added to the imported group.

## Watched Folders  (Add / Remove)
ExSite9 montitors files within the file system by means of a __Watched Folders__ list. If a user adds a folder to the Watched Folders list, ExSite9 will then monitor the watched folder and any subfolders of that folder. All files from that folder and any subfolders will be added to the __New Files__ group. 

All files in Watched Folders will be added to the __New Files__ Group in ExSite9. From there, users can move the files into their project and and groups in that project. Once the files have been added to the project, users can then apply metadata to the files.

If changes are made to files within watched folders (e.g. add file, rename file, delete file, move file), ExSite9 will update the file details:
* If a user __adds__ a file to a watched folder --> ExSite9 will add the file to the __new files__ folder tooltip denoting that it has __no metadata associated__
* If a user __deletes__ a file from a watched folder --> ExSite9 will show the file with a red X mark indicating it is missing, and a tooltip denoting that the __file is missing__
* If a user __renames__ a file (e.g. file1.txt renamed file2.txt) in a watched folder --> ExSite9 will show the old file (e.g. file1.txt) with a red X mark indicating it is missing, and a tooltip denoting that the __file is missing__. The renamed file will appear as a new file in the __New Files__ group. 
* If a user __moves__ a file (e.g. C:\WatchedFolder1\file1.txt moved to C:\WatchedFolder1\file2.txt) to another watched folder --> ExSite9 will show the old file (e.g. C:\WatchedFolder1\file1.txt) with a red X mark indicating it is missing, and a tooltip denoting that the __file is missing__. The moved file (e.g. C:\WatchedFolder1\file2.txt) will appear as a new file in the __New Files__ group. 

### Accessing this feature

Users can __add folders__ from the Watched Folders list by doing the following:

* From the ExSite9 File menu select: __Folders__ > __Add Watched Folders__ > Select the folder you wish to add from file explorer > Click the __OK__ button 

Users can __remove folders__ from the Watched Folders list by doing the following:

* From the ExSite9 File menu select: __Folders__ > __Edit Watched Folders__ > Select the folder you wish to remove from the left hand side > Click the __Remove__ button > Click the __Yes__ button on the "Remove Folder" warning message > Click the __Finish__ button 

Users can __rename__ or __move__ files in watched folders. To resolve the issue of a __Missing File__ point ExSite9 to new file location by doing the following:

* Select the old file (e.g. file1.txt) with a red X mark and right click > Select __Find Missing File__ > Select the new file (e.g. file2.txt) and click __Open__ > Click on __OK__ for the warning message that appears


## Sorting Files
The sort feature enables users to sort files within a group according to four possible __sort types__. The user must select a __sort order__ of either ascending or descending, for any of these sort types. The four __sort types__ are:

* __Name__ - this will sort files according to the file names
* __Size__ - this will sort files according to the size of the files in MB
* __Type__ - this will sort files according to the file type of files (e.g. all .jpg files will be grouped together)
* __Modification Date__ - this will sort files according to the last time the files were modified in the file system (i.e. not from within ExSite9)

The sort feature works across subgroups also, so running a search on a top level group, will cause all files within that group, and any subgroups to be ordered according to the search order selected.

### Accessing this feature

The __sort__ feature can be accessed by either of the two following methods:

1. From the ExSite9 File menu select: __Group__ > __Sort Files By__ > _Sort Type_ > _Sort Order_  __--OR--__
1. Right click on any group and select: __Sort Files By__ > _Sort Type_ > _Sort Order_ (Ascending or Descending)

## Searching Metadata
The search feature enables users to run a search across their current project for an instance of the search term that has been assigned as metadata to their files/groups. The user can expand/restrict the search further by selecting one of these 5 options from the "Search In" dropdown:

* __All Fields__ - this looks for the search term in all metadata categories Titles, Values & Attributes
* __Metadata Category Name__ - this restricts the search to only look for the search term in metadata category Titles
* __Metadata Value__ - this restricts the search to only look for the search term in metadata category Values
* __Freetext Metadata Value__ - this restricts the search to only look for the search term in freetext metadata category Values
* __Metadata Attribute__ - this restricts the search to only look for the search term in freetext metadata category Attributes 

### Accessing this feature
The __search__ feature can be accessed by doing the following:

* From the ExSite9 File menu select: __Project__ > __Search__ > Enter a __Search Term__ > Select from the dropdown of items for __Search In__ > Click __Finish__