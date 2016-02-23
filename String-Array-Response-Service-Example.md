#String Array Response Service Example

##API
<http://www.mocky.io/v2/56c2c74d120000082673f1ae >

##Response Contract
```json
["Reactofire","is","Awesome"]
```

##Creating a Service
```swift
import Reactofire
import ReactiveCocoa

class StringArrayGETService: ReactofireProtocol {

    var path: String = "56c2c74d120000082673f1ae"

    func executeRequest() -> SignalProducer<[String], NSError> {
        return Reactofire().executeRequest(self)
    }

}
```

##Consuming the Service
```swift
var value: [String]!

StringArrayGETService().executeRequest()
    .startWithNext {
        value = $0
    }
```