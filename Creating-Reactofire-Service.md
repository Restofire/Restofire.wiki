#Creating Reactofire Service

```swift
import Reactofire
import Alamofire
import ReactiveCocoa

class PersonGETService: ReactofireProtocol {

    var path: String = "get"
    var parameters: AnyObject?
    var encoding = Alamofire.ParameterEncoding.URLEncodedInURL

    func executeRequest(params params: AnyObject?) -> SignalProducer<PersonArgs, NSError> {
        parameters = params
        return Reactofire().executeRequest(self)
    }

}
```

#Consuming the Service

```swift
import Restofire
import Alamofire
import ReactiveCocoa

class ViewController: UIViewController {

  var person: PersonArgs!

  override func viewDidLoad {
      super.viewDidLoad()
      PersonGETService().executeRequest(params: ["id" : "123456789", "name" : "Rahul"])
          .on(next: {
              person = $0
          })
          .start()
  }

}
```