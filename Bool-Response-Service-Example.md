#Bool Response Service Example

##API
<http://www.mocky.io/v2/56c2be50120000842473f19e>

##Response Contract
```json
true
```

##Creating a Service
```swift
import Reactofire
import ReactiveCocoa

class BoolGETService: ReactofireProtocol {

    var path: String = "56c2be50120000842473f19e"

    func executeRequest() -> SignalProducer<Bool, NSError> {
        return Reactofire().executeRequest(self)
    }

}
```

##Consuming the Service
```swift
var value: Bool!

BoolGETService().executeRequest()
    .startWithNext {
        value = $0
    }
```