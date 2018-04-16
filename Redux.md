##### Setup Redux store and Provider

```bash
nano ./src/index.js
```

```diff
import React from 'react';
import ReactDOM from 'react-dom';
+ import { createStore } from 'redux';
+ import { Provider } from 'react-redux';
+ import reducers from './reducers';
import App from './components/App';
import registerServiceWorker from './registerServiceWorker';

+ const store = createStore(reducers);

- ReactDOM.render(<App />, document.getElementById('root'));
+ ReactDOM.render(
+   <Provider store={store}>
+     <App />
+   </Provider>,
+   document.getElementById('root'),
+ );
registerServiceWorker();
```

##### Create vehicles reducer returning static data

```bash
nano ./src/reducers/vehicles.js
```

```javascript
import staticData from '../data/vehicles';

const INITIAL_STATE = {
  all: [],
};

export default (state = INITIAL_STATE, action) => {
  return staticData.vehicles;
};
```

##### Create single file to combine reducers

```bash
nano ./src/reducers/index.js
```

```javascript
import { combineReducers } from 'redux';
import vehicles from './vehicles';

export default combineReducers({
  vehicles,
});
```

##### Connect vehicles list to Redux

```bash
nano ./src/components/VehiclesList.js
```

```javascript
import React, { Component } from 'react';
- import staticData from '../data/static';
+ import { connect } from 'react-redux';
import Vehicle from './Vehicle';

class VehiclesList extends Component {
  render() {
    return (
      <div className="VehiclesList">
-       {staticData.vehicles.map(vehicle => (
+       {this.props.vehicles.map(vehicle => (
          <Vehicle vehicle={vehicle} key={vehicle._id} />
        ))}
      </div>
    );
  }
}

+ const mapStateToProps = state => ({
+   vehicles: state.vehicles,
+ });

- export default VehiclesList;
+ export default connect(mapStateToProps)(VehiclesList);
```

##### Open the app and check if everything is fine

```bash
open http://localhost:3000/
```

##### Next step: [Actions](Actions)
