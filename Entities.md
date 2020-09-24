### Hub
- defines the skins for the project and layout of all pages, including what filters are applied for filtering records, what columns are displayed in overview tables, like the one in ALL DATA 
- defines what programs can participate in it, therefore also what templates will be available
- can have multiple organizations and projects saved
- stored in “hub” collection in ecodata db
### Program
### Project
- hosted by one organization, can have multiple admins and many surveys
- stored in ecodata db in “project” collection
- has projectType property that is related to a hub, eg. "citizenScience" 
### Survey / Project Activity
