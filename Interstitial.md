Interstitial ad placements differ from their inRead, inBoard and banner counterparts in that they typically provide a full-screen interactive experience. These are usually presented modally and take over the app experience while providing a way to return to the application. 

To show an interstitial you will need to create an TeadsInterstitial object.

###Display an Interstitial

Import the ```TeadsInterstitial.h``` header file in your view controller's header file:

  ```objective-c
#import <TeadsSDK/TeadsInterstitial.h>
  ```

Declare that your view controller implements the TeadsInterstitialDelegate protocol :
  ```objective-c
@interface MyViewController : UIViewController <TeadsInterstitialDelegate>
  ```
Declare a ```TeadsInterstitial *teadsInterstitial```  :
  ```objective-c
@property (nonatomic, strong) TeadsInterstitial *teadsInterstitial;
  ```


Then, add the following code to your view controller's viewDidLoad method : 

  ```objective-c
-(void)viewDidLoad{

  // ... your other -viewDidLoad code ..

  // Create the teadsInterstitial with a PLACEMENT_ID, a frame, a rootViewController and a delegate
  self.teadsInterstitial = [[TeadsInterstitial alloc] initWithPlacementId:@"YOUR_PLACEMENT_ID" rootViewController:self delegate:self];
}
  ```
*(see [[Placement ID(s) Registration|Placement-IDs-Registration]] for more info about “YOUR_PLACEMENT_ID”)*

Now that you have a reference to a ```teadsInterstitial``` you can use the ```load``` method to load the content of the interstitial.

  ```objective-c
[self.teadsInterstitial load];
  ```
Calling the ```load``` method won’t display the ad straight away. It will load the content before you can show it.

In order to show the ad, you will need to wait for the interstitial to be properly loaded and then call `show` method : 
 
  ```objective-c
[self.teadsInterstitial show];
  ```

If you want to show as soon as it is available, you can make the `show` call in `teadsInterstitialDidLoad:` delegate callback method.

  ```objective-c
- (void)teadsInterstitialDidLoad:(TeadsInterstitial *)interstitial{
  
  // ... your other code ..

  // Present the ad modally
  [self.teadsInterstitial show];
}
  ```

### Receiving Interstitial Delegate Callbacks

TeadsInterstitialDelegate includes a variety of optional callbacks that you may choose to implement in your view controller. Using these delegate methods, you can be notified of events such as when an ad has successfully loaded, or when the ad is about to present or dismiss a modal view.

  ```objective-c
#pragma mark - TeadsInterstitialDelegate

 @required

/**
 * Mandatory: return the viewController that will be used for modal presentation
 *
 * @param interstitial  : the TeadsInterstitial object
 */
- (UIViewController*)viewControllerForModalPresentation:(TeadsInterstitial *)interstitial;

@optional

/**
 * Interstitial Failed to Load
 *
 * @param interstitial  : the TeadsInterstitial object
 * @param error         : the EbzError object
 */
- (void)teadsInterstitial:(TeadsInterstitial *)interstitial didFailLoading:(TeadsError *)error;

/**
 * Interstitial Will Load (loading)
 *
 * @param interstitial  : the TeadsInterstitial object
 */
- (void)teadsInterstitialWillLoad:(TeadsInterstitial *)interstitial;

/**
 * Interstitial Did Load (loaded successfully)
 *
 * @param interstitial  : the TeadsInterstitial object
 */
- (void)teadsInterstitialDidLoad:(TeadsInterstitial *)interstitial;

/**
 * Interstitial Will Take Over Fullscreen (showing)
 *
 * @param interstitial  : the TeadsInterstitial object
 */
- (void)teadsInterstitialWillTakeOverFullScreen:(TeadsInterstitial *)interstitial;

/**
 * Interstitial Did Take Over Fullscreen (shown)
 *
 * @param interstitial  : the TeadsInterstitial object
 */
- (void)teadsInterstitialDidTakeOverFullScreen:(TeadsInterstitial *)interstitial;

/**
 * Interstitial Did mute Sound
 *
 * @param interstitial  : the TeadsInterstitial object
 */
- (void)teadsInterstitialDidMute:(TeadsInterstitial *)interstitial;

/**
 * Interstitial Did unmute Sound
 *
 * @param interstitial  : the TeadsInterstitial object
 */
- (void)teadsInterstitialDidUnmute:(TeadsInterstitial *)interstitial;

/**
 * Interstitial Will Dismiss Fullscreen (closing)
 *
 * @param interstitial  : the TeadsInterstitial object
 */
- (void)teadsInterstitialWillDismissFullScreen:(TeadsInterstitial *)interstitial;

/**
 * Interstitial Did Dismiss Fullscreen (closed)
 *
 * @param interstitial The TeadsInterstitial object
 */
- (void)teadsInterstitialDidDismissFullScreen:(TeadsInterstitial *)interstitial;

/**
 * Interstitial Unlocked Reward
 *
 * @param interstitial  : the TeadsInterstitial object
 */
- (void)teadsInterstitialRewardUnlocked:(TeadsInterstitial *)interstitial;

/**
 * Interstitial Did Clean
 *
 * @param interstitial  : the TeadsInterstitial object
 */
- (void)teadsInterstitialDidClean:(TeadsInterstitial *)interstitial;
  ```