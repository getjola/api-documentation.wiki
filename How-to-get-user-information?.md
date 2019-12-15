> Note: This is a logged request. All requests sent will be logged. You agree to our terms of service when using this.

There are two types of user data. Public and Private.
Public data doesn't really require authentication as it does not send back any personal information.
However, if you are needing sensitive information - you'll have to provide some details. 

**Parameters:**
1. email (optional)
2. password (optional)
> Not optional if request private data!!

**URL:**
Private: `https://jola.gq/user?email=<email>&password=<password>`
> If none of these parameters are provided the API will return Invalid Credentials


Public: `https://jola.gq/public/user`

**Example Return Data:**
```json
{
   "grade" : "10",
   "zip" : "0000",
   "firstname" : "Mc",
   "lastname" : "Eggs",
   "bio" : "I am quite the eggster. Hire me and boost your egg sales!",
   "edu" : "Egg HighSchool"
}`
