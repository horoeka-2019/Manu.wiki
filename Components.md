# Main Views

## Perching
Uses fetch function to call api route to call getBirds db function. 

Contained within Perching are the following components:

### BirdGrid
BirdGrid is a stateful component which consumes the api (get route `/`) via the `fetch` function.
It passes props to a child component BirdCircle as it maps over a returned array of bird objects.

### BirdCircle
`child component`
displays a given bird object's `name` and `image`

### BirdHeader
BirdHeader is used across the entire app, the standard header.

### MainFooter
This is the main footer containing the count of the birds caught and also has the button linking to the instructions page. 

## Bird Profile
This is the page which contains the image of the bird, as well as where the user is able to change the status of the bird to found. 

Components included within this are:

### Bird Info Button
Custom styling associated with the bird info button

### Bird Profile Title 
The title to feed into the bird profile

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

