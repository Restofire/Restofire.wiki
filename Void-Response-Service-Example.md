#Void Response Service Example

##API
<http://www.mocky.io/v2/56c31578120000743173f22e>

##Response Contract
```json
{}
```

##Creating a Service
```swift
import Reactofire
import ReactiveCocoa

class VoidGETService: ReactofireProtocol {

    var path: String = "56c31578120000743173f22e"

    func executeRequest() -> SignalProducer<NSDictionary, NSError> {
        return Reactofire().executeRequest(self)
    }

}
```

##Consuming the Service
```swift
var value: NSDictionary!

VoidGETService().executeRequest()
    .startWithNext {
        value = $0
    }
```