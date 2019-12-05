# Database Structure

## Bird Data

The bird data database table consists of

* Bird ID (Increment)
* Bird Name (String)
* Bird Info (String)
* Bird Image Link (String)
* Found (Boolean Value)  

The initial database functions we will need is one to read the bird data in order to display on the page and also one that can toggle the "Found" Boolean next to each bird so that a user is able to toggle this when they find one

### Bird Name
Maori name of bird if it is native, non-native name if introduced.

### Bird Info
55-60 words that covers some feeding facts, where they're found, any other kid friendly interesting fact.

### Bird Image
Link to bird image that will be saved within our files: public/images

### Found
This will toggle on and off linked to whether the user has pushed the 'found' button