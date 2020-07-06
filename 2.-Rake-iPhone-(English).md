> This English document is deprecated. Please check the Korean document.

***

## Rake-iPhone


_Read this in other languages: [한국어](https://github.com/skpdi/rake-document/wiki/2.-Rake-iPhone-(%ED%95%9C%EA%B5%AD%EC%96%B4)), [English](https://github.com/skpdi/rake-document/wiki/2.-Rake-iPhone-(English))_

***

This document is an instruction for the newest version of Rake iPhone ([rake-iPhone-1.10.1](https://github.com/skpdi/rake-iphone/blob/master/Framework/Rake1.10.1.zip)) 

- Please refer to [Rake.h](http://skpdi.github.io/rake-iphone/Documentation/Rake_h/index.html) for an instruction for the whole API.
- **Rake** is used with **Sentinel-Shuttle**. Please refer [here](https://github.com/skpdi/sentinel-document/wiki/Sentinel-Shuttle) for the Shuttle instruction.
- Current version supports iOS9 or later, Xcode10 or later environment.

## Contents
- [Settings](https://github.com/skpdi/rake-document/wiki/2.-Rake-iPhone-(English)#Settings)
- [Basics](https://github.com/skpdi/rake-document/wiki/2.-Rake-iPhone-(English)#Basics)
- [Usage](https://github.com/skpdi/rake-document/wiki/2.-Rake-iPhone-(English)#Usage)
- [Option: Background Flush](https://github.com/skpdi/rake-document/wiki/2.-Rake-iPhone-(%ED%95%9C%EA%B5%AD%EC%96%B4)#Option:-Background-Flush)
- [Option: How to collect AD ID automatically for DMP analysis](https://github.com/skpdi/rake-document/wiki/2.-Rake-iPhone-(English)#Option:-How-to-collect-AD-ID-automatically-for-DMP-analysis)

<br/>

## Settings

- Download **Sentinel-Shuttle** `.h`, `.m` file from the *Sentinel* website and add to the Xcode project.
- Dowload the newest version of **Rake-iPhone** from the link above and add to the Xcode Project. Select Rake.framework and add to the File Navigation in the X code project. Make sure to select 'Copy items if needed' option. Then, click Finish.
- Must use **[ARC](https://developer.apple.com/library/ios/documentation/Swift/Conceptual/Swift_Programming_Language/AutomaticReferenceCounting.htm)**

## Basics

If `[Rake track]`is called, a log would be saved to Queue. `flush`would be done either by calling `flush` explicitly or by a scheduler running periodically (Default:60 seconds). (Under the develop environment, `flush` is done as soon as `track`. )

`UIApplicationDelegate` methods are written in **Rake-iPhone** to  transfer and collect the logs automatically when an application enters background or terminates. Therefore, an additional code regarding to Application life cycle is not needed.
- If an application  enters background (`applicationDidEnterBackground)` or terminates `(applicationWillTerminate)`, it would `archive` `track` logs and save the file and stop `flush` action. 
- If an application becomes active (`applicationDidBecomeActive`) or enters foreground `(applicationWillEnterForeground)`, it would `unarchive` saved logs and restart `flush` action. 

In short, if an application enters background or is shut-down, logs would be saved to the file, and if an application enters foreground or starts newly, it would re-read logs and send to the server. 

## Usage

**Rake** is used with **Sentinel-Shuttle**. **Shuttle** is *POJO* (=*DTO*, *VO*) which helps to leave logs corresponding to the format defined by a log designer. Since a **Token** used in **Rake** is given for each **Shuttle**, **Rake** cannot be used without **Shuttle**. 

#### Objective-C example

Add Shuttle header file (`.h`) and implementation file (`.m`) downloaded from Sentinel website and Rake-iPhone library to the Xcode project. 
First, initialize Rake Instance in the *AppDelegate*.
```objective-c
#import "AppDelegate.h"
#import <Rake/Rake.h>
@interface AppDelegate ()

@end

@implementation AppDelegate


- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // Initialize Rake instance.
    // Add a token given from the Sentinel (Make sure to check whether the token is a develop token/live token)
    // Be aware that if andUseDevServer setting is true, it would try to transfer logs to develop server. 
    [Rake sharedInstanceWithToken: @"your-rake-token" andUseDevServer: YES];
    return YES;
}
```
> The above is an initialization method for a representative instance that is commonly used by apps, so do this when you only have one Rake Token.
> When declaring multiple instances using multiple rake tokens, declare Rake instances as follows:
```objective-c
@property (strong, nonatomic) Rake *rake1;
@property (strong, nonatomic) Rake *rake2;
...

// Do not use [Rake sharedInstanceWithToken:andUseDevServer].
self.rake1 = [[Rake alloc] initWithToken:@"your-rake-token1" andUseDevServer:YES];
self.rake2 = [[Rake alloc] initWithToken:@"your-rake-token2" andUseDevServer:YES];
```
Next, follow the example below. It describes how to use Rake Instance at the *View Controller* where to leave log. 
Please refer to an annotation for an instruction on how to use API. Please refer to [rake-iOS-example-Objc](https://github.com/skpdi/rake-iphone/tree/master/rake-iOS-example-Objc) for an example project. 
```objective-c
#import <Rake/Rake.h>
#import "ViewController.h"
#import "DiRakeClientTestIOsSentinelShuttle.h"

@interface ViewController ()
@property (weak, nonatomic) IBOutlet UIButton *btnTrack;
@property (weak, nonatomic) IBOutlet UIButton *btnFlush;
@property (strong, nonatomic) Rake *rake;

@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    // Get the Rake Instance.
    self.rake = [Rake sharedInstance];
}
...

- (IBAction)actionBtnTrack:(id)sender {
    // Enter value after creating Shuttle.
    RakeClientTestSentinelShuttle* shuttle = [[DiRakeClientTestIOsSentinelShuttle alloc] init];
    [shuttle ab_test_group:@"1"];

    // If calling track, automatically collected information (for example, device_id, mdn) and value entered by user would be filled in the Shuttle and be saved to the File.
    // If it is a develop mode, logs would be transferred immediately to the server. If it is a live mode, logs would be transferred to the server when calling flush() or expiration of timer(Default: 60 seconds). 
    [self.rake track: [shuttle toNSDictionary]];

    // To check Shuttle with value.
    NSLog(@"%@", [shuttle toJSONString]);
}

- (IBAction)actionBtnFlush:(id)sender {
    // Transfer logs to server.
    [self.rake flush];
}

@end
```


#### Swift example

Add the Swift file (`.swift`) of Shuttle downloaded from Sentinel website and Rake-iPhone library to the Xcode Project. 

As the library is written in Objective-C, if Rake-iPhone is used in the Swift environment, you need to create "{your_project_name}-Bridging-Header.h" file with contents below and add to X code project.
```Swift
#import <Rake/Rake.h> // Rake Library Header
```

Next, initialize Rake Instance in the *AppDelegate*.
``` Swift
import UIKit

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

    var window: UIWindow?

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        // Initialize Rake instance.
        // Add a token given from the Sentinel (Make sure to check whether the token is a develop token/live token)
        // Be aware that if andUseDevServer setting is true, it would try to transfer logs to develop server.
        Rake.sharedInstance(withToken: "your-rake-token", andUseDevServer: true)
        
        return true
    }
    ...
}
```
> The above is an initialization method for a representative instance that is commonly used by apps, so do this when you only have one Rake Token.
> When declaring multiple instances using multiple rake tokens, declare Rake Instances as follows:
```swift
var rake1: Rake?
var rake2: Rake?
...

// Do not use Rake.sharedInstance(token:String, andUseDevServer:Bool)
rake1 = Rake.init(token: "your-rake-token1", andUseDevServer: true)
rake2 = Rake.init(token: "your-rake-token2", andUseDevServer: true)
```

The example below describes how to use Rake Instance at the *View Controller* where to leave logs. 
Please refer to an annotation for an instruction on how to use API. 
Please refer to [rake-iOS-example-Swift](https://github.com/skpdi/rake-iphone/tree/master/rake-iOS-example-Swift) for an example project. 
``` Swift
import UIKit
class ViewController: UIViewController {

    @IBOutlet weak var btnTrack: UIButton!
    @IBOutlet weak var btnFlush: UIButton!

    var rake: Rake?
    
    override func viewDidLoad() {
        super.viewDidLoad()
        // Get the Rake Instance
        rake = Rake.sharedInstance()
    }

...

    @IBAction func actionBtnTrack(_ sender: AnyObject) {
	do {
            // Enter values after creating Shuttle.
            let shuttle = DiRakeClientTestIOsSentinelShuttle()
	    shuttle?.ab_test_group("1")
            // If track is called, automatically collected information (for example, deveice_id, mdn) and value entered by user would be filled in the Shuttle and saved to the file. 
            // If it is a develop mode, logs would be transferred to the Shuttle immediately. If it is a live mode, logs would be transferred to the Shuttle when flush() is called or the timer (Default: 60 seconds) is expired. 
            try rake?.track(shuttle.toDictionary())

            // To check the Shuttle with value.
	    print("\(shuttle?.toJSONString())")
        } catch let error {
            print("\(error)")
        }
    }

    @IBAction func actionBtnFlush(_ sender: AnyObject) {
        // Transfer logs to the server.
        rake?.flush()
    }
}
```
## Option: Background Flush
Rake iPhone stops `flush` by default when the app enters the background (Please refer to [Basics](https://github.com/skpdi/rake-document/wiki/2.-Rake-iPhone-(English)#Basics) above). 
However, if necessary, you can add additional settings to enable flushing even after your app enters the background. Please refer to the guide below.
<br/><br/>
After selecting the iOS Target App, **select one or more Background Modes** with **Background Modes ON** in **Capabilities** settings. Next, change the `flushOnBackground` value for the Rake instance as shown below.
#### Objective-C example
```objective-c
@property (strong, nonatomic) Rake *rake;
 
...
 
_rake = [Rake sharedInstance];
_rake.flushOnBackgrund = YES; // You must set flushOnBackground to YES to activate the flush timer even when entering the background.
```
####  Swift example
```swift
var rake: Rake?
 
...
 
rake = Rake.sharedInstance()
rake?.flushOnBackground = true // You must set flushOnBackground to true to activate the flush timer even when entering the background.
```

## Option: How to collect AD ID automatically for DMP analysis
When using IDFA (IDFA, IDentifier Advertisement) automatic collection function -for SK Planet DMP analysis- , the following additional settings should be made.
> If the Shuttle library used with Rake has a field called **dmpc**, and you want to collect a log with the IDFA value automatically filled in the field, do the following:
<br/>

First, **AdSupport.framework** is required for IDFA collection. After selecting the iOS Target app, go to **General> Linked Frameworks and Libraries** and add **AdSupport.framework**.

Next, call the `setDmpMode` function on the Rake instance to activate the ad ID collection function as shown in the example below.


#### Objective-C example
``` objective-c
@property (strong, nonatomic) Rake *rake;
 
...
 
_rake = [Rake sharedInstance];
[_rake setDmpMode:YES]; // Pass YES as argument to activate DMP mode. Otherwise, the IDFA value is not collected.
```

####  Swift example
```swift
var rake: Rake?
 
...
 
rake = Rake.sharedInstance()
rake?.setDmpMode(true) // Pass true as argument to activate DMP mode. Otherwise, the IDFA value is not collected.
```

#### 
Precautions
- ***According to the [Apple policy](https://developer.apple.com/documentation/adsupport/asidentifiermanager), if the user has set the terminal to 'opt out of interest-based advertising' or 'deselect ad customization', IDFA value collection will not be possible even if the above implementation is done..***