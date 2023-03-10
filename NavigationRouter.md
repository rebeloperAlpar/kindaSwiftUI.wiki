> First make sure that you have [kindaSwiftUI set up](https://github.com/rebeloperAlpar/kindaSwiftUI/wiki/Get-Started)

This document explores how to use `NavigationRouter`.
If you want to jump right into the code you can find the [the demo project here](https://github.com/rebeloperAlpar/kindaSwiftUIDemo-NavigationRouter).

***

# Create the `Destination` enum

With NavigationRouter your destinations live in one single place: an `enum`.

## Setup the `Destination` enum
The very first thing you want to do is create an enum with all the destination views you can think of. Don't worry if you don't add all right now. This enum can be easily expanded.

```swift
import SwiftUI
import kindaSwiftUI

enum Destination {
    case croissant
    case pizza
}
```

If you need some dependency injected into your view you can add a `dependency` property to your `case`

```swift
enum Destination {
    case croissant
    case pizza

    case fruit(dependency: String)
}
```

Nice! Next add a `case` that is required by `NavigationRouter`: the `defaultView`

```swift
enum Destination {

    case defaultView

    case croissant
    case pizza

    case fruit(dependency: String)
}
```

## Adhere to the `RouterDestination` protocol

In order to navigate smoothly to your destination cases your enum must adhere to the `RouterDestination` protocol

```swift
enum Destination: RouterDestination {
    ...
}
```

Surely an error will pop up. Let's fix this!

### 1. Add the `modalValue`

First add a property called `modalValue` and go through all the cases returning a `ModalValue`. For the indices add an `Int`. Feel free to start from 0 and count. **Each case must have a unique index.** 

```swift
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

```swift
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

```swift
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

```swift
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

# Create a `RouterStack`

After you create your `Destination` enum you want to create a `RouterStack`. There are 3 types of `RouterStack`s. For simplicity sake let's start with the one that does not have any tabs. Add `RouterStack<Destination>(root: .croissant)` to your `ContentView`. In this case we have chosen the `.croissant` to be our root view.

> The `<Destination>` is the `enum` you set up and you need to provide it in order for `NavigationRouter` to know your destinations.

```swift
import SwiftUI
import kindaSwiftUI

struct ContentView: View {
    var body: some View {
        RouterStack<Destination>(root: .croissant)
    }
}
```

***

# How to navigate

After all this setup it's finally time to navigate. Add `@EnvironmentObject private var router: Router<Destination>` to all of your views where you want to navigate.

Using the `router` we can do all sorts of navigation actions: `push`, `present` and `pop`. You may choose between the `synchronous` or `async` versions of these calls. In this example we're going to use the `synchronous`.

## Push a view

Let's say we want to push the `PizzaView` when we tap on a button inside the `CroissantView`. Simply use `router.push(.pizza)`

```swift
import SwiftUI
import kindaSwiftUI

struct CroissantView: View {
    
    @EnvironmentObject private var router: Router<Destination>
    
    var body: some View {
        List {
            Button("Push 🍕") {
                router.push(.pizza)
            }
            
            Button("Push 🍒") {
                router.push(.fruit(dependency: "🍒"))
            }
        }
        .navigationTitle("🥐")
    }
}
```

## Pop one view

Popping the currently presented view is as simple as

```swift
router.pop()
```

The `PizzaView` and `FruitView` should look like this now.

```swift
import SwiftUI
import kindaSwiftUI

struct PizzaView: View {
    
    @EnvironmentObject private var router: Router<Destination>
    
    var body: some View {
        List {
            Button("Pop") {
                router.pop()
            }
        }
        .navigationTitle("🍕")
    }
}
```

```swift
import SwiftUI
import kindaSwiftUI

struct FruitView: View {
    
    @EnvironmentObject private var router: Router<Destination>
    
    var title: String
    
    var body: some View {
        List {
            Button("Pop") {
                router.pop()
            }
        }
        .navigationTitle(title)
    }
}
```

## Present a sheet

Presenting a sheet is a two step process:
1. You set up your sheet

```swift
Button("Present 🍕") {
    
}
.sheet(for: Destination.pizza, presentationDetents: [.medium, .large], presentationDragIndicatorVisibility: .visible) {
    print("🍕 dismissed")
}
```

> `presentationDetents`, `presentationDragIndicatorVisibility` and the `onDismiss` callback are optional

2. You present your sheet

```swift
router.present(.pizza)
```

## Present a full screen cover

Presenting a sheet is a two step process:
1. You set up your full screen cover

```swift
Button("Present 🍕") {
    
}
.fullScreenCover(for: Destination.pizza) {
    print("🍕 dismissed")
}
```

> The `onDismiss` callback is optional

2. You present your sheet

```swift
router.present(.pizza)
```

> Presenting a view in multiple types of modals requires the creation of different `Destination`s. While the destination `View` remains the same the `case` has to be unique. For a hands on example please see `honeyViewSheet`/`honeyViewFullScreenCover` or `fruitsViewSheet(dependency: String)`/`fruitsViewFullScreenCoverFromHoneyView(dependency: String)` in the [Demo project](https://github.com/rebeloperAlpar/kindaSwiftUIDemo-NavigationRouter). These last ones use dependency injection.

## Present a modal with dependency

You saw previously how easy it is to use dependency injection when [pushing a view](https://github.com/rebeloperAlpar/kindaSwiftUI/wiki/NavigationRouter#push-a-view). Presenting a view with dependency injection requires a few extra steps.

First we need to set up a class that adheres to the `RouterModalDependencyLinker` protocol. Let's put it in the `NavigationRouterSetup` file and call it `ModalDependencyLinker`.
Inside let's add a `@Published` variable that will hold our dependency when presenting the `FruitView`.

```swift
class ModalDependencyLinker: RouterModalDependencyLinker {
    @Published var fruitViewDependency = ""
}
```

Next set it up as an environment object inside the `ContentView`

```swift
import SwiftUI
import kindaSwiftUI

struct ContentView: View {
    
    @StateObject private var modalDependencyLinker = ModalDependencyLinker()
    
    var body: some View {
        RouterStack<Destination>(root: .croissant)
            .environmentObject(modalDependencyLinker)
    }
}
```

Finally link it all up in the `CroissantView`.

```swift
struct CroissantView: View {
    
    ...

    @EnvironmentObject private var modalDependencyLinker: ModalDependencyLinker
    
    var body: some View {
        List {
            ...
            
            Button("Present 🍒") {
                router.present(.fruit(dependency: "🍒"), dependencyLink: $modalDependencyLinker.fruitViewDependency)
            }
            .sheet(for: Destination.fruit(dependency: modalDependencyLinker.fruitViewDependency))
            
        }
        .navigationTitle("🥐")
        
    }
}
```

> For presenting a full screen cover use `.fullScreenCover(for: Destination.fruit(dependency: modalDependencyLinker.fruitViewDependency))`

> For more check out the [ChocolateView](https://github.com/rebeloperAlpar/kindaSwiftUIDemo-NavigationRouter/blob/main/kindaSwiftUIDemo-NavigationRouter/Views/ChocolateView.swift) from the demo project.

## Pop views

One of the strengths of `NavigationRouter` is its ability to `pop` in many different ways. All of the following work with or without modals being presented in the navigation chain 🤯

### Pop one view

```swift
router.pop()
```

### Pop the last `n` views

```swift
router.pop(.the(last: 2))
```

### Pop to a specific index

```swift
router.pop(.to(index: 1))
```

### Pop to root

```swift
router.pop(.toRoot)
```

### Pop to root nearest root

```swift
router.pop(.toNearestRoot)
```

> This will pop to the root of your presented modal (if available) or to the stack root. good for popping only to the root of your sheet / full screen cover.

### Pop one by one

All of the above will animate in the shortest route possible. But in some (rare) cases you might want to pop the views on bey one. We've got you covered. All the `pop` actions are available with the `.oneByOne` style. See the hands on example in the [PopcornView](https://github.com/rebeloperAlpar/kindaSwiftUIDemo-NavigationRouter/blob/main/kindaSwiftUIDemo-NavigationRouter/Views/PopcornView.swift) of the demo project.

```swift
router.pop(.theLastWith(style: .oneByOne, last: 2))
```

```swift
router.pop(.toIndexWith(style: .oneByOne, index: 1))
```

```swift
router.pop(.toRootWith(style: .oneByOne))
```

```swift
router.pop(.toNearestRootWith(style: .oneByOne))
```

Of course `pop` is safe. If you provide it with a crazy value it will fall gracefully popping to whatever seems reasonable. See some invalid or out of range pops in the [KiwiView](https://github.com/rebeloperAlpar/kindaSwiftUIDemo-NavigationRouter/blob/main/kindaSwiftUIDemo-NavigationRouter/Views/KiwiView.swift) of the demo project.

## Deep linking

Yes, deep linking is one of the cornerstone features of `NavigationRouter`. Let's trigger a deep link when the `CroissantView` appears for the very first time. While you can use the `synchronous` version of the calls with their completion handlers I prefer the `async` versions here.

```swift
struct CroissantView: View {
    
    ...

    @State private var didPresentDeepLink = false
    
    var body: some View {
        List {
            ...
        }
        .navigationTitle("🥐")
        .onAppear {
            deepLink()
        }
    }
    
    func deepLink() {
        guard !didPresentDeepLink else { return }
        Task {
            await router.push(.pizza)
            await router.push(.fruit(dependency: "🍉"))
            didPresentDeepLink.toggle()
        }
    }
}
```

> For a more comprehensive deep link take a look at the [CakeView](https://github.com/rebeloperAlpar/kindaSwiftUIDemo-NavigationRouter/blob/main/kindaSwiftUIDemo-NavigationRouter/Views/CakeView.swift) from the demo project.

***

# Tab Views

Many applications have tab views. `NavigationRouter` will not work if you use it with the standard `TabView`. In order to use tab views with `NavigationRouter` you must use either the `TabRouterStack` or `CustomTabRouterStack`.

The `TabRouterStack` uses a `TabView` under the hood. The `CustomTabRouterStack` as the name implies is a full custom built tab view. Let's discover them.

## TabRouterStack

`TabRouterStack` is available only in iOS and watchOS because `TabView` is available only on these platforms.

The `TabRouterStack` looks exactly the same as a `TabView`. So let's create one.

First in `NavigationRouterSetup` create an `enum` called `Tab` (or named anything that you fancy) and make it adhere to the `RouterTab` protocol.

```swift
#if os(iOS) || os(watchOS)
public enum Tab: RouterTab {
    
    case item(systemImage: String, title: String)
    
    public var body: some View {
        switch self {
        case .item(let systemImage, let title):
            tabItem(systemImage: systemImage, title: title)
        }
    }
    
    @ViewBuilder
    func tabItem(systemImage: String, title: String) -> some View {
        Image(systemName: systemImage)
            .imageScale(.large)
#if !os(watchOS)
        Text(title).bold()
#endif
    }
}
#endif
```

The second (and last) step is creating a `TabRouterStack`. Add this to your `ContentView`'s body:

```swift
TabRouterStack<Destination, Tab>([
    .init(.croissant, tab: .item(systemImage: "1.circle", title: "Croissant")),
    .init(.pizza, tab: .item(systemImage: "2.circle", title: "Pizza"))
])
```

Your `ContentView` should look like this:

```swift
import SwiftUI
import kindaSwiftUI

struct ContentView: View {
    
    @StateObject private var modalDependencyLinker = ModalDependencyLinker()
    
    var body: some View {
        TabRouterStack<Destination, Tab>([
            .init(.croissant, tab: .item(systemImage: "1.circle", title: "Croissant")),
            .init(.pizza, tab: .item(systemImage: "2.circle", title: "Pizza"))
        ])
        .environmentObject(modalDependencyLinker)
    }
}
```

> Note: Using the `ModalDependencyLinker` is only required if you're injecting dependency int a model at some point in your navigation.

## CustomTabRouterStack

You may choose to use a custom tab view. The steps are nearly the same as with setting up `TabRouterStack`.

First create a `CustomTab` that adheres to the `RouterTab` protocol.

```swift
#if os(iOS) || os(watchOS)
public enum CustomTab: RouterTab {
    
    case item(systemImage: String, title: String)
    
    public var body: some View {
        switch self {
        case .item(let systemImage, let title):
            tabItem(systemImage: systemImage, title: title)
        }
    }
    
    @ViewBuilder
    func tabItem(systemImage: String, title: String) -> some View {
        HStack {
            Image(systemName: systemImage)
                .imageScale(.large)
#if !os(watchOS)
            Text(title).bold()
#endif
        }
        .foregroundColor(.white)
        .padding(6)
        .background(content: {
            Color.orange
                .cornerRadius(8)
        })
        .padding(6)
    }
}
#endif
```

Next we need to create the `CustomUnselectedTab`. This will adhere to the `RouterUnselectedTab` protocol:

```swift
#if os(iOS) || os(watchOS)
public enum CustomUnselectedTab: RouterUnselectedTab {
    
    case item(systemImage: String, title: String)
    
    public var body: some View {
        switch self {
        case .item(let systemImage, let title):
            tabItem(systemImage: systemImage, title: title)
        }
    }
    
    @ViewBuilder
    func tabItem(systemImage: String, title: String) -> some View {
        HStack {
            Image(systemName: systemImage)
                .imageScale(.large)
#if !os(watchOS)
            Text(title)
#endif
        }
        .foregroundColor(.gray)
        .padding(12)
    }
}
#endif
```

Finally, let's add the `CustomTabRouterStack` to the `ContentView`

```swift
CustomTabRouterStack<Destination, CustomTab, CustomUnselectedTab>([
    .init(.croissant, tab: .item(systemImage: "1.circle.fill", title: "Croissant"), unselectedTab: .item(systemImage: "1.circle", title: "Croissant")),
    .init(.pizza, tab: .item(systemImage: "2.circle.fill", title: "Pizza"), unselectedTab: .item(systemImage: "2.circle", title: "Pizza"))
], tabSelection: 1)
```

> You can select the tab index that should be shown on both `TabRouterStack` and `CustomTabRouterStack` in the `tabSelection`

Your `ContentView` should look like this:

```swift
import SwiftUI
import kindaSwiftUI

struct ContentView: View {
    
    @StateObject private var modalDependencyLinker = ModalDependencyLinker()
    
    var body: some View {
        CustomTabRouterStack<Destination, CustomTab, CustomUnselectedTab>([
            .init(.croissant, tab: .item(systemImage: "1.circle.fill", title: "Croissant"), unselectedTab: .item(systemImage: "1.circle", title: "Croissant")),
            .init(.pizza, tab: .item(systemImage: "2.circle.fill", title: "Pizza"), unselectedTab: .item(systemImage: "2.circle", title: "Pizza"))
], tabSelection: 1)
        .environmentObject(modalDependencyLinker)
    }
}
```

> Note: Using the `ModalDependencyLinker` is only required if you're injecting dependency int a model at some point in your navigation.
