### Angular
***
The project runs on Angular 4

### Graphic Libraries
***
* [Angular Material](https://material.angular.io) => UI Components
* [Terada Covalent](https://teradata.github.io/covalent/#/) => Used for their layout engine (layout='row' etc..).

All the layouts in the app are powered by the flexbox layout engined ported by Terada.

To be able to use it, make sure that the angular-cli.json contains

 `"styles": [
  "../node_modules/@covalent/core/common/platform.scss"
]`

To see how to use it, [go here](https://material.angularjs.org/latest/layout/introduction)
* [Bootstrap 4.0](https://v4-alpha.getbootstrap.com/) => Used their [spacing classes](https://v4-alpha.getbootstrap.com/utilities/spacing/)
* [Font Awesome](http://fontawesome.io/) for icons

### JS Libraries
***
Occasional use of [Lodash](https://lodash.com/) is made for data manipulation