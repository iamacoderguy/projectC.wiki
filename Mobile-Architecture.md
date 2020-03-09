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

# Isolating Redux Sub-Apps
Because the architecture requires isolation in features so that we use [https://redux.js.org/recipes/isolating-redux-sub-apps](Isolating Redux Sub-Apps Recipe) to integrate redux in each feature.

# Saga Orchestrator
It is inspired by the Service orchestration pattern (https://stackoverflow.com/questions/4127241/orchestration-vs-choreography). We will use the pattern while redux-saga in this project.