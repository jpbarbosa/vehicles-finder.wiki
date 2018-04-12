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
+ import { connect } from 'react-redux';
- import staticData from '../data/filters';
import FilterSelect from './FilterSelect';
+ import { fetchFilters } from '../actions/filters';
+ import _ from 'lodash';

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
+    const { filters, values } = this.props;
+    if (!filters) {
+      return <div>Loading...</div>
+    }
    return (
      ...
    )
  }
}

+ const mapStateToProps = (state) => {
+   return {
+     filters: state.filters.options,
+   };
+ }

+ export default connect(mapStateToProps, {
+   fetchFilters,
+ })(Filters);
```

##### Restart the app and check if everything is fine

```bash
yarn start
```
