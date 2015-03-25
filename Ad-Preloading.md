##TeadsAdFactory

Teads SDK offers you the possibility to preload ads whenever you want, and use them anytime you want.

- [Restrictions](#restrictions)
- [Teads Ad Factory Implementation](#teads-ad-factory-implementation)
  - [Native video ad preloading](#native-video-ad-preloading)
  - [Fullscreen video ad preloading](#fullscreen-video-ad-preloading)
- [Show a preloaded video](#show-a-preloaded-video)
  - [Native Video](#native-video)
  - [Fullscreen Video](#fullscreen-video)
- [Receiving Teads Ad Factory Delegate Callbacks](#receiving-teads-ad-factory-delegate-callbacks)

###Restrictions
<u>**Quantity limit**</u>

In Teads Ad Factory, the limit is up to **5 ad preloaded for each type**. 

This means you can preload **in Teads Ad Factory** a maximum of 5 native videos and 5 fullscreen videos with their respective PIDs.

Each video will be stored until it is consumed (loaded somewhere in your app), or until time limit for usage has expired.


<u>**Time limit**</u>

The time limit to use a preloaded video is **5 minutes**. After that, ad is removed from SDK caching system, and _teadsAdType:DidExpire:_ delegate method is triggered.

###Teads Ad Factory Implementation

<u>Implementation in your **.h file**</u>

```objective-c  
#import <TeadsSDK/TeadsAdFactory.h>

@interface MyViewController : UIViewController <TeadsAdFactoryDelegate>

@end
```

<u>Implementation in your **.m file**</u>

```objective-c 
-(void)viewDidLoad {
  // ... your other -viewDidLoad code ..
  
  [TeadsAdFactory setDelegate:self];
}
```

####Native video ad preloading

To preload a native video ad, do the following call :

```objective-c 
[TeadsAdFactory loadNativeVideoAdWithPid:@"YOUR_PLACEMENT_ID"];  
```


####Fullscreen video ad preloading

To preload a fullscreen ad, do the following call :

```objective-c 
[TeadsAdFactory loadFullscreenAdWithPid:@"YOUR_PLACEMENT_ID"];  
```

*(see [[Placement ID(s) Registration|Placement-IDs-Registration]] for more info about “YOUR_PLACEMENT_ID”)*


###Show a preloaded video

####Native Video

Just init your native video with your Placement ID as you would normally do _(read [[Native video|Native-video]] for native video implementations)_ . 

Then if you preloaded a native video ad with TeadsAdFactory providing this Placement ID and you want to use it : **call `loadFromFactory` <u>instead</u> of `load`** method of your native video when needed. 

E.g. for inBoard : 
```objective-c 
self.teadsinBoard = [[TeadsNativeVideo alloc] initInBoardWithPlacementId:@"YOUR_PLACEMENT_ID" tableView:self.tableView rootViewController:self delegate:self];
.
.
[self.teadsinBoard loadFromFactory];
```

Your native video will still receive Native Video Delegate Callbacks.

####Fullscreen video

Just init your fullscreen video with your Placement ID _(read [[Interstitial|Interstitial]] for fullscreen video implementations)_ . 

If you preloaded a fullscreen video ad with TeadsAdFactory providing this Placement ID and you want to use it : **call `loadFromFactory` <u>instead</u> of `load`** method of your fullscreen video when needed, and call normally `show` method to display ad.

E.g. for inSwipe : 
```objective-c 
self.teadsInSwipe = [[TeadsNativeVideo alloc] initInSwipeWithPlacementId:@"YOUR_PLACEMENT_ID" pageViewController:self insertionIndex:1 currentIndex:0 delegate:self];
.
.
[self.teadsInSwipe loadFromFactory];
```

Your fullscreen video will still receive Interstitial Delegate Callbacks.

###Receiving Teads Ad Factory Delegate Callbacks

```objective-c 
#pragma mark - TeadsAdFactoryDelegate delegates

/**
 * AdVideo Failed to Load Creative
 */
-(void)teadsAdType:(TeadsAdType)type withPid:(NSString *)pid didFailLoading:(TeadsError *)error {
    NSLog(@"Ad with pid %@ failed loading", pid);
}

/**
 * AdVideo Will Load (loading)
 */
-(void)teadsAdType:(TeadsAdType)type willLoad:(NSString *)pid {
    NSLog(@"Ad with pid %@ will load", pid);
}

/**
 * AdVideo Did Load (loaded successfully)
 */
-(void)teadsAdType:(TeadsAdType)type didLoad:(NSString *)pid {
    NSLog(@"Ad with pid %@ did load", pid);
}

/**
 * AdVideo Was Consumed (displayed and closed)
 */
-(void)teadsAdType:(TeadsAdType)type wasConsumed:(NSString *)pid {
    NSLog(@"Ad with pid %@ was consumed", pid);
}

/**
 * AdVideo Did Expire (Ad time to live in cache has expired)
 */
- (void)teadsAdType:(TeadsAdType)type DidExpire:(NSString *)pid {
    NSLog(@"Ad with pid %@ expired", pid);
}
```