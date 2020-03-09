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
