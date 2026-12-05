⚠️ This is the backend of the project, so the utility of this aspect of the project is not possible without the frontend repository which utilizes these aspects properly for the site application. Both will be listed on the 6th milestone report. 

# Functions for the Backend: 

These lambda functions are used to initially create, verify and modify the information of a user in the FIT application. The following is a order for how the functions cohesively work together in order to properly manage the data that is input into the site. All of these functions have a document going into their specific structure and describing :

**Create user:**
This function recieves a username made by the user and prompts for information that is essential for the account of the user for the site. This username is then used to return the proper account. This function uses S3 buckets in order to store the files and uses `schema` in order to authenticate these files. 

**Getuserinfo:**
Retrieves the information of the file when requested for the specific username of the user. It utilizes the same authentication as the first function.

**UpdateUserInfo:**
Takes the info from the user's file and inspects the plan and data of the file to see if it matches (must match due to the previous functions' requirements for data saving). The body and data are updated according to the format and returned to the S3 bucket.

## Create/Delete/Update Entry functions: 

**Weight:**
Introduces a new entry for the body of the file given to a user revolving around the information of the user's weight that would be used to assist them on the site. This entry can be repeatedly made and depending on the desire of the user, can be deleted based on the specific entry. The update function serves as a placeholder for future alternatives (specifically a progress bar that helps with weight loss). Otherwise, It helps as a stand-in weight tracker for the user profile.

**Height:** 
Similar to the previous entry, a height entry can be repeatedly within the user profile. These can serve as change points for the users and can be deleted based on their choice.

**Dietary:** 
Takes the diet information of the users, allows them to make adjustments and deletes any enties existing in the system that they want removed.

**Workout:**
This function serves as a higher priority for the project scope as a whole and is used to track the weight, equipment/exersize, and the repetition of the activity. This is a good placeholder for future alternatives that can progress automatically and modify the user data based on notification and request.

All of the functions in this section have a similar format check to those in the first section. Requiring the format of the entry to match a specific criteria before being saved into the database.
