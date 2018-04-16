##### Create new React app using... create-react-app

```bash
yarn global add create-react-app
create-react-app vehicles-finder
```

##### Enter into the app directory and start the app

```bash
cd vehicles-finder
yarn start
```

The app should be running on http://localhost:3000

##### Add required dependences

* **lodash:** Help to manipulate arrays and objects
* **redux:** Manage state
* **react-redux:** Connect React to Redux
* **axios:** Fetch data
* **redux-thunk:** Allow async returns in Redux actions
* **eslint-config-airbnb:** Optional but desirable ESLint config

```bash
yarn add lodash redux react-redux axios redux-thunk eslint-config-airbnb
```

##### Create ESLint config with minor customizations

```bash
nano .eslintrc
```

```json
{
  "extends": "airbnb",
  "rules": {
      "import/prefer-default-export": 0,
      "react/jsx-filename-extension": 0,
      "react/prop-types": 0,
      "react/prefer-stateless-function": 0
  },
  "globals": {
    "window": true,
    "document": true
  }
}
```

##### Next step: [House Cleaning and CSS](House-Cleaning-and-CSS)
