#Float Response Service Example

##API
<http://www.mocky.io/v2/56c2bfd61200006c2473f1a0>

##Response Contract
```json
12345.6789
```

##Creating a Service
```swift
import Reactofire
import ReactiveCocoa

class FloatGETService: ReactofireProtocol {

    var path: String = "56c2bfd61200006c2473f1a0"

    func executeRequest() -> SignalProducer<Float, NSError> { 
        return Reactofire().executeRequest(self)
    }

}
```

##Consuming the Service
```swift
var value: Float!

FloatGETService().executeRequest()
    .startWithNext {
        value = $0
    }
```