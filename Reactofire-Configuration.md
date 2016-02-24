##Configuring Reactofire

```swift
import Reactofire

class AppDelegate: UIResponder, UIApplicationDelegate {

  func application(application: UIApplication, didFinishLaunchingWithOptions launchOptions: [NSObject: AnyObject]?) -> Bool {
    // Override point for customization after application launch.

    ReactofireConfiguration.defaultConfiguration.baseURL = "http://www.mocky.io/v2/"
    ReactofireConfiguration.defaultConfiguration.headers = ["Content-Type": "application/json"]
    ReactofireConfiguration.defaultConfiguration.logging = true

    return true
  }

}
```

###baseURL
```swift 
ReactofireConfiguration.defaultConfiguration.baseURL = "http://www.mocky.io/v2/"
```
This will be the baseURL to all the requests you make through Reactofire. It will prepend itself to the paths defined in the service class

###Headers
```swift 
ReactofireConfiguration.defaultConfiguration.headers = ["Content-Type": "application/json"]
```
This will be the default headers that are going to attach to all the requests

###Logging
```swift 
ReactofireConfiguration.defaultConfiguration.logging = true
```
If you turn on the logging then all the requests when completed or failed will print the curl and response received from the request.

###parameterEncoding
```swift 
ReactofireConfiguration.defaultConfiguration.encoding = .JSON
```
The default encoding is .JSON
