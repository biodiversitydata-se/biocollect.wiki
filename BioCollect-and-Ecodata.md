Ecodata being the back-end for BioCollect has to be configured first. It bares responsibility for adding new programs, activities and form templates for surveys. The tools for these modifications can be accessed through {serverName}/ecodata/admin/tools.

The process can be described in the following steps:

1. Select  EDIT NEW ACTIVITY FORM DEFINITION from the left hand menu and ADD NEW. The section in grey describes the activity. An activity can have multiple survey forms. They are defined in the green section and are a starter for any form template for any surveys. 
Ticking the boxes for “Supports sites” and “Supports photo points” will create additional sections in the survey on default, they will appear underneath the form that you define in the next step. Otherwise the form will show broken without an error.  


2. Create an activity form, eg. a survey.
The previous step creates an empty JSON form template that can be edited in EDIT ACTIVITY FORM TEMPLATES. The template has a “modelName” key with a value corresponding to the name defined in the previous step. This document defines what data types can be used, what fields are available and how they are displayed. See examples in /ecodata/models. It has two arrays: data model and view model. The field ‘name’ defined in data model corresponds to the ‘source’ in view model. 
In order for an Output to be converted successfully into one or more Records, the following rules MUST be met:
 * <ol>
 *     <li>The Output metadata (i.e. the dataModel.json file) must have '"record": true' at the top level
 *     <li>Each dataModel item must have a dataType defined (this includes columns within a list model)
 *     <li>Each dataModel that needs to be mapped to a Darwin Core field must have '"dwcAttribute": "[attribute name]"' defined
 * </ol>


Click on the green “save” button and then the “Publish form” button.

The value for  the key “modelName” doesn’t necessarily correspond to the modelName in the JSON template in ecodata/models directory → these models are never used?

The form is saved in activityForm collection in Ecodata database. The “modelName” is under sections.template.modelName.  

3. Create or edit a program.
Survey templates belong to activitites but activities belong to programs. To make the new activity and forms available, open PROGRAM MODEL. Edit an existing one or create a new one.    

 
To edit a program, click on the name to open more options:

Click on the text “Activities (n selected)” and in the list tick the activities to be added. The program definition is saved in /ecodata/models/programs-model-dateOfCreation.json (not saved in the database under “program” collection).
Save the program configuration. 
4. Clear metadata

Open Tools tab and click on Clear metadata to be able to see the changes in BioCollect.  