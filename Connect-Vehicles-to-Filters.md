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

export default connect(mapStateToProps, {
  fetchVehicles,
+ setFilterValue,
})(VehicleList);
```

##### Restart the app and check if everything is fine

```bash
yarn start
```
