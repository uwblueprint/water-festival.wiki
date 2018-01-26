# Water Festival Style Guide
This is the style guide you should be following when developing on this code base.  Failure to do so will result in DISASTROUS consequences!!

_This guide is inspired by [Airbnb's style guide](https://github.com/airbnb/javascript/tree/master/react)._

# Table of Contents
1. [General](#general)
2. [Tabs vs Spaces](#tabs-vs-spaces)
3. [Naming](#naming)
4. [Importing & Exporting](#importing--exporting)
5. [Props](#props)

## General
- One React component per file

## Tabs vs Spaces
- We will use tabs of 2 spaces for each indent
- Configure this in the settings of your IDE

## Naming
- Naming files: Use PascalCase
```JavaScript
myclass.js // bad
myClass.js // bad
MyClass.js // good
```
- Naming components: Use the same name as file

## Importing & Exporting
- When exporting a component, use `export default`
```JavaScript
export const class MyClass extends React.Component {}    // bad
export default class MyClass extends React.Component {}  // good
```
- When importing a component, do `import MyClass from '/path/to/MyClass'` and avoid braces (should not be necessary if following one component per file rule)
```JavaScript
import { MyClass } from '/path/to/MyClass'   // bad
import MyClass from '/path/to/MyClass'       // good
```

## Props
- Each React component should have its `propTypes` defined
- Each prop should be required, if not, a corresponding `defaultProps` should be given
```JavaScript
class MyClass extends React.Component {}
MyClass.propTypes = {
  name: PropTypes.string.isRequired,
  age: PropTypes.number.isRequired,
  race: PropTypes.string
}
MyClass.defaultProps = {
  race: "Human"
}
```