#String Response Service Example

##API
<http://www.mocky.io/v2/56c2bcde120000022473f19b>

##Response Contract
```json
"Reactofire is Awesome"
```

##Creating a Service
```swift
import Reactofire
import ReactiveCocoa

class StringGETService: ReactofireProtocol {

    var path: String = "56c2bcde120000022473f19b"

    func executeRequest() -> SignalProducer<String, NSError> {
        return Reactofire().executeRequest(self)
    }

}
```

##Consuming the Service
```swift
var value: String!

StringGETService().executeRequest()
    .startWithNext {
        value = $0
    }
```
