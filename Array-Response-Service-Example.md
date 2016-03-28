#Array Response Service Example

##API
<http://www.mocky.io/v2/56c2c74d120000082673f1ae>

##Response Contract
```json
["Reactofire","is","Awesome"]
```

##Creating a Service
```swift
import Restofire

class StringArrayGETService: RequestType {

    typealias Model = [String]
    var path: String = "56c2c74d120000082673f1ae"

}
```

##Consuming the Service
```swift
var value: [String]!

StringArrayGETService().executeRequest() {
    if let v = $0.value {
        value = v
    }
}
```