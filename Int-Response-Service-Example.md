#Int Response Service Example

##API
<http://www.mocky.io/v2/56c2beee1200007b2473f19f>

##Response Contract
```json
123456789
```

##Creating a Service
```swift
import Restofire

class IntGETService: Requestable {

    typealias Model = Int
    var path: String = "56c2beee1200007b2473f19f"

}
```

##Consuming the Service
```swift
var value: Int!

IntGETService().executeTask() {
    if let v = $0.result.value {
        value = v
    }
}
```