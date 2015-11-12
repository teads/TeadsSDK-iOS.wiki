###Summary
- [Display an inRead in a Web View](#display-an-inread-in-a-web-view)
- [Particular integrations](#particular-integrations)
- [Receiving InRead Delegate Callbacks](#receiving-inread-delegate-callbacks)

###Display an inRead in a Web View

Import the ```TeadsNativeVideo.h``` header file in your view controller's header file:

  ```objective-c
#import <TeadsSDK/TeadsNativeVideo.h>
  ```

Declare that your view controller implements the TeadsNativeVideoDelegate protocol :
  ```objective-c
@interface MyViewController : UIViewController <UIWebViewDelegate, TeadsNativeVideoDelegate>
  ```
Declare a ```TeadsNativeVideo *teadsInRead``` property :
  ```objective-c
@property (nonatomic, strong) TeadsNativeVideo *teadsInRead;
  ```

Add the following code to your view controller's viewDidLoad method :

```objective-c
-(void)viewDidLoad{

  // ... your other -viewDidLoad code ..

  // Create the teadsInRead with a PLACEMENT_ID, a PlaceHolder Text, an UIWebView, a rootViewController and a delegate
  self.teadsInRead = [[TeadsNativeVideo alloc] initInReadWithPlacementId:@"YOUR_PLACEMENT_ID" placeholderText:@"YOUR_PLACEHOLDER" uiWebView:self.webView rootViewController:self delegate:self]; 
  ...
}
  ```

<u>**Note for WKWebView**</u>

If you are using a WKWebView, only the init method differs from using a UIWebView (everything else is the same) : 
```objective-c
  self.teadsInRead = [[TeadsNativeVideo alloc] initInReadWithPlacementId:@"YOUR_PLACEMENT_ID" placeholderText:@"YOUR_PLACEHOLDER" wkWebView:self.wkWebView rootViewController:self delegate:self]; 
  ```


**Explanations for “YOUR_PLACEHOLDER”**

_“YOUR_PLACEHOLDER”_ can be an empty string : the script will automatically calculate the right place for the inRead ad to be displayed.

_“YOUR_PLACEHOLDER”_ can also be a NSString containing a CSS-based syntax, used to target the HTML node that will be used to place the inRead ad. 

* Target a HTML node with parameter ```id="myElementID"```:
    ```objective-c
@"#myElementID"
```

* Target the first `<p></p>` node in the node with ```class="myClass"```:
    ```objective-c
@".myClass > p"
```

*(see [[Placement ID(s) Registration|Placement-IDs-Registration]] for more info about “YOUR_PLACEMENT_ID”)*

Add the following code to your view controller's viewDidAppear and viewDidDisappear methods

```objective-c
-(void)viewDidAppear:(BOOL)animated {
  [super viewDidAppear:animated];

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
    [super viewDidDisappear:animated];
    
  // ... your other -viewDidDisappear code ..

    [self.teadsInRead viewControllerDisappeared:self];
}
  ```


For further informations about inRead and TeadsNativeVideo integration, you can [[go to Good Practices|Good-Practices]].

### Particular integrations

#### Setting webview delegate

For some reason if you are setting the webview delegate, this must be made before instantiating your inRead

```objective-c
//setting webview delegate before initInBoardWithPlacementId
self.webView.delegate = self;
...

// Once webview.delegate has been set : create the teadsInRead with a PLACEMENT_ID, a PlaceHolder Text, an UIWebView, a rootViewController and a delegate
self.teadsInRead = [[TeadsNativeVideo alloc] initInReadWithPlacementId:@"YOUR_PLACEMENT_ID" placeholderText:@"YOUR_PLACEHOLDER" uiWebView:self.webView rootViewController:self delegate:self]; 

  ```
#### Embedded WebView

For some reason you may have embedded your WebView in another scrollable element (ScrollView, TableView).

**What to do in this case**

After you initiated your inBoard, you should use method ```setAltScrollView:``` to specify the main parent scrollable UI element :

```objective-c
// Create the teadsInRead with a PLACEMENT_ID, a PlaceHolder Text, an UIWebView, a rootViewController and a delegate
self.teadsInRead = [[TeadsNativeVideo alloc] initInReadWithPlacementId:@"YOUR_PLACEMENT_ID" placeholderText:@"YOUR_PLACEHOLDER" uiWebView:self.webView rootViewController:self delegate:self]; 

[self.teadsInRead setAltScrollView:self.scrollView];
...
  ```

Then, you will have to pass the ScrollViewDidScroll events from your main scrollView to the webView : 
```objective-c
self.scrollView.delegate = self;

[...]

-(void)scrollViewDidScroll:(UIScrollView *)scrollView {
   [self.webView scrollViewDidScroll:scrollView];
}
```

In that case, the WebView is a subview of ```self.scrollView```, and ```self.scrollView``` itself is not a subview of another scrollable UI element.

**Requisites**
- WebView scroll have to be disabled
- The UI element matching our ```self.scrollView``` have to be the main scrollable element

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
 * NativeVideo failed to find a slot in web view
 *
 * @param interstitial  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoFailedToFindAvailableSlot:(TeadsNativeVideo *)nativeVideo;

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