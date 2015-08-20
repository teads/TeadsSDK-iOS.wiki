###Summary
- [Display an inBoard in a Scroll View](#display-an-inboard-in-a-scroll-view)
  - [Step 1](#step-1)
  - [Step 2 - w/o autolayout](#step-2)
  - [Step 2 bis - w/ autolayout](#step-2-bis)
  - [Step 3](#step-3)
- [Receiving inBoard Delegate Callbacks](#receiving-inboard-delegate-callbacks)

###Display an inBoard in a Scroll View

####Step 1
Import the ```TeadsNativeVideo.h``` header file in your view controller's header file:

  ```objective-c
#import <TeadsSDK/TeadsNativeVideo.h>
  ```

Declare that your view controller implements the TeadsNativeVideoDelegate protocol :
  ```objective-c
@interface MyViewController : UIViewController <TeadsNativeVideoDelegate>
  ```
Declare a ```TeadsNativeVideo *teadsInBoard``` property : 
  ```objective-c
@property (nonatomic, strong) TeadsNativeVideo *teadsInBoard;
  ```


####Step 2 
Important : if you are using views with autolayout, go directly to <b>Step 2 bis</b> [<u>Using views with autolayout part</u>](#using-views-with-autolayout).

<b>Using views <u>without</u> autolayout</b>

Add the following code to your view controller's viewDidLoad method :

```objective-c
-(void)viewDidLoad{

  // ... your other -viewDidLoad code ..

  // Create the teadsInBoard with a PLACEMENT_ID, a UI element after which the inBoard will be displayed, a referenceView, a scrollView, a rootViewController and a delegate
  // The referenceView must be a UI element contained in the scrollView you provide, ideally the first on the top of your scrollView
  self.teadsInBoard = [[TeadsNativeVideo alloc] initInBoardWithPlacementId:@"YOUR_PLACEMENT_ID"  referenceView:self.labelForVideo scrollView:self.scrollView rootViewController:self delegate:self];
  ...
}
  ```

Parameters explanations : 
- referenceView : a UI element contained in the scrollView you provide, ideally the first on the top of your scrollView
- scrollView : the scrollView
- rootViewController : the main controller of current view
- delegate : the instance delegate of the scrollView

*(see [[Placement ID(s) Registration|Placement-IDs-Registration]] for more info about “YOUR_PLACEMENT_ID”)*

####Step 2 bis
#####Using views <u>with</u> autolayout

In your .xib or storyboard, add a UIView in your ScrollView between the elements of your choice.
The view should have a height of 0 and a width matching the with of the ScrollView.

Add the constraints between the UIView and the existing UI elements, and/or the UIView and the superview.

[[InBoardScrollView2b-1-addUIview.png]]

Pin on the UIView the height constraint

[[InBoardScrollView2b-2-PinHeight.png]]

And set a height constraint with Constant value of 0

[[InBoardScrollView2b-2-PinHeightResult.png]]

Create the referencing Outlet of the UIView and the height constraint in your controller.
```objective-c
@interface ViewController : UIViewController  <TeadsNativeVideoDelegate> {
 //your code...
}
 //your code...
@property (strong, nonatomic) IBOutlet UIView *inBoardView;
@property (strong, nonatomic) IBOutlet NSLayoutConstraint *inBoardConstraint;
...
@end
  ```

Link the UIView with the referencing Outlet ```IBOutlet UIView *inBoardView```

[[InBoardScrollView2b-3-LinkUIView.png]]

You can see the linked referencing Outlet for the UIView listed in the Connections inspector

[[InBoardScrollView2b-3-LinkUIViewResult.png]]

Link the contraint to the referencing Outlet ```NSLayoutConstraint *inBoardConstraint```

[[InBoardScrollView2b-4-LinkContraint.png]]

You can see the linked referencing Outlet for the constraint listed in the Connections inspector

[[InBoardScrollView2b-4-LinkContraintResult.png]]

Add the following code to your view controller's viewDidLoad method :

```objective-c
-(void)viewDidLoad{

  // ... your other -viewDidLoad code ..

  // Create the teadsInBoard with a PLACEMENT_ID, a UI element 'self.inBoardView created in your .xib or storyboard and linked to your controller, a scrollView, a rootViewController and a delegate
  self.teadsInBoard = [[TeadsNativeVideo alloc] initInBoardWithPlacementId:@"YOUR_PLACEMENT_ID" forPlaceHolder:self.inBoardView withHeightConstraint:self.inBoardConstraint scrollView:self.scrollView rootViewController:self delegate:self];
  ...
}
  ```

*(see [[Placement ID(s) Registration|Placement-IDs-Registration]] for more info about “YOUR_PLACEMENT_ID”)*

####Step 3

Add the following code to your view controller's viewDidAppear and viewDidDisappear methods

```objective-c
-(void)viewDidAppear:(BOOL)animated {
  [super viewDidAppear:animated];

  // ... your other -viewDidAppear code ..

  //Check the status of your TeadsNativeVideo
  if (self.teadsInBoard.isLoaded) {
    //If loaded, let know your teadsInBoard that your view has appeared : it will take proper actions on video ad (play if displayed, pause if not, show if needed, etc..)
    [self.teadsInBoard viewControllerAppeared:self];    
  } else {
    // Call the load method to load the content of the ad inside the container
    [self.teadsInBoard load];
  }
}

-(void)viewDidDisappear:(BOOL)animated {
    [super viewDidDisappear:animated];
    
  // ... your other -viewDidDisappear code ..

    [self.teadsInBoard viewControllerDisappeared:self];
}
  ```

For further informations about inBoard and TeadsNativeVideo integration, you can [[go to Good Practices|Good-Practices]].


### Receiving InBoard Delegate Callbacks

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

/**
 * NativeVideo did clean (all related resoures have been removed)
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoDidClean:(TeadsNativeVideo *)nativeVideo;
  ```