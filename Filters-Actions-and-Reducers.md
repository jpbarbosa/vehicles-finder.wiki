##### Create filters actions

```bash
nano ./src/actions/filters.js
```

```javascript
import axios from 'axios';
import { FETCH_FILTERS } from './types';

const API = 'https://localhost:8080/';

export const fetchFilters = (params = {}) => (
  (dispatch) => {
    axios.get(`${API}public/cars/filters`, {
      params: {
        ...params,
        brand: 'grupo-sinal',
      },
    }).then((response) => {
      dispatch({
        type: FETCH_FILTERS,
        payload: response.data,
      });
    });
  }
);
```

##### Create filters reducers

```bash
nano ./src/reducers/filters.js
```

```javascript
import { FETCH_FILTERS } from '../actions/types';

const INITIAL_STATE = {
  options: null,
};

export default (state = INITIAL_STATE, action) => {
  switch (action.type) {
    case FETCH_FILTERS:
      return {
        ...state,
        options: action.payload,
      };
    default:
      return {
        ...state,
      };
  }
};
```

##### Combine filters reducers

```bash
nano ./src/reducers/index.js
```

```diff
import { combineReducers } from 'redux';
+ import filters from './filters';
import vehicles from './vehicles';

export default combineReducers({
+ filters,
  vehicles,
});
```

##### Connect filters to Redux

```bash
nano ./src/components/Filters.js
```

```diff
import React, { Component } from 'react';
- import staticData from '../data/filters';
+ import { connect } from 'react-redux';
import FilterSelect from './FilterSelect';
+ import { fetchFilters } from '../actions/filters';

class Filters extends Component {

  state = {
    ...
  }

+  componentWillMount() {
+    this.props.fetchFilters();
+  }

  handleChange = (e) => {
    ...
  }

  render() {
-   const filters = staticData;
+   const filters = this.props.filters;
    const values = this.state.values;
    ...
  }
}

+ const mapStateToProps = (state) => {
+   return {
+     filters: state.filters.options,
+   };
+ }

- export default Filters;
+ export default connect(mapStateToProps, {
+   fetchFilters,
+ })(Filters);
```

##### Open the app and check if everything is fine

```bash
open http://localhost:3000/
```

##### Next step: [Filters Values Actions and Reducers](Filters-Values-Actions-and-Reducers)
