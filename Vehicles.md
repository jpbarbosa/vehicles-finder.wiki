##### Create sample static data

```bash
nano ./src/data/vehicles.js
```

```javascript
export default {
  vehicles: [
    {
      _id: 1,
      make: { name: 'Fiat' },
      model: { name: 'Punto' },
      version: { name: 'Super' },
      photos: [],
    },
    {
      _id: 2,
      make: { name: 'Honda' },
      model: { name: 'HR-V' },
      version: { name: 'Mega' },
      photos: [],
    },
    {
      _id: 3,
      make: { name: 'Hyundai' },
      model: { name: 'HB20' },
      version: { name: 'Blaster' },
      photos: [],
    },
  ],
};
```

##### Create Vehicles List component with static data

```bash
nano ./src/components/VehiclesList.js
```

```javascript
import React, { Component } from 'react';
import staticData from '../data/vehicles';
import Vehicle from './Vehicle';

class VehiclesList extends Component {
  render() {
    return (
      <div className="VehiclesList">
        {staticData.vehicles.map(vehicle => (
          <Vehicle vehicle={vehicle} key={vehicle._id} />
        ))}
      </div>
    );
  }
}

export default VehiclesList;
```

##### Create Vehicle Card component

```bash
nano ./src/components/Vehicle.js
```

```javascript
import React, { Component } from 'react';

class Vehicle extends Component {
  render() {
    const { make, model, version, photos } = this.props.vehicle;
    const photo = photos.length ?
      photos[0].url :
      'http://via.placeholder.com/240x180';
    return (
      <div className="Vehicle">
        <img src={photo} alt={make.name} />
        <div>
          <b>{make.name} {model.name}</b>
        </div>
        <div>{version.name}</div>
      </div>
    );
  }
}

export default Vehicle;
```

##### Add Vehicles List to the App component

```bash
nano ./src/components/App.js
```

```diff
import React from 'react';
import logo from '../styles/logo.svg';
import '../styles/App.css';
+ import VehiclesList from './VehiclesList';

class App extends Component {
  render() {
    return (
      <div>
        <header>...</header>
+       <VehiclesList />
      </div>
    );
  }
);

export default App;
```

##### Open the app and check if everything is fine

```bash
open http://localhost:3000/
```

##### Next step: [Redux](Redux)
