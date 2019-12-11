# Database Structure

## Bird Data

The bird data database table consists of

* Bird ID (Increment)
* Bird Name (String)
* Bird Info (text)
* Bird Image Link (String)
* Found (Boolean Value)  
* Category (String)
* Status (String)

The initial database functions we will need is one to read the bird data in order to display on the page and also one that can toggle the "Found" Boolean next to each bird so that a user is able to toggle this when they find one

### Bird ID 
Incremental value for each bird, goes up-to 20.

### Bird Name
Maori name of bird if it is native, non-native name if introduced.

### Bird Info
This is a text, saving the information about a particular bird, to be displayed on the bird info page

### Bird Image
Link to bird image that will be saved within our files: public/images

### Found
This will toggle on and off linked to whether the user has pushed the 'found' button. The field type is boolean, but sqlite stores it as a 0 or a 1, rather than as true or false. 

### Category

Category of conservation, saved as a string and used for the conditional rendering of the conservation status string saved below.

### Status

This is the particular conservation status of each bird, to be displayed on the bird info page with the conditional rendering defined by the category schema above.

## Database Functions

There are 3 database functions we are using, to be called through an internal API call.

### GetBirds

This returns all of the bird data in an object to be rendered on each page.

### FoundBird

This updates the found status of each bird from false to true. This should return the Boolean value of 1.

### ResetBirds

This clears the found status of each bird which has already been found. Used to reset the game and returns the Boolean value of 0.
