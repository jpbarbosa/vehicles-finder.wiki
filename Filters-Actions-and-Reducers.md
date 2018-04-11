##### Create filters actions

```bash
nano ./src/actions/filters.js
```

```javascript
import axios from 'axios';
import {
  FETCH_FILTERS,
  SET_FILTER_VALUE,
} from './types';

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

##### Combine filters and filters values reducers

```diff
import { combineReducers } from 'redux';
+ import filters from './filters';
+ import filtersValues from './filtersValues';
import vehicles from './vehicles';

export default combineReducers({
+ filters,
+ filtersValues,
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
+ import { fetchFilters, setFilterValue } from '../actions/filters';
+ import _ from 'lodash';

class Filters extends Component {

-  state = {
-    values: {
-      make: '',
-      model: '',
-      color: '',
-    }
-  }

+  componentWillMount() {
+    this.props.fetchFilters();
+  }

+  componentDidUpdate(prevProps) {
+    if (prevProps.values !== this.props.values ) {
+      this.props.fetchFilters(_.pickBy(this.props.values));
+    }
+  }

  handleChange = (e) => {
-    this.setState({
-      values: {
-        ...this.state.values,
-        [e.target.name]: e.target.value
-      }
-    });
+    this.props.setFilterValue(e.target.name, e.target.value);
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
+     values: state.filtersValues
+   };
+ }

+ export default connect(mapStateToProps, {
+   fetchFilters,
+   setFilterValue,
+ })(Filters);
```

##### Connect vehicles list to filters

```bash
nano ./src/components/VehiclesList.js
```

```diff
import React, { Component } from 'react';
import { connect } from 'react-redux';
+ import _ from 'lodash';
import Vehicle from './Vehicle';
import { fetchVehicles } from '../actions/vehicles';

class VehicleList extends Component {

  componentDidMount() {
    this.props.fetchVehicles();
  }

+  componentDidUpdate(prevProps) {
+    if (prevProps.filtersValues !== this.props.filtersValues) {
+      this.props.fetchVehicles(_.pickBy(this.props.filtersValues));
+    }
+  }

  render() {
    ...
  }
}

const mapStateToProps = state => (
  {
    vehicles: state.vehicles.all,
+   filtersValues: state.filtersValues,
  }
);

export default connect(mapStateToProps, { fetchVehicles })(VehicleList);
```

##### Restart the app and check if everything is fine

```bash
yarn start
```
