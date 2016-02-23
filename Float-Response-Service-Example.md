#Float Response Service Example
##Response Contract
```json
12345.6789
```

##Service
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

##Consuming
```swift
var value: Float!

StringGETService().executeRequest()
    .startWithNext {
        value = $0
    }
```