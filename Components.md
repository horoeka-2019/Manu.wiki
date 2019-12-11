# Main Views

## Perching
Uses fetch function to call api route to call getBirds db function. 

Contained within Perching are the following components:

### BirdGrid
This component accepts the bird data as props and then maps over them and passes them down to BirdCircle to be rendered

### BirdCircle
Accepts the data relating to a single bird and then renders each of the circles to appear in the grid. 

### BirdHeader
BirdHeader is used across the entire app, the standard header.

### MainFooter
This is the main footer containing the count of the birds caught and also has the button linking to the instructions page. It also has condition rendering to change the message if only a single bird has been found so that the grammar is correct.

## Bird Profile
This component also accepts the bird data as props and then passes it down to its child components to render. It also contains the found button and all the conditional rendering for that to change the colour and link status if the bird has already been found. It also renders the image and title of each bird.

Components included within this are:

### Bird Info Button
Custom styling associated with the bird info button

### Bird Profile Title 
Accepts the bird name as props and then renders it with specific formatting.

## BirdInfo
Accepts the props and feeds them down to the child components, 
Components included within this are:

### Bird Info Text
Renders the specific data relating to that bird.

## Scroll to top component 
A standard component from react, used to make sure that each page begins at the top.

## Data Example 
An Example of the way our data is as below, the array should have a length of 20 as that is how many birds we should have.
```
{ birds:
       [ { bird_id: 9,
           name: 'California Quail',
           info: 'Quail like to eat seeds...',
           image: 'public/images/californiaquail.jpg/',
           found: false },] }

```

