> First make sure that you have [kindaSwiftUI set up](https://github.com/rebeloperAlpar/kindaSwiftUI/wiki/Get-Started)

This document explores how to use NavigationRouter.
If you want to jump right into the code you can find the [the demo project here](https://github.com/rebeloperAlpar/kindaSwiftUIDemo-NavigationRouter).

***

# Create the `Destination` enum

With NavigationRouter your destinations live in one single place: an `enum`.

## Setup the `Destination` enum
The very first thing you want to do is create an enum with all the destination views you can think of. Don't worry if you don't add all right now. This enum can be easily expanded.

```
import SwiftUI
import kindaSwiftUI

enum Destination {
    case croissant
    case pizza
}
```

If you need some dependency injected into your view you can add a `dependency` property to your `case`

```
enum Destination {
    case croissant
    case pizza

    case fruit(dependency: String)
}
```

Nice! Next add a `case` that is required by `NavigationRouter`: the `defaultView`

```
enum Destination {

    case defaultView

    case croissant
    case pizza

    case fruit(dependency: String)
}
```

## Adhere to the `RouterDestination` protocol

In order to navigate smoothly to your destination cases your enum must adhere to the `RouterDestination` protocol

```
enum Destination: RouterDestination {
    ...
}
```

Surely an error will pop up. Let's fix this!

### 1. Add the `modalValue`

First add a property called `modalValue` and go through all the cases returning a `ModalValue`. For the indices add an `Int`. Feel free to start from 0 and count. **Each case must have a unique index.** 

```
enum Destination: RouterDestination {
    ...
    
    var modalValue: ModalValue {
        switch self {
        case .defaultView: return ModalValue(index: -1)
        case .croissant: return ModalValue(index: 0)
        case .pizza: return ModalValue(index: 1)
        case .fruit(let dependency): return ModalValue(index: 2, dependency: dependency)
        }
    }
}
```

> For the `defaultView` add `-1`

> If your destination has a `dependency` move it into the `ModalValue`

### 2. Add the `init` for the `modalValue`

Next you want to add the corresponding `init` for the `modalValue`. For each index set `self` for the corresponding destination. 

```
enum Destination: RouterDestination {
    ...
    init?(modalValue: ModalValue) {
        switch modalValue.index {
        case 0: self = .croissant
        case 1: self = .pizza
        case 2: self = .fruit(dependency: modalValue.dependency as? String ?? "")
        default: self = .defaultView
        }
    }
}
```

> Unwrap the dependency type

> Set the `defaultView` for the `default` case

### 3. Add your `View`s

Finally it's time to add your `View`s to the cases you set up as the first step.

```
enum Destination: RouterDestination {
    ...
    
    var body: some View {
        switch self {
        case .defaultView:
            EmptyView()
            
        case .croissant:
            CroissantView()
        case .pizza:
            PizzaView()
        case .fruit(let title):
            FruitView(title: title)
        }
    }
}
```

> Move the `dependency` into the view

> Set an `EmptyView()` for the `defaultView` case

Your file should look like this:

```
import SwiftUI
import kindaSwiftUI

enum Destination: RouterDestination {
    case defaultView
    
    case croissant
    case pizza
    case fruit(dependency: String)
    
    var modalValue: ModalValue {
        switch self {
        case .defaultView: return ModalValue(index: -1)
        case .croissant: return ModalValue(index: 0)
        case .pizza: return ModalValue(index: 1)
        case .fruit(let dependency): return ModalValue(index: 2, dependency: dependency)
        }
    }
    
    init?(modalValue: ModalValue) {
        switch modalValue.index {
        case 0: self = .croissant
        case 1: self = .pizza
        case 2: self = .fruit(dependency: modalValue.dependency as? String ?? "")
        default: self = .defaultView
        }
    }
    
    var body: some View {
        switch self {
        case .defaultView:
            EmptyView()
            
        case .croissant:
            CroissantView()
        case .pizza:
            PizzaView()
        case .fruit(let title):
            FruitView(title: title)
        }
    }
}
```

***

