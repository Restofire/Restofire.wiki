#Float Response Service Example

##API
<http://www.mocky.io/v2/56c2bfd61200006c2473f1a0>

##Response Contract
```json
12345.6789
```

##Creating a Service
```swift
import Restofire

class FloatGETService: RequestType {

    typealias Model = Float
    var path: String = "56c2bfd61200006c2473f1a0"

}
```

##Consuming the Service
```swift
var value: Float!

FloatGETService().executeRequest() {
    if let v = $0.value {
        value = v
    }
}
```