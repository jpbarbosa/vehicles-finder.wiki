##### Create actions types constants for vehicles and future filters

```bash
nano ./src/actions/types.js
```

```javascript
export const FETCH_FILTERS = 'FETCH_FILTERS';
export const SET_FILTER_VALUE = 'SET_FILTER_VALUE';
export const FETCH_VEHICLES = 'FETCH_VEHICLES';
```

##### Create vehicles actions with static data

```bash
nano ./src/actions/vehicles.js
```

```javascript
import staticData from '../data/vehicles';
import { FETCH_VEHICLES } from './types';

export const fetchVehicles = () => (
  {
    type: FETCH_VEHICLES,
    payload: staticData.vehicles,
  }
);
```

##### Modify vehicles reducer to receive actions

```bash
nano ./src/reducers/vehicles.js
```

```diff
- import staticData from '../data/vehicles';
+ import { FETCH_VEHICLES } from '../actions/types';

const INITIAL_STATE = {
  all: [],
};

export default (state = INITIAL_STATE, action) => {
- return staticData.vehicles;
+ switch (action.type) {
+   case FETCH_VEHICLES:
+     return {
+       ...state,
+       all: action.payload,
+     };
+   default:
+     return state;
+ }
};
```

##### Call action on vehicles list

```bash
nano ./src/components/VehiclesList.js
```

```diff
import React, { Component } from 'react';
import { connect } from 'react-redux';
+ import { fetchVehicles } from '../actions/vehicles';
import Vehicle from './Vehicle';

class VehiclesList extends Component {
+ componentWillMount() {
+   this.props.fetchVehicles();
+ }

  render() {
+   if (!this.props.vehicles.length) {
+     return <div>Loading...</div>
+   }
    return (
      <div className="VehiclesList">
        {this.props.vehicles.map(vehicle => (
          <Vehicle vehicle={vehicle} key={vehicle._id} />
        ))}
      </div>
    );
  }
}

const mapStateToProps = state => ({
- vehicles: state.vehicles,
+ vehicles: state.vehicles.all,
});

- export default connect(mapStateToProps)(VehiclesList);
+ export default connect(mapStateToProps, { fetchVehicles })(VehiclesList);
```

##### Open the app and check if everything is fine

```bash
open http://localhost:3000/
```

##### Next step: [Fetch Async Data](Fetch-Async-Data)
