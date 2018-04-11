##### Create sample static data

```bash
nano ./src/data/filters.js
```

```javascript
export default {
  filters: {
    makes: [
      { _id: 1, slug: 'fiat', name: 'Fiat' },
      { _id: 2, slug: 'honda', name: 'Honda' },
      { _id: 3, slug: 'hyundai', name: 'Hyundai' },
    ],
    models: [
      { _id: 1, slug: 'punto', name: 'Punto' },
      { _id: 2, slug: 'hrv', name: 'HR-V' },
      { _id: 3, slug: 'hb20', name: 'HB20' },
    ],
    colors: [
      { _id: 1, slug: 'prata', name: 'Prata' },
      { _id: 2, slug: 'marrom', name: 'Marrom' },
      { _id: 3, slug: 'verde', name: 'Verde' },
    ],
  },
  values: {
    make: '',
    model: '',
    color: '',
  }
};
```

##### Create filters component with static data

```bash
nano ./src/components/Filters.js
```

```javascript
import React, { Component } from 'react';
import staticData from '../data/filters';
import FilterSelect from './FilterSelect';

class Filters extends Component {

  state = {
    values: {
      make: '',
      model: '',
      color: '',
    }
  }

  handleChange = (e) => {
    this.setState({
      values: {
        ...this.state.values,
        [e.target.name]: e.target.value
      }
    });
  }

  render() {
    const filters = staticData;
    const values = this.state.values;
    const { filters, values } = staticData;
    if (!filters) {
      return <div>Loading...</div>
    }
    return (
      <div className="Filters">
        <h2>Filters</h2>
        <FilterSelect
          name="make"
          label="Make"
          onChange={this.handleChange}
          value={values.make}
          options={filters.makes}
        />
        <FilterSelect
          name="model"
          label="Model"
          onChange={this.handleChange}
          value={values.model}
          options={filters.models}
        />
        <FilterSelect
          name="color"
          label="Color"
          onChange={this.handleChange}
          value={values.color}
          options={filters.colors}
        />
      </div>
    )
  }
}

export default Filters;
```

##### Create filter select component

```bash
nano ./src/components/FilterSelect.js
```

```javascript
import React, { Component } from 'react';

class FilterSelect extends Component {

  render() {
    const { name, label, value, options, onChange } = this.props;
    return (
      <select
        name={name}
        onChange={onChange}
        value={value}
      >
        <option value="">Select {label}</option>
        {options.map(option => (
          <option key={option._id} value={option.slug}>{option.name}</option>
        ))}
      </select>
    )
  }
}

export default FilterSelect;
```

##### Add Vehicles List to the App component

```bash
nano ./src/components/App.js
```

```diff
import React from 'react';
import logo from '../styles/logo.svg';
import '../styles/App.css';
+ import Filters from './Filters';
import VehiclesList from './VehiclesList';

class App extends Component {
  render() {
    <div>
      <header>
        <img src={logo} alt="Vehicles Finder" />
        <h1>Vehicles Finder</h1>
      </header>
+     <Filters />
      <VehiclesList />
    </div>
  }
);

export default App;
```

##### Restart the app and check if everything is fine

```bash
yarn start
```
