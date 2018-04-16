##### Organize directories and files for this app

```bash
mkdir ./src/actions
mkdir ./src/components
mkdir ./src/data
mkdir ./src/reducers
mkdir ./src/styles

rm ./src/App.css
rm ./src/index.css
mv ./src/App.js ./src/components
mv ./src/logo.svg ./src/styles
```

##### Fix index.js

```bash
nano ./src/index.js
```

```diff
import React from 'react';
import ReactDOM from 'react-dom';
- import './index.css';
- import App from './App';
+ import App from './components/App';
import registerServiceWorker from './registerServiceWorker';

ReactDOM.render(<App />, document.getElementById('root'));
registerServiceWorker();
```

##### Fix App.js

```bash
nano ./src/components/App.js
```

```diff
import React, { Component } from 'react';
- import logo from './logo.svg';
- import './App.css';
+ import logo from '../styles/logo.svg';
+ import '../styles/App.css';

class App extends Component {
  render() {
    return (
-     <div className="App">
-       ...
-     </div>
+     <div>
+       <header>
+         <img src={logo} alt="Vehicles Finder" />
+         <h1>Vehicles Finder</h1>
+       </header>
+     </div>
    );
  }
}

export default App;
```

##### Add basic CSS boilerplate

```bash
nano ./src/styles/App.css
```

```css
body {
  margin: 0;
  padding: 15px;
  font-family: sans-serif;
  background: #ccc;
}

header {
  background: #000;
  margin: -15px -15px 15px -15px;
  padding: 15px 5px;
  display: flex;
}

header img {
  height: 80px;
}

header h1 {
  color: #fff;
  padding: 0px;
  font-weight: normal;
}

div {
  border-radius: 5px;
}

.Filters {
  background: #eee;
  padding: 15px;
  margin-bottom: 15px;
}

.Filters h2 {
  margin: 0px 0px 10px 0px;
}

.Filters select {
  width: 200px;
  font-size: 20px;
  margin-right: 15px;
}

.VehiclesList {
  display: flex;
  flex-wrap: wrap;
}

.Vehicle {
  background: #eee;
  color: #333;
  padding: 15px;
  margin-right: 15px;
  margin-bottom: 15px;
}

.Vehicle img {
  width: 240px;
  height: 180px;
}
```

##### Restart the app and check if everything is fine

```bash
yarn start
```

##### Next step: [Vehicles](Vehicles)
