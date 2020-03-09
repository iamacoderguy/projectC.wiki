# Modular
```
src
|---features
    |---activities
    |---authentication
    |---buzz
    |---loading
    |---localization
    |---notifications
    |---profile
|---lib
    |---components
    |---types
    |---utils
|---res
    |---config
    |---images
    |---strings.ts
    |---R.ts
```
![Mobile Architecture](files/mobileArchitecture.png)

* App use features to construct itself
  * App send data to features via features' properties
  * Features notify changes to the App via events/callbacks
* Features are isolated from each other
  * Adding/removing a feature won't cause any problems to other features
  * There is no imports/requires from a feature to a feature
* App and features use lib and res
* lib contains generic stuff such as utils (e.g. network, storage), components (e.g. Button), types (e.g. IAction), etc.
* res contains constants such as images, configurations, strings, etc.

refs:
* https://medium.com/@alexmngn/why-react-developers-should-modularize-their-applications-d26d381854c1
* https://www.freecodecamp.org/news/how-to-structure-your-project-and-manage-static-resources-in-react-native-6f4cfc947d92/

# App navigation
The app contains different stages (e.g loading, authenticating, accepting terms of service, in-app, etc.). Each stage will be rendered only the stage's condition is satisfied.
* We define stages in `src/RootStack.tsx`
* We check stages' conditions and do some other actions in `src/RootStack.container.ts`
* We intended to use SwitchNavigator in this case, but it doesn't exist in react-navigation 5.x. The current code is recommended (https://reactnavigation.org/docs/upgrading-from-4.x/#switch-navigator).

# Structure of each feature
It depends on how big a feature is so that
* We can place all files in the feature's folder, or use sub-folders (for storing a sub-feature or just a screen)
* We can integrate different technologies in features because they're isolated (e.g. we can use redux, redux-saga, redux-thunk, or [just saga](https://redux-saga.js.org/docs/api/#runsagaoptions-saga-args), etc.)

# Isolating a feature's redux
Because the architecture requires isolation in features so that we use  [Isolating Redux Sub-Apps Recipe](https://redux.js.org/recipes/isolating-redux-sub-apps) to integrate redux in each feature.

# Saga Orchestrator
It is inspired by the Service orchestration pattern (https://stackoverflow.com/questions/4127241/orchestration-vs-choreography). We will use the pattern while using redux-saga in this project.