### Requirements

- Swift 3+
- Install <a href="https://github.com/socketio/socket.io-client-swift">Socket.IO</a>

### Installation

- Add the ```hippodrome.swift``` in the Xcode project. 

## Configuration 

```
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
  // Override point for customization after application launch.
  hippodrome.sharedInstance.configure()
  return true
}
```

## API Calls

### Registration 

### Authentication

``` 
let authHandler: (Bool,Any) -> Void = { success, error in
   // Request handling 
}
hippodrome.sharedInstance.authenticate(username: "", password: "", handler: authHandler)
```
### Start MatchMaking

```
let handler: (HippodromeType, Any) -> Void = { type, data in
   switch type {
      case .JOIN_SESSION_FOUND:
         break
      case .SESSION_PRESTART:
         break
      case .SESSION_PLAYER_DISCONNECTED:
         break
      case .SESSION_FRAME:
         break
      case .SESSION_PLAYER_READY:
         break
      case .SESSION_PLAYER_NOT_READY:
         break
      default:
         break
  }
}
hippodrome.sharedInstance.readyForMatchMaking(handler: handler)
```

### Confirm Start - Precountdown

```
let gameHandler: (HippodromeType, Any) -> Void = { type, data in
   let arr = data as? [[String: Any]]
     switch type {
       case .SESSION_FRAME:  
          break
       case .SESSION_COUNTDOWN_START:
          break
       case .SESSION_COUNTDOWN_INTERVAL:
          break
       case .SESSION_GO:
          break
       case .SESSION_COMPLETED_OVERVIEW:
          break
       default:
          break
   }
}
hippodrome.sharedInstance.sessionPrestartConfirm(handler: gameHandler)
```

