# Grommet docs
- Main page: https://v2.grommet.io/
- Tutorial guide: https://github.com/grommet/grommet-starter-existing-app
- Component reference: https://v2.grommet.io/components

# Importing
After running `npm i` you will have all necessary pieces for using grommet. 
To use grommet within a component, you need to have this line:
`import { Grommet } from 'grommet'`
And then use <Grommet><Grommet/> to wrap the elements inside your component, replacing where there would otherwise be <React.Fragment> </React.Fragment>.

# Theme
Eventually we'll work out how to put the theme in a single file, which should mean all of our css sits in an object which grommet will use for the theme of the <Grommet> element at the top level in App.jsx

# Grid
Grommet uses css-grid under the hood. This means that for every component which is a view, you should wrap all child elements + components with a <Grid></Grid>, for which you can then specify the sizes of the rows and columns you want your view to have. Consult docs here https://v2.grommet.io/grid
