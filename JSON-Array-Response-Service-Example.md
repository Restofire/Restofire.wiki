#JSON Array Response Service Example

##API
<http://www.mocky.io/v2/56cc51f32800009900219dc9>

##Response Contract
```json
[
    {
        "id" : 12345,
        "name" : "Rahul Katariya"
    },
    {
        "id" : 12346,
        "name" : "Aar Kay"
    }
]
```

##Creating a Service
```swift
import Restofire

class PersonArrayGETService: Requestable {

    typealias Model = [[String: AnyObject]]
    var path: String = "56cc51f32800009900219dc9"

}
```

##Consuming the Service
```swift
var value: [[String: AnyObject]]!

PersonArrayGETService().executeTask() {
    if let v = $0.result.value {
        value = v
    }
}
```