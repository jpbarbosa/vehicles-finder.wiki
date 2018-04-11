##### Modify vehicles actions to fetch async data from an API

```bash
nano ./src/actions/vehicles.js
```

```diff
+ import axios from 'axios';
import {
  FETCH_VEHICLES,
} from './types';

+ const API = 'https://localhost:8080/';

+ export const fetchVehicles = (params = {}) => (
+   (dispatch) => {
+     dispatch(loadingVehicles(true));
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
+ import { createStore, applyMiddleware } from 'redux';
+ import ReduxThunk from 'redux-thunk';
import { Provider } from 'react-redux';
import reducers from './reducers';
import App from './components/App';
import registerServiceWorker from './registerServiceWorker';

+ const store = createStore(reducers, applyMiddleware(ReduxThunk));
...
```

##### Restart the app and check if everything is fine

```bash
yarn start
```
