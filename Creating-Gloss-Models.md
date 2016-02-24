#Creating Gloss Models

```swift
import Gloss

struct Person: Glossy {

    var id: String
    var name: String

    init(id: String, name: String) {
        self.id = id
        self.name = name
    }

    init?(json: JSON) {
        guard let id: String = "args.id" <~~ json,
            let name: String = "args.name" <~~ json else { return nil }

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