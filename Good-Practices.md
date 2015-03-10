###Summary
- [Native video](#native-video)
  - [Allocate and load a native video](#allocate-and-load-a-native-video)
  - [Deallocate a native video](#deallocate-a-native-video)
  - [Track your video ad status](#track-your-video-ad-status)
  - [Pause/resume your video ad](#pauseresume-your-video-ad)
  - [Remove and release resources used by the ad](#remove-and-release-resources-used-by-the-ad)
- [Interstitial (inFlow)](#interstitial-inflow)
  - [Track your inFlow ad status](#track-your-inflow-ad-status)

###Native video

####Allocate and load a native video

The allocation of an inRead, inBoard, inFlow or inSwipe should be in `viewDidLoad`, and the `load` call should be placed in `viewDidAppear`

_E.g. inRead implementation in a scrollview_

_(For implementation of all ad formats in other elements, read [[Native video|Native-video]])_

```objective-c
-(void)viewDidLoad {
  // ... your other -viewDidLoad code ..

  // Create the teadsInRead with a PLACEMENT_ID, a UI element after which the inRead will be displayed, a scrollView, a rootViewController and a delegate
  self.teadsInRead = [[TeadsNativeVideo alloc] initInReadWithPlacementId:@"YOUR_PLACEMENT_ID"  afterView:self.labelForVideo scrollView:self.scrollView rootViewController:self delegate:self];
  ...
}

-(void)viewWillAppear:(BOOL)animated {
    [super viewWillAppear:animated];
    // ... your other -viewWillAppear code ..
    [self.teadsInRead load];
}
  ```

<u>**The publisher has the responsibility of the `load` method call: not do to it if the TeadsNativeVideo object is already loaded or presented.**</u>

Depending on your application's view hierarchy, you should test the TeadsNativeVideo object status : read [Track your video ad status](#track-your-video-ad-status) to see a way to do so.

####Deallocate a native video

If you want to deallocate a native video and all its content, you can call `clean` method : all elements related to native video will be cleaned, and if video frame has been presented it will be removed.

```objective-c 
[self.teadsInRead clean];
```

Best way to automatically clean native video, is to call `clean` method inside `-(void)dealloc {}` of your controller :

  ```objective-c
- (void)dealloc {
    [self.teadsInRead clean];
}
```

####Track your video ad status

Among many other ways, you can declare and use BOOL properties to keep a track of the current status of your ad.

  ```objective-c
@interface MyViewController : UIViewController <TeadsNativeVideoDelegate>

@property (assign, nonatomic) BOOL adIsLoaded;

@end
```
  
  And change their value when delegate methods are triggered

  ```objective-c
#pragma mark - TeadsNativeVideoDelegate

- (void)teadsNativeVideoDidLoad:(TeadsNativeVideo *)nativeVideo {
    self.adIsLoaded = YES;
}

-(void)teadsNativeVideoDidCollapse:(TeadsNativeVideo *)nativeVideo {
    self.adIsLoaded = NO;
}
```

####Pause/resume your video ad

* To suspend the video ad playback call `requestPause` method. 
Here the inRead play will be suspended when the view will disappear.
    ```objective-c
-(void)viewWillDisappear:(BOOL)animated {
      [super viewWillDisappear:animated];
      // ... your other -viewWillDisappear code ..

      [self.teadsInRead requestPause];
}
```

* To resume the playback of your video ad, call `requestPlay` method
Here the inRead play will resume when the view has appeared.

  _Prerequisite : `[self.teadsInRead load]` must have been called in a previous state of your view controller._
  ```objective-c
-(void)viewDidAppear:(BOOL)animated {
      [super viewDidAppear:animated];
      // ... your other -viewDidAppear code ..

      if(self.adIsLoaded) {
        [self.teadsInRead requestPlay];
      }
}
```

####Remove and release resources used by the ad

* For a simple removal of an ad, call `clean` method from the controller : 

  ```objective-c 
[self.teadsInRead clean]
```

* If a new view (e.g. a browser), resulting from an action on the ad, has been presented, to close the new view and remove the ad video, call `cleanWithViewController:` method  from the controller :

  ```objective-c 
[self.teadsInRead cleanWithViewController:self]
```


###Interstitial (inFlow)

You must call `show` method only when your insterstitial is loaded.

```objective-c 
//Teads Interstitial is loaded ?
if (self.teadsInterstitialIsLoaded) {
  //We show it
  [self.teadsInterstitial show];
}
```

####Track your inFlow ad status

You can use delegates methodes to track interstitial load state

```objective-c 
//Teads Interstitial is loaded ?
- (void)teadsInterstitial:(TeadsInterstitial *)interstitial didFailLoading:(TeadsError *)error {
    self.teadsInterstitialIsLoaded = NO;
}

// Interstitial Did Load (loaded successfully)
- (void)teadsInterstitialDidLoad:(TeadsInterstitial *)interstitial {
    self.teadsInterstitialIsLoaded = YES;
}

// Interstitial Did Dismiss Fullscreen (closed)
- (void)teadsInterstitialDidDismissFullScreen:(TeadsInterstitial *)interstitial {
    //has been dismissed : ad is not loaded anymore
    self.teadsInterstitialIsLoaded = NO;
}
```