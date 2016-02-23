#Gloss Array Response Service Example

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

##Creating a Gloss Model
```swift
import Gloss

struct Person: Glossy {
    
    var id: Int
    var name: String

    init(id: Int, name: String) { 
        self.id = id
        self.name = name
    }

    init?(json: JSON) { 
        guard let id: Int = "id" <~~ json,
            let name: String = "name" <~~ json else { return nil } 
        
        self.id = id
        self.name = name
    }

    func toJSON() -> JSON? {
        return jsonify([ 
            "id" ~~> self.id,
            "name" ~~> self.name
        ])
    }

}

extension Person: Equatable { }

func == (lhs: Person, rhs: Person) -> Bool {
    return lhs.id == rhs.id && lhs.name == rhs.name
}
```

##Creating a Service
```swift
import Reactofire
import ReactiveCocoa

class PersonArrayGETService: ReactofireProtocol {

    var path: String = "56cc51f32800009900219dc9"

    func executeRequest() -> SignalProducer<[Person], NSError> {
        return Reactofire().executeRequest(self)
    }

}
```

##Consuming the Service
```swift
var value: [Person]!

PersonArrayGETService().executeRequest()
    .startWithNext {
        value = $0
    }
```