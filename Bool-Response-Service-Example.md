#Bool Response Service Example

##API
<http://www.mocky.io/v2/56c2be50120000842473f19e>

##Response Contract
```json
true
```

##Creating a Service
```swift
import Restofire

class BoolGETService: RequestType {

    typealias Model = Bool
    var path: String = "56c2be50120000842473f19e"

}
```

##Consuming the Service
```swift
var value: Bool!

BoolGETService().executeRequest() {
                    if let v = $0.value {
                         value = v
                    }
                }
```