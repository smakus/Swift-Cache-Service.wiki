The formatting of this wiki entry is garbage, and the code interpreter part of it doesn't work right.  Pay attention to what is code and what is explanation.

This is a simple cache service written in swift that will cache (including de/serialization to disk and time to live (ttl)) any object that conforms to NSObject and NSCoding.  UIImage conforms to NSObject and NSCoding, so this cache service can function as an image cache.

General NSObject, NSCoding class implementation example:

class TestObject : NSObject, NSCoding {

    var bird:Int!;
    var dog:String!;

    func encode(with coder: NSCoder) {
        coder.encode(bird, forKey: "bird")
        coder.encode(dog, forKey: "dog")
    }
    
    init(bird: Int, dog:String)
    {
        self.bird = bird
        self.dog = dog
        super.init()
    }
    
    required convenience init?(coder aDecoder: NSCoder) {
        guard let k = aDecoder.decodeObject(forKey: "bird") as? Int,
            let y = aDecoder.decodeObject(forKey: "dog") as? String else {
                return nil
        }
        self.init(bird: k, dog: y)
    }
}

Usage of cache service:

`let testObject = TestObject(bird: 1, dog: "woof");`

`CacheService.shared.cacheObject(key: "object1", object: testObject)`

`CacheService.shared.saveCacheToDisk()`

`CacheService.shared.clearCache(memoryOnly: true)`

`CacheService.shared.loadCacheFromDisk()`

`if let birddog =  CacheService.shared.getObject(for: "object1") as TestObject? {`
         `//good job`
`} else {`
        `//something failed`
`}`

