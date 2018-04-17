##### Create filters values actions

```bash
nano ./src/actions/filtersValues.js
```

```javascript
import { SET_FILTER_VALUE } from './types';

export const setFilterValue = (name, value) => (
  {
    type: SET_FILTER_VALUE,
    payload: {
      name,
      value,
    },
  }
);
```

##### Create filters values reducers

```bash
nano ./src/reducers/filtersValues.js
```

```javascript
import { SET_FILTER_VALUE } from '../actions/types';

const INITIAL_STATE = {
  make: '',
  model: '',
  color: '',
};

export default (state = INITIAL_STATE, action) => {
  switch (action.type) {
    case SET_FILTER_VALUE: {
      const { name, value } = action.payload;
      const newState = {
        ...state,
        [name]: value,
      };
      if (name === 'make') {
        newState.model = INITIAL_STATE.model;
      }
      return newState;
    }
    default:
      return state;
  }
};
```

##### Combine filters values reducers

```bash
nano ./src/reducers/index.js
```

```diff
import { combineReducers } from 'redux';
import filters from './filters';
+ import filtersValues from './filtersValues';
import vehicles from './vehicles';

export default combineReducers({
  filters,
+ filtersValues,
  vehicles,
});
```

##### Connect filters to filters values Redux

```bash
nano ./src/components/Filters.js
```

```diff
import React, { Component } from 'react';
import { connect } from 'react-redux';
+ import _ from 'lodash';
import FilterSelect from './FilterSelect';
import { fetchFilters } from '../actions/filters';
+ import { setFilterValue } from '../actions/filtersValues';

class Filters extends Component {

-  state = {
-    values: {
-      make: '',
-      model: '',
-      color: '',
-    }
-  }

componentWillMount() {
  this.props.fetchFilters();
}

+  componentDidUpdate(prevProps) {
+    if (prevProps.values !== this.props.values ) {
+      this.props.fetchFilters(_.pickBy(this.props.values));
+    }
+  }

  handleChange = (e) => {
-   this.setState({
-     values: {
-       ...this.state.values,
-       [e.target.name]: e.target.value
-     }
-   });
+   this.props.setFilterValue(e.target.name, e.target.value);
  }

  render() {
-   const filters = this.props.filters;
-   const values = this.state.values;
+   const { filters, values } = this.props;
    if (!filters) {
      return <div>Loading...</div>
    }
    return (
      ...
    )
  }
}

const mapStateToProps = (state) => {
  return {
    filters: state.filters.options,
+   values: state.filtersValues,
  };
}

export default connect(mapStateToProps, {
  fetchFilters,
+ setFilterValue,
})(Filters);
```

##### Open the app and check if everything is fine

```bash
open http://localhost:3000/
```

##### Next step: [Connect Vehicles to Filters](Connect-Vehicles-to-Filters)
