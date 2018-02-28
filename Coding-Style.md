Some guidelines to cover discussions we have had as a team and record the outcomes of those as a helpful reference for ourselves and future team members.

## Aleph UI

## JavaScript

* We are using standard 2 space indentation for JavaScript and CSS/SCSS.
* We use PascalCase for JavaScript class names and camelCase for JavaScript function names.
* We are using semicolons on line endings.

Running `npm start` locally spits out linter warnings which should be resolved before pushing changes to master / merging.

This is generally helpful rather than annoying. It's not very strict - it doesn't care about formatting or naming conventions - but will flag unused imports or variable names and checks that are not sufficient strict or that might be ambiguous.

Our JavaScript files all have the extension `.jsx` and (if they use custom styles) an adjacent corresponding `.scss` file.

e.g. 

* `SearchScreen/SearchScreen.jsx`
* `SearchScreen/SearchScreen.scss`
* `components/Toolbar.jsx`
* `components/Toolbar.scss`

The SCSS files are compiled to .css files automatically and imported into JavaScript with `import 'SearchScreen.css';`

NB: This two-step is not ideal but a limitation of `create-react-app` as we can't configure webpack to allow us to import SASS files directly unless we eject from create-react-app, which is somewhat drastic.

## CSS

Our preferred format for CSS classes is **dash-case**

```
.button-clear {
  /* style */  
}
```

We use [Blueprint 2.0](http://blueprintjs.com/docs/v2) which provides a useful reference point for CSS class naming conventions.

## Scoped CSS

Our SCSS files should contain a top level class that matches the name of the component they are scoped to (i.e. defined in **PascalCase**) and that class name should be used to wrap the contents of that component in the JSX.

PascalCase is the convention for class names in JavaScript and using the same class name to scope our CSS makes it easy to see how they relate. It also allows us to effectively have scoped CSS (even if it's not automatically / strictly scoped).

All other CSS classes should follow the more common dash-case convention (used in Blueprint, Bootstrap and most CSS libraries).

You can refer to `app/variables.scss` to import Aleph specific or Blueprint variables.

#### Example SearchScreen.scss

### 
```
@import "src/app/variables.scss";

.SearchScreen {
  .button-clear {
    /* style */
  }

  .search-input {
    /* style */
  }
}
```

### CSS cleanup

We currently have a mix of dash-case, snake_case, camelCase and PascalCase in CSS.

### 
```
.SearchScreen {
  .foo-bar { }
  .foo_bar { }
  .fooBar { }
  .FooBar { }
}
```

If you run into these while working on a component, please refactor them to use dash-case as you go.