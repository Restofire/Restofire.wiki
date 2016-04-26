#JSON Response Service Example

##API
<http://www.mocky.io/v2/56c2cc70120000c12673f1b5>

##Response Contract
```json
{
    "id" : 12345,
    "name" : "Rahul Katariya"
}
```

##Creating a Service
```swift
import Restofire

class PersonGETService: Requestable {

    typealias Model = [String: AnyObject]
    var path: String = "56c2cc70120000c12673f1b5"

}
```

##Consuming the Service
```swift
var value: [String: AnyObject]!

PersonGETService().executeTask() {
    if let v = $0.result.value {
        value = v
    }
}
```