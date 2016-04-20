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

class VoidGETService: Requestable {

    var path: String = "56c31578120000743173f22e"

}
```

##Consuming the Service
```swift
var value: [String: AnyObject]!

VoidGETService().executeTask() {
    if let v = $0.result.value as? [String: AnyObject] {
        value = v
    }
}
```