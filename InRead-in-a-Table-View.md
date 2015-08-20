###Summary
- [Display an inRead in a Table View](#display-an-inread-in-a-table-view)
  - [Step 1 - Imports and properties](#step-1)
  - [Step 2 - Init](#step-2)
  - [Step 3 - Load](#step-3)
- [Change inRead Table View indexPath](#change-inread-table-view-indexpath)
- [Receiving InRead Delegate Callbacks](#receiving-inread-delegate-callbacks)


###Display an inRead in a Table View

####Step 1
Import the ```TeadsNativeVideo.h``` header file in your view controller's header file:

  ```objective-c
#import <TeadsSDK/TeadsNativeVideo.h>
  ```

Declare that your tableview controller implements the TeadsNativeVideoDelegate protocol :
  ```objective-c
@interface MyViewController : UITableViewController <TeadsNativeVideoDelegate>
  ```
Declare a ```TeadsNativeVideo *teadsInRead``` property :
  ```objective-c
@property (nonatomic, strong) TeadsNativeVideo *teadsInRead;
  ```

####Step 2 
Add the following code to your view controller's viewDidLoad method :

```objective-c
-(void)viewDidLoad{

  // ... your other -viewDidLoad code ..

  //Create an NSIndexPath, it will be used to place the ad in the table view
  NSIndexPath *pathForTeadsInRead = [NSIndexPath indexPathForRow:2 inSection:0];

  // Create the teadsInRead with a PLACEMENT_ID, an IndexPath, a tableView, a rootViewController and a delegate
  self.teadsInRead = [[TeadsNativeVideo alloc] initInReadWithPlacementId:@"YOUR_PLACEMENT_ID" insertionIndexPath:pathForTeadsInRead tableView:self.tableView rootViewController:self delegate:self];
  ...
}
  ```

*(see [[Placement ID(s) Registration|Placement-IDs-Registration]] for more info about “YOUR_PLACEMENT_ID”)*

####Step 3

You can now call  ```load``` method to load your inRead. It will be displayed on screen when its location in tableview is presented.

<u>**Important note :**</u> if your tableview data is loaded **asynchronously**, you should make the ```load``` call **once your data is loaded in your tableview**. 

You can do it in your view controller's viewDidAppear and viewDidDisappear methods :

```objective-c
-(void)viewDidAppear:(BOOL)animated {
  [super viewDidAppear];

  // ... your other -viewDidAppear code ..

  //Check the status of your TeadsNativeVideo
  if (self.teadsInRead.isLoaded) {
    //If loaded, let know your teadsInRead that your view has appeared : it will take proper actions on video ad (play if displayed, pause if not, show if needed, etc..)
    [self.teadsInRead viewControllerAppeared:self];    
  } else {
    // Call the load method to load the content of the ad inside the container
    [self.teadsInRead load];
  }
}

-(void)viewDidDisappear:(BOOL)animated {
    [super viewDidDisappear];
    
  // ... your other -viewDidDisappear code ..

    [self.teadsInRead viewControllerDisappeared:self];
}
  ```


For further informations about inRead and TeadsNativeVideo integration, you can [[go to Good Practices|Good-Practices]].


### Change inRead Table View indexPath

You can change the indexPath of your inRead **after init** if needed with ```setInReadInsertionIndexPath:``` method.

<u>Note</u> : ```setInReadInsertionIndexPath:``` must be called **before ```load``` call**.

```objective-c
  NSIndexPath *newIndexPathForTeadsInRead = [NSIndexPath indexPathForRow:6 inSection:0];

  [self.teadsInRead setInReadInsertionIndexPath:newIndexPathForTeadsInRead];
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