# Main Views

## Perching
Uses fetch function to call api route to call getBirds db function. 

## BirdInfo
Expects `info` and `name` to be passed down as props.

## BirdGrid
BirdGrid is a stateful component which consumes the api (get route `/`) via the `fetch` function.
It passes props to a child component BirdCircle as it maps over a returned array of bird objects.

```
{ birds:
       [ { bird_id: 9,
           name: 'California Quail',
           info: 'Quail like to eat seeds...',
           image: 'public/images/californiaquail.jpg/',
           found: false },] }

```


## BirdCircle
`child component`
displays a given bird object's `name` and `image`
