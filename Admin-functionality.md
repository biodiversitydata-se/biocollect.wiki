# Activity verification
- can be enabled for a specific survey on Project page under Survey Settings by ALA, FC or project admin. By default it is false. The value responsible for this is a Boolean, projectActivity.adminVerification.
- all Activities have the field verificationStatus with possible values: 
  * not applicable (if projectActivity.adminVerification == false) 
  * not approved 
  * not verified 
  * under review 
  * approved
- unless an Activity is **approved** it should be accessible only to admins and the owner of the activity in all Data views (My records, All records, Project data)
- for non-admins/owner, unapproved records are not visible under Data/Map/Images tab. 
- FC, ALA and project admin can filter activities using verificationStatus value if verificationStatusFacet is enabled
- verificationStatusFacet can be enabled in hub settings under Facets tab
- verificationStatusFacet can be set to be seen only by admins (which only makes sense considering other users cannot see the unapproved activities anyway)
- the status of the activity is shown on the activity index page as a badge - green for approved and red for all else
- admins can choose not to show the status of the activity to the other users.