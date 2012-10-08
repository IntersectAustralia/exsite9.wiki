## General Overview
ExSite9 is a tool designed to assist researchers to manage their project files and apply metadata to that content.


## Managing Projects (Create / Open / Edit / Export)
A Project is the highest level of organisation within ExSite9. Before a user can add files or folders they must first create a project. The project contains relevant details such as the __project owner__, __project description__, __collection type__, __project identifier__, __citation information__ etc. To create a project, you must complete the three mandatory fields (Project Name, Name & Email). The rest of the project details are optional. All data included in the project information will be included in any __submission packages__ generated from the project.

### Creating a project

The __create project__ feature can be accessed by the following method:

* From the ExSite9 File menu select __Project__ > __New__ > Enter values for the __3 mandatory fields__ (Project Name, Identifier, Email) > (Optional) Enter values for the __non-mandatory fields__ on the first and second screen > Select to either __create a new schema__ or __import an existing schema__  > Cick __Finish__  

### Opening a project

When you start up ExSite9 a project is not opened by default. The __open project__ feature can be accessed by the following method:

* From the ExSite9 File menu select __Project__ > __Open__ > Select a project from the list of existing projects > Click __Finish__  

### Editing a project

The __edit project__ feature can be accessed by either of the two following methods:

* Have an existing ExSite9 project open > From the ExSite9 File menu select __Project__ > __Edit__ > Change details as required > Click __Finish__  
* Have an existing ExSite9 project open > __Select the project__ in the left hand side > Right click on the project and __Edit__ > Change details as required > Click __Finish__  

### Exporting a project

Exsite9 projects will be exported as a XML file. If you wish to export your project details, you can do so by either of the following methods: 

* Have an existing ExSite9 project open > From the ExSite9 File menu select __Project__ > __Export__ > Select the location where you wish to save the file > Enter a name for exported project > Click __Save__  
* Have an existing ExSite9 project open > __Select the project__ in the left hand side > Right click on the project and __Export__ > Select the location where you wish to save the file > Enter a name for exported project > Click __Save__  

## Managing Schemas (Create Local / Import Existing / Export)
When creating or editing a project you will be asked on the 3rd screen of the wizard to either __create a local schema__ or to __import an existing schema__. The option you choose depends on whether you already have an existing schema you wish to use (e.g. provided by the repository to which you will submit your project), or whether you wish to create a new schema. 

Schemas are XML files which contain a structured list of possible metadata categories. These metadata categories will later be used to apply metadata to your project files and groups. Regardless of whether you import or create a new schema, you will be able to add new metadata categories. If you import an existing schema which has categories defined as __non-extensible__ you will not be able to modify these categories.

### Creating a __local__ schema
If you do not have an existing repository schema and wish to create a schema "on the fly" you can create a new schema using ExSite9. This will allow you to define metadata categories as described in the Metadata Categories section. ExSite9 will display the metadata categories and possible values (free-text or controlled vocabularies) in the metadata browser, and you can then apply these metadata values to your project files and groups. You can also export this schema for reuse by other users as described below.

To __create__ a schema:

When __creating__ a new project, on the 3rd screen of the __new project wizard__you can elect to create a local schema:
* Select the 1st option "Create a new schema" > Enter a value in the __Schema Name__ field > (Optional) Enter a value in the __Schema Description__ field > (Optional) Enter a value in the __Namespace URL__ field > Click __Finish__

When __editing__ an existing project, on the 3rd screen of the __edit project wizard__ you can elect to create a local schema:
* Select the 1st option "Edit a local schema" > Enter a value in the __Schema Name__ field > (Optional) Enter a value in the __Schema Description__ field > (Optional) Enter a value in the __Namespace URL__ field > Click __Finish__

### Importing an __existing__ schema 
If you have been provided with a schema that you need to adhere to, you can import a schema and use the metadata categories and formatting defined in that schema. ExSite9 will display the metadata categories and possible values (free-text or controlled vocabularies) in the metadata browser, and you can then apply these metadata values to your project files and groups.

To __import__ a local schema:

When __creating__ a new project, on the 3rd screen of the __edit project wizard__ you can elect to import a schema:
* Select the 2nd option "Import an existing schema" > Click the __browse__ button > Navigate to the location where the schema is stored > Click __OK__ > Click __Finish__

When __editing__ an existing project, on the 3rd screen of the __edit project wizard__  
* Select the 2nd option "Import an existing schema" > Click the __browse__ button > Navigate to the location where the schema is stored > Click __OK__ > Click __Finish__

Please be aware that if you import a new schema into an existing project the categories and metadata assigned to the files and groups will automatically be removed.

### Exporting a schema 
After creating a local schema, or modifying an imported schema, you may later wish to export that schema for reuse by other team members, or for use on another machine. You can easily do this using ExSite9.

The __export schema__ feature can be accessed by the following method:

* Have your project open in ExSite9 > From the ExSite9 File menu select __Metadata__ > __Schema__ > __Export__ > Select the location where you wish to save the file > Enter a name for the exported schema > Click __Save__  

## Managing Metadata (New / Edit / Delete)
Depending on whether you have imported an existing schema which has metadata categories and values defined, or if you have created a new schema (no categories defined), you may already have some metadata categories defined for your project. Regardless of whether you have categories defined already or not, you can always create new metadata categories.

### Metadata Category Types
There are two types of metadata categories that are used in Exsite9, and the usage depends on the type of metadata you wish to apply to your project files. The two types of categories are __controlled vocabularies__ and __free text_. For both types of categories, there is only 1 mandatory data field __category title__. 

### Defining Controlled Vocabulary Metadata Categories
These metadata categories are useful for predefined lists, e.g. list of language codes, list of countries etc. To create a controlled vocabulary, do the following

To create a __controlled vocabulary metadata category__, do the following

* Have your project open in ExSite9 > From the ExSite9 File menu select __Metadata__ > __New Category__ > Enter a __category title__ (e.g. Country) > (Optional) Enter a __category description__ > (Optional) Enter a __use__ > (Optional) Tick/Untick the checkbox for __inextensible__ > (Optional) Add __metadata values__ (e.g. Australia & New Zealand) > Cick __Finish__  

### Defining Free Text Metadata Categories
These metadata categories are useful for metadata categories where you do not know the values in advance, e.g. performers in a video, description of files etc. When defining free text metadata categories, you can create a simple free text field which will allow a user to enter one value for the field, or you can create a free text field with attributes which allows a user to enter multiple values for free text fields and define attributes for those values.

To create a __simple free text metadata category__, do the following

* Have your project open in ExSite9 > From the ExSite9 File menu select __Metadata__ > __New Category__ > Enter a __category title__ (e.g. Description) > (Optional) Enter a __category description__ > (Optional) Enter a __use__ > Click __Finish__  

Categories like this will result in XML similar to the example below:
`<Role>Johnny Example</Role>`
where "Role" is the category title and "Johnny Example" is the value assigned by the user.

To create a __free text with attributes metadata category__, do the following

* Have your project open in ExSite9 > From the ExSite9 File menu select __Metadata__ > __New Category__ > Enter a __category title__ (e.g. Agent) > (Optional) Enter a __category description__ > (Optional) Enter a __use__ > (Optional) Enter an __Attribute Name__ (e.g. role) > (Optional) Enter __attribute values__ (e.g. performer/author) > Click __Finish__  

Categories like this will result in XML similar to the example below:
`<Agent Role="Performer">Johnny Example</Agent>` where "Agent" is the category title, "Role" is the attribute name, "Performer" is the attribute value and "Johnny Example" is the free text value.

### Modifying existing Metadata Categories

You can modify existing categories by either of the two following methods:

* Select a metadata category in the metadata category browser > Click on the __edit__ icon (pen icon) 
*  From the ExSite9 File menu select __Metadata__ > __Edit Category__ > Select a category from the list of categories > Click __Finish__

### Deleting existing Metadata Categories

You can delete existing categories by either of the two following methods:

* Select a metadata category in the metadata category browser > Click on the __delete__ icon
*  From the ExSite9 File menu select __Metadata__ > __Delete Category__ > Select a category from the list of categories > Click the __delete__ button > Click __Finish__

### Defining Metadata Category tooltips
If you wish to assist users and provide information about what a metadata category was intended for, or how it should be used, you can provide this information when creating/editing a metadata category by entering a value in the __Category Description__ field. The information entered in this field will appear as a tooltip for that category.

### Defining Inextensible Metadata Categories
If you wish to create a controlled vocabulary and prevent users from later modifying the list of values for that category, you can elect to make that category __inextensible__. If you subsequently export the schema for reuse by other users, they will be prevented from modifying the list of values. This option is quite useful for implementing restrictions imposed by repositories (e.g. list of language codes)

## Applying Metadata to Data (Apply / Unapply)
Once you have created metadata categories, or imported a schema that contains metadata categories, you can begin applying metadata to your files and/or groups.

### Applying Metadata (Controlled Vocabulary Values)
* __To apply 1 controlled vocabulary value__: Select a file/group (or multiple files/groups) in the left hand side __Project View__ > Click on a __Metadata Title Description__ to expand that category > Click on one of buttons of controlled vocabulary values (e.g. Country=Australia)
* __To apply multiple controlled vocabulary values__: Select a file/group (or multiple files/groups) in the left hand side __Project View__ > Click on a __Metadata Title Description__ to expand that category > Click on multiple buttons of controlled vocabulary values (e.g. Country=Australia)

### Applying Metadata (Simple Freetext Values)
* __To apply 1 free text value__: Select a file/group (or multiple files/groups) in the left hand side __Project View__ > Click on a __Metadata Title Description__ to expand that category > Select the __free text field__ and enter a value > Click the __Apply__ button
* __To apply multiple free text values__: Select a file/group (or multiple files/groups) in the left hand side __Project View__ > Click on a __Metadata Title Description__ to expand that category > Select the __free text field__ and enter a value > Click the __Apply__ button > Click the "+" button to add a new free text field and repeat

### Applying Metadata (Freetext Values with Attributes)
* __To apply 1 free text with attribute value__: Select a file/group (or multiple files/groups) in the left hand side __Project View__ > Click on a __Metadata Title Description__ to expand that category > Select a __role__ from the dropdown list > Select the __free text field__ and enter a value > Click the __Apply__ button
* __To apply multiple free text with attribute values__: Select a file/group (or multiple files/groups) in the left hand side __Project View__ > Click on a __Metadata Title Description__ to expand that category > Select a __role__ from the dropdown list > Select the __free text field__ and enter a value > Click the __Apply__ button > Click the "+" button to add a new free text field and repeat


Please note that you cannot apply category metadata to the Project entity and to the "New Files" group.

### Unapplying Metadata (Controlled Vocabulary Values)
* Change to the __Project View__ > Select a file/group (or multiple thereof) from the left hand side > In the metadata browser view, click a __metadata category__ to expand it > __Click__ on an applied metadata value to __unapply__ the value from the file/group

## Managing Groups (Add / Rename / Delete / Create Group From)

Users can create groups within their project to more easily organise and structure files within a project. Groups are logical bandings of files and are meant to assist users to easily organise their files. Placing files within an ExSite9 group has no affect on the file location in the file system.

ExSite9 enables users to __add new groups__, __delete groups__, __rename groups__ and _create groups from other groups or files__ as needed.

### Accessing this feature

The __add group__ feature can be accessed by either of the two following methods:

* Select your project or a group > From the ExSite9 File menu select __Group__ > __New Group__ > Enter a name for the new group > Click __Finish__  
* Select your project or a group > Right click and select __New Group__ > Enter a name for the new group > Click __Finish__


The __delete group__ feature can be accessed by either of the two following methods:

* Select a group > From the ExSite9 File menu select __Group__ > __Delete Group__ > Click __OK__ on the warning message
* Select a group > Right click and select __Delete Group__ > Click __OK__ on the warning message 

The __rename group__ feature can be accessed by either of the two following methods:

* Select a group > From the ExSite9 File menu select __Group__ > __Rename Group__ > Enter the new name for the group > Click __OK__  
* Select a group > Right click and select __Rename Group__ > Enter the new name for the group > Click __OK__

The __create group from__ feature can be accessed by either of the two following methods:

* Select a file/group/multiple files+groups > From the Exsite9 File menu select __Group__ > __Create Group From__ > Enter the name of the new group > Click __OK__ 
* Select a file/group/multiple files+groups > Right click select __Create Group From__ > Enter the name of the new group > Click __OK__


## Import Folder Structure 
Users can create a grouping hierarchy within their projects by using the __New Group__ feature. Alternatively if users wish to import an existing grouping hierarchy they can do so. 

### Accessing this feature

Users can __import a folder structure__ by doing the following:

* From the ExSite9 File menu select: __Folders__ > __Import Folder Structure__ > Select the folder to be imported add from file explorer > Click the __OK__ button 

This will create a grouping hierarchy identical to the one the user selected. The folder selected will be added to the __watched folder list__ for monitoring. The files within the group (and any subgroups) will be added to the imported group.

## Managing Submission Packages (Define / Edit / Delete)
Users can create __Submissions packages__ to gather all their files, groups, project metadata and file metadata into a compressed ZIP file. This submission package file can be later submitted to a repository for ingest (e.g. RDA), or can simply be used to backup files periodically. 

### Accessing this feature

Users can __define a submission package__ by either of the following methods:

* From the ExSite9 File menu select: __Submission Package__ > __Define Submission Package__  > Enter a __name__ for the submission package > (Optional) Enter a __description__ for the submission package > Click __Next__ > Select the __files and/or groups__ you wish to include >  Click __Finish__
* Change to the __Submissison Package View__ > Select the __project__ from the left hand side > Right click and select __Define Submission Package__  > Enter a __name__ for the submission package > (Optional) Enter a __description__ for the submission package > Click __Next__ > Select the __files and/or groups__ you wish to include >  Click __Finish__

Users can __edit a submission package__ by either of the following methods:

* Change to the __Submissison Package View__ > From the ExSite9 File menu select __Submission Package__ > __Edit Submission Package__  > Change details as required > Click __Finish__
* Change to the __Submissison Package View__ > Right click on an existing submission package > Click __Edit Submission Package__ > Change details as required > Click __Finish__

Users can __delete a submission package__ by either of the following methods:

* Change to the __Submissison Package View__ > Select the __submission package__ from the left hand side > From the ExSite9 File menu select __Submission Package__ > __Delete Submission Package__  > Click __OK__ on the warning message
* Change to the __Submissison Package View__ > Select the __project__ from the left hand side > Right click and select __Delete Submission Package__  > Click __OK__ on the warning message

## Exporting Submission Packages (Export XML / Export Submission Package)
Once you have created a submission package in ExSite9, you can then export that Submission package to get a __glimpse in time__ version of that Submission Package. Note that as you change files in your project (e.g. add/remove files to project folders or apply/unapply metadata), the Submission Package will be updated. To get a __fixed point in time__ copy of your data, you will need to export that Submission Package, as the contents may otherwise change over time.

Alternatively, if users wish to only export the submission package metadata they can select to __export XML__ which will only export the XML describing the submission package, but not the files themselves.

Users can __export a submission package__ by either of the following methods:

* Change to the __Submissison Package View__ > Select the __submission package__ from the left hand side > From the ExSite9 File menu select __Export ZIP__ > Enter a __location__ where the ZIP will be stored > (Optional) Modify the __file name__ of the ZIP file > Click __Save__
* Change to the __Submissison Package View__ > Select the __submission package__ from the left hand side > Right click and select __Export ZIP__  > Enter a __location__ where the ZIP will be stored > (Optional) Modify the __file name__ of the ZIP file > Click __Save__

Users can __export a submission package XML file__ by either of the following methods:

* Change to the __Submissison Package View__ > Select the __submission package__ from the left hand side > From the ExSite9 File menu select __Export XML__ > Enter a __location__ where the XML will be stored > (Optional) Modify the __file name__ of the XML file > Click __Save__
* Change to the __Submissison Package View__ > Select the __submission package__ from the left hand side > Right click and select __Export XML__  > Enter a __location__ where the XML will be stored > (Optional) Modify the __file name__ of the XML file > Click __Save__


## Watched Folders  (Add / Remove)
ExSite9 monitors files within the file system by means of a __Watched Folders__ list. If a user adds a folder to the Watched Folders list, ExSite9 will then monitor the watched folder and any subfolders of that folder. All files from that folder and any subfolders will be added to the __New Files__ group. 

All files in Watched Folders will be added to the __New Files__ Group in ExSite9. From there, users can move the files into their project and and groups in that project. Once the files have been added to the project, users can then apply metadata to the files.

If changes are made to files within watched folders (e.g. add file, rename file, delete file, move file), ExSite9 will update the file details:
* If a user __adds__ a file to a watched folder --> ExSite9 will add the file to the __new files__ folder tooltip denoting that it has __no metadata associated__
* If a user __deletes__ a file from a watched folder --> ExSite9 will show the file with a red X mark indicating it is missing, and a tooltip denoting that the __file is missing__
* If a user __renames__ a file (e.g. file1.txt renamed file2.txt) in a watched folder --> ExSite9 will show the old file (e.g. file1.txt) with a red X mark indicating it is missing, and a tooltip denoting that the __file is missing__. The renamed file will appear as a new file in the __New Files__ group. 
* If a user __moves__ a file (e.g. C:\WatchedFolder1\file1.txt moved to C:\WatchedFolder2\file1.txt) to another watched folder --> ExSite9 will show the old file (e.g. C:\WatchedFolder1\file1.txt) with a red X mark indicating it is missing, and a tooltip denoting that the __file is missing__. The moved file (e.g. C:\WatchedFolder2\file1.txt) will appear as a new file in the __New Files__ group. 

### Accessing this feature

Users can __add folders__ from the Watched Folders list by doing the following:

* From the ExSite9 File menu select: __Folders__ > __Add Watched Folders__ > Select the folder you wish to add from file explorer > Click the __OK__ button 

Users can __remove folders__ from the Watched Folders list by doing the following:

* From the ExSite9 File menu select: __Folders__ > __Edit Watched Folders__ > Select the folder you wish to remove from the left hand side > Click the __Remove__ button > Click the __Yes__ button on the "Remove Folder" warning message > Click the __Finish__ button 

Please note if you remove folders from the Watched Folders list it will also remove all the files and associated metadata that belongs to the files within that folder.

Users can __rename__ or __move__ files in watched folders. To resolve the issue of a __Missing File__ point ExSite9 to the new file location by doing the following:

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

## ExSite9 Preferences
You can define the refresh rate (in minutes) for how often ExSite9 will check your __watched folders__ for file changes. The default setting for this is 0 minutes. 

### Accessing this feature
The __preferences__ feature can be accessed by doing the following:

* From the ExSite9 File menu select: __Files__ > __Preferences__ > Enter a value (minutes) in the __Refresh Interval__ field > Click __OK__
 