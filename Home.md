## What to test in a network client?

A network client interacts with the world to send and receive information. Then it process that information and outputs a result. We are interested in testing that “processing information” part, so we are going to replace the rest with test objects.

![networking](https://github.com/j4n0/networking/raw/master/wiki/networking1.png)

Things to test here:
- Resource → URLRequest
- Response → Decodable

## Abstracting dependencies 

How to test with protocols?
1. Replace dependencies with protocols. 
2. Point dependencies to test objects.
3. Run the code under test providing known values through your test objects.
4. Assert the behavior of the tested code.

Here is a network request in a typical client:

```swift
import Foundation

let session = URLSession(configuration: URLSessionConfiguration.default)
let request = URLRequest(url: URL(string: "https://google.com")!)
let task: URLSessionDataTask = session.dataTask(with: request, completionHandler: { data, response, error in 
    print(response as Any) 
})
task.resume()

RunLoop.current.run(mode: RunLoop.Mode.default, before: NSDate(timeIntervalSinceNow: 1) as Date)
```

![networking2](https://github.com/j4n0/networking/raw/master/wiki/networking2.png)

The objects that provide I/O are URLSession and URLSessionDataTask. Let’s write protocols to replace them:

```swift
protocol Session {
    func dataTask(with request: URLRequest, completionHandler: @escaping (Data?, URLResponse?, Error?) -> Void) -> SessionDataTask
}

protocol SessionDataTask {
    func resume()
}
```

Once we replace the specific objects with the protocols, we will be able to provide two implementations:
- Apple’s URLSession, URLSessionDataTask
- Our test objects 

But first we need to conform the real objects to our protocols:

```swift
extension URLSessionDataTask: SessionDataTask {}

extension URLSession: Session {
    func dataTask(with request: URLRequest, completionHandler: @escaping (Data?, URLResponse?, Error?) -> Void) -> SessionDataTask {
        return dataTask(with: request, completionHandler: completionHandler) as URLSessionDataTask
    }
}
```

Now our client depends on protocols, not on the original objects:

![networking3](https://github.com/j4n0/networking/raw/master/wiki/networking3.png)
