#String Response Service Example
##Response Contract
```json
"Reactofire is Awesome"
```

##Service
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

##Consuming
```swift
var string: String!

StringGETService().executeRequest()
    .startWithNext {
        string = $0
    }
```