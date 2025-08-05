# Closure_delegate_pattern_swift

import UIKit
import PlaygroundSupport

PlaygroundPage.current.needsIndefiniteExecution = true

class Developer {
    
    var didAddTwoNumbers: ((Int) -> Void)?
    func additionOfTwoNumbers(a: Int, b: Int) {
        didAddTwoNumbers!(a + b)
    }
}


class Manager {
    
    var developer: Developer?
    
    init(_developer: Developer) {
        self.developer = _developer
    }
        
    func addTwoNumbers(a: Int, b: Int) {
        self.developer?.didAddTwoNumbers = { result in
            debugPrint("result is \(result)")
        }
        developer?.additionOfTwoNumbers(a: a, b: b)
    }
}

var objManager = Manager(_developer: Developer())
objManager.addTwoNumbers(a: 10, b: 20)
