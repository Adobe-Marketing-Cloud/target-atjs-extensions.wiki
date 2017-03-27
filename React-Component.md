**React Component** extension for at.js library exposes a React Component that acts as a container for offers delivered by **at.js**.  

## Important notes
  1. The current version of the component is to be used only on the **client-side**. Support for **server-side** rendering will be provided in a future release;
  1. Only offers created in the Form-based Composer are supported, there is no support yet for visual offers created in VEC (Visual Experience Composer)

## Prerequisites 
  1. AT.js library
  1. React and React-dom libraries 

## Integration Instructions
  1. Include **at.js**;
  1. Choose an appropriate [extension distribution](https://github.com/Adobe-Marketing-Cloud/target-atjs-extensions/tree/master/react/component/dist) and include it;
  1. In your React app, initialize the Mbox component like this:
``` javascript
var Mbox = adobe.target.ext.react.createMboxComponent(options);
```
  1. And include it in your app components' _onRender()_ methods like this:
``` javascript
onRender: function () {
  return (
    <div>(...)
      <Mbox>
        Default content.
      </Mbox>
    (...)</div>
  );
}
```
  1. The content enclosed by the Mbox component will be hidden initially, and later will be either made visible (in case of an issue with offer fetching/applying) or replaced with fetched Target offers (on successful offer retrieval).

## Options
The component can be configured by passing **at.js** `options` either at the moment of its creation or dynamically at app runtime, by passing new component props via the component's element attributes.  
This way, new content can be fetched and applied once a parent component updates the Mbox component's props by passing it new or updated data attributes.
For more details, [check out the extension README](https://github.com/Adobe-Marketing-Cloud/target-atjs-extensions/tree/master/react/component) and see the [demos](#Demos) in action.

## ES6 Module

The component is also available as a ES6 **.JSX** module (`at-react-component-wp-X.X.X.jsx`), to be composed into React apps already making use of transpiling/bundling tools, such as [Babel](https://babeljs.io/) and [Webpack](https://webpack.github.io).  

## Demos 
[Simple React Component Example](http://adobe-marketing-cloud.github.io/target-atjs-extensions/examples/react/react_component_demo.html)  
[Full-blown React SPA Example](http://adobe-marketing-cloud.github.io/target-atjs-extensions/react-recs-demo/)