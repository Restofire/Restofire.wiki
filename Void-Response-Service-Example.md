#Void Response Service Example

##API
<http://www.mocky.io/v2/56c31578120000743173f22e>

##Response Contract
```json
{}
```

##Creating a Service
```swift
import Restofire

class VoidGETService: RequestType {

    typealias Model = [String: AnyObject]
    var path: String = "56c31578120000743173f22e"

}
```

##Consuming the Service
```swift
var value: NSDictionary!

VoidGETService().executeTask() {
    if let v = $0.result.value as? NSDictionary {
        value = v
    }
}
```