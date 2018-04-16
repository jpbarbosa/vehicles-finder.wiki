##### Modify vehicles actions to fetch async data from an API

```bash
nano ./src/actions/vehicles.js
```

```diff
- import staticData from '../data/vehicles';
+ import axios from 'axios';
import { FETCH_VEHICLES } from './types';

+ const API = 'https://localhost:8080/';

- export const fetchVehicles = () => (
-   {
-     type: FETCH_VEHICLES,
-     payload: staticData.vehicles,
-   }
- );
+ export const fetchVehicles = (params = {}) => (
+   (dispatch) => {
+     axios.get(`${API}public/cars/search`, {
+       params: {
+         ...params,
+         brand: 'grupo-sinal',
+       },
+     }).then((response) => {
+       dispatch({
+         type: FETCH_VEHICLES,
+         payload: response.data.cars,
+       });
+     });
+   }
+ );
```

##### Add Redux Thunk middleware

```bash
nano ./src/index.js
```

```diff
import React from 'react';
import ReactDOM from 'react-dom';
- import { createStore } from 'redux';
+ import { createStore, applyMiddleware } from 'redux';
+ import ReduxThunk from 'redux-thunk';
import { Provider } from 'react-redux';
import reducers from './reducers';
import App from './components/App';
import registerServiceWorker from './registerServiceWorker';

- const store = createStore(reducers);
+ const store = createStore(reducers, applyMiddleware(ReduxThunk));
...
```

##### Open the app and check if everything is fine

```bash
open http://localhost:3000/
```

##### Next step: [Filters Components](Filters-Components)
