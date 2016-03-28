#String Response Service Example

##API
<http://www.mocky.io/v2/56c2bcde120000022473f19b>

##Response Contract
```json
"Reactofire is Awesome"
```

##Creating a Service
```swift
import Restofire

class StringGETService: RequestType {

    typealias Model = String
    var path: String = "56c2bcde120000022473f19b"

}
```

##Consuming the Service
```swift
var value: String!

StringGETService().executeRequest() {
    if let v = $0.value {
        value = v
    }
}
```