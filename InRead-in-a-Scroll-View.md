###Summary
- [Display an inRead in a Scroll View](#display-an-inread-in-a-scroll-view)
  - [Step 1](#step-1)
  - [Step 2 - w/o autolayout](#step-2)
  - [Step 2 bis - w/ autolayout](#step-2-bis)
  - [Step 3](#step-3)
- [Receiving InRead Delegate Callbacks](#receiving-inread-delegate-callbacks)

###Display an inRead in a Scroll View

####Step 1
Import the ```TeadsNativeVideo.h``` header file in your view controller's header file:

  ```objective-c
#import <TeadsSDK/TeadsNativeVideo.h>
  ```

Declare a ```TeadsNativeVideo *teadsInRead``` property, and a boolean to track your ad status :
  ```objective-c
@property (nonatomic, strong) TeadsNativeVideo *teadsInRead;
@property (assign, nonatomic) BOOL adExperienceLoaded;
  ```
*(see [[Good Practices : track your video ad status |Good-Practices#track-your-video-ad-status]] to know when to set the tracking boolean)*

####Step 2 
Important : if you are using views with autolayout, go directly to <b>Step 2 bis</b> [<u>Using views with autolayout part</u>](#using-views-with-autolayout).

<b>Using views <u>without</u> autolayout</b>

Add the following code to your view controller's viewDidLoad method :

```objective-c
-(void)viewDidLoad{

  // ... your other -viewDidLoad code ..

  //Your custom ad tracking status : the ad is not loaded yet
  self.adExperienceLoaded = NO;

  // Create the teadsInRead with a PLACEMENT_ID, a UI element after which the inRead will be displayed, a scrollView, a rootViewController and a delegate
  self.teadsInRead = [[TeadsNativeVideo alloc] initInReadWithPlacementId:@"YOUR_PLACEMENT_ID"  afterView:self.labelForVideo scrollView:self.scrollView rootViewController:self delegate:self];
  ...
}
  ```

*(see [[Placement ID(s) Registration|Placement-IDs-Registration]] for more info about “YOUR_PLACEMENT_ID”)*

####Step 2 bis
#####Using views <u>with</u> autolayout

In your .xib or storyboard, add a UIView in your ScrollView between the elements of your choice.
The view should have a height of 0 and a width matching the with of the ScrollView.

Add the constraints between the UIView and the existing UI elements, and/or the UIView and the superview.

[[InReadScrollView2b-1-addUIview.png]]

Add on the UIView a height constraint with Constant value of 0.

[[InReadScrollView2b-2-PinHeight.png]]

Create the referencing Outlet of the UIView and the height constraint in your controller.
```objective-c
@interface ViewController : UIViewController  <TeadsNativeVideoDelegate> {
 //your code...
}
 //your code...
@property (strong, nonatomic) IBOutlet UIView *inReadView;
@property (strong, nonatomic) IBOutlet NSLayoutConstraint *inReadConstraint;
...
@end
  ```

Link the UIView with the referencing Outlet ```IBOutlet UIView *inReadView```

[[InReadScrollView2b-3-LinkUIView.png]]

You can see the linked referencing Outlet for the UIView listed in the Connections inspector

[[InReadScrollView2b-3-LinkUIViewResult.png]]

Link the contraint to the referencing Outlet ```NSLayoutConstraint *inReadConstraint```

[[InReadScrollView2b-4-LinkContraint.png]]

You can see the linked referencing Outlet for the constraint listed in the Connections inspector

[[InReadScrollView2b-4-LinkContraintResult.png]]

Add the following code to your view controller's viewDidLoad method :

```objective-c
-(void)viewDidLoad{

  // ... your other -viewDidLoad code ..

  //Your custom ad tracking status : the ad is not loaded yet
  self.adExperienceLoaded = NO;

  // Create the teadsInRead with a PLACEMENT_ID, a UI element 'self.inReadView created in your .xib or storyboard and linked to your controller, a scrollView, a rootViewController and a delegate
  self.teadsInRead = [[TeadsNativeVideo alloc] initInReadWithPlacementId:@"YOUR_PLACEMENT_ID" forPlaceHolder:self.inReadView withHeightConstraint:self.inReadConstraint scrollView:self.scrollView rootViewController:self delegate:self];
  ...
}
  ```

*(see [[Placement ID(s) Registration|Placement-IDs-Registration]] for more info about “YOUR_PLACEMENT_ID”)*

For further informations about inRead and TeadsNativeVideo integration, you can [[go to Good Practices|Good-Practices]].

####Step 3
You can use a boolean to [[track your video ad status|Good-Practices#track-your-video-ad-status]].
```objective-c 
@property (assign, nonatomic) BOOL adExperienceLoaded;
```

Add then the following code to your view controller's viewDidAppear to load the ad.

```objective-c
-(void)viewDidAppear:(BOOL)animated {
  [super viewDidAppear];

  // ... your other -viewDidAppear code ..

  //Check the status of your TeadsNativeVideo
  if (self.adExperienceLoaded) {
    //If loaded, let know your teadsInRead that your view has appeared : it will take proper actions on video ad (play if displayed, pause if not, show if needed, etc..)
    [self.teadsInRead viewControllerAppeared:self];    
  } else {
    // Call the load method to load the content of the ad inside the container
    [self.teadsInRead load];
  }
}
```

**The publisher has the responsibility of the `load` method call: not do to it if the TeadsNativeVideo object is already loaded or presented.**

_Depending on your application's view hierarchy, you should test the TeadsNativeVideo object status : read [[Track your video ad status|Good-Practices#track-your-video-ad-status]] to see a way to do so._

You can call `viewControllerDisappeared:self:` method in viewDidDisappear inRead, in this case the ad will keep its current status to be able to be resumed later if needed.

```objective-c
-(void)viewDidDisappear:(BOOL)animated {
    [super viewDidDisappear];
    
   // ... your other -viewDidDisappear code ..
  if (self.adExperienceLoaded) {
    [self.teadsInRead viewControllerDisappeared:self];
  }
}
  ```

### Receiving InRead Delegate Callbacks

TeadsNativeVideoDelegate includes a variety of optional callbacks that you may choose to implement in your view controller. Using these delegate methods, you can be notified of events such as when an ad has successfully loaded, or when the ad is about to present or dismiss a modal view.

  ```objective-c
#pragma mark - TeadsNativeVideoDelegate

 @optional


/**
 * NativeVideo Failed to Load
 *
 * @param interstitial  : the TeadsNativeVideo object
 * @param error         : the TeadsError object
 */
- (void)teadsNativeVideo:(TeadsNativeVideo *)nativeVideo didFailLoading:(TeadsError *)error;

/**
 * NativeVideo Will Load (loading)
 *
 * @param interstitial  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoWillLoad:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Did Load (loaded successfully)
 *
 * @param interstitial  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoDidLoad:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Will Start Playing (loading)
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoWillStart:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Did Start Playing (playing)
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoDidStart:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Will Stop Playing (stopping)
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoWillStop:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Did Stop Playing (stopped)
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoDidStop:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Did Pause (paused)
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoDidPause:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Did Resume (playing)
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoDidResume:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Did Mute Sound
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoDidMute:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Did Unmute Sound
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoDidUnmute:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Will expand
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoWillExpand:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Did expand
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoDidExpand:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Will collapse
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoWillCollapse:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo did collapse
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoDidCollapse:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo was clicked
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoWasClicked:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Did Stop Playing (stopped)
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoDidClickBrowserClose:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Will Take Over Fullscreen
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoWillTakeOverFullScreen:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Did Take Over Fullscreen
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoDidTakeOverFullScreen:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Will Dismiss Fullscreen
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoWillDismissFullscreen:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Did Dismiss Fullscreen
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoDidDismissFullscreen:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Skip Button Was Tapped (skip button pressed)
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoSkipButtonTapped:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Skip Button Did Show (skip button appeared)
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoSkipButtonDidShow:(TeadsNativeVideo *)nativeVideo;
  ```