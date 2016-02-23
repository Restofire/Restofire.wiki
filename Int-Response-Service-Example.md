#Int Response Service Example

##API
<http://www.mocky.io/v2/56c2beee1200007b2473f19f>

##Response Contract
```json
123456789
```

##Creating a Service
```swift
import Reactofire
import ReactiveCocoa

class IntGETService: ReactofireProtocol {

    var path: String = "56c2beee1200007b2473f19f"

    func executeRequest() -> SignalProducer<Int, NSError> { 
        return Reactofire().executeRequest(self)
    }

}
```

##Consuming the Service
```swift
var value: Int!

IntGETService().executeRequest()
    .startWithNext {
        value = $0
    }
```