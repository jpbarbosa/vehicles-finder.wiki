##### Create env file to store external API path

```bash
echo "REACT_APP_API=https://localhost:8080" > ./.env.local
```

##### Modify vehicles actions to fetch async data from an API

```bash
nano ./src/actions/vehicles.js
```

```diff
- import staticData from '../data/vehicles';
+ import axios from 'axios';
import { FETCH_VEHICLES } from './types';

- export const fetchVehicles = () => (
-   {
-     type: FETCH_VEHICLES,
-     payload: staticData.vehicles,
-   }
- );
+ export const fetchVehicles = (params = {}) => (
+   (dispatch) => {
+     axios.get(`${process.env.REACT_APP_API}/public/cars/search`, {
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

##### Restart the app and open it to check if everything is fine

```bash
yarn start
open http://localhost:3000/
```

##### Next step: [Filters Components](Filters-Components)
