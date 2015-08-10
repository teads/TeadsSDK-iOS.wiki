###Summary
- [What is the customizable Native Video](#what-is-the-customizable-native-video)
- [Quick customizable Native Video integration in a ScrollView](#quick-customizable-native-video-integration-in-a-scrollview)
  - [Step 1](#step-1)
  - [Step 2](#step-2)
  - [Step 3](#step-3)
- [Receiving InRead Delegate Callbacks](#receiving-inread-delegate-callbacks)

###_Note before using Custom Native Video_

_<font color="red">We recommend developers to firstly look into other Native Video formats : they provide an automated insertion system that might simplify the integration in your application, and might also directly fit your needs.</font>_

###What is the customizable Native Video

Each iOS application is different. You may are using iOS UI elements in a sophisticated way that won't allow our inRead or inBoard to simply automatically work.

Starting from this, we put at your disposal what we call the "Custom" Native Video : Its main goal is to give you our video player frame and its methods (to redefine size, make your own expanding animation etc..), and you will then just have to add it where you want it to be.

Check [in the demo project](https://github.com/teads/TeadsSDK-iOS) for a concrete implementation.

###Quick customizable Native Video integration in a ScrollView

####Step 1
Import the ```TeadsNativeVideo.h``` header file in your view controller's header file:

  ```objective-c
#import <TeadsSDK/TeadsNativeVideo.h>
  ```

Declare that your view controller implements the TeadsNativeVideoDelegate protocol :
  ```objective-c
@interface MyViewController : UIViewController <TeadsNativeVideoDelegate>
  ```
Declare a ```TeadsNativeVideo *teadsNativeVideo``` property : 
  ```objective-c
@property (nonatomic, strong) TeadsNativeVideo *teadsNativeVideo;
  ```


####Step 2 
Create and load the Native Video in your view controller's viewDidLoad method :

```objective-c
-(void)viewDidLoad{
  // ... your other -viewDidLoad code ..
  self.scrollview.delegate = self;

  // Create the teadsNativeVideo with a PLACEMENT_ID and a delegate
  self.teadsNativeVideo = [[TeadsNativeVideo alloc] initWithPlacementId:@"YOUR_PLACEMENT_ID" delegate:self];

  [self.teadsNativeVideo load];
  ...
}
  ```

*(see [[Placement ID(s) Registration|Placement-IDs-Registration]] for more info about “YOUR_PLACEMENT_ID”)*

####Step 3

This step concerns the part of displaying and removing the Native Video in the UIScrollView. We recommand to do these actions when ```teadsNativeVideoDidLoad``` and ```teadsNativeVideoDidStop``` callback methods are triggered.


Here, when ```teadsNativeVideoDidLoad``` is called we : 

**1 --** Set the Native Video player a frame

**2 --** Check that the frame provided allows the Native Video to be immediately played

```objective-c
//NativeVideo Did Load (loaded successfully)
- (void)teadsNativeVideoDidLoad:(TeadsNativeVideo *)nativeVideo{
    
    CGRect nativeVideoFrame = CGRectMake(20, 500, 240, 135);
    [self.teadsNativeVideo setNativeVideoViewFrame:nativeVideoFrame];

    //Since we wil add our Native Video in a UIScrollView, we check that our Native Video frame will meet the viewability requirement that allows the video to be played
    if ([self.teadsNativeVideo isFrame:[self.teadsNativeVideo getNativeVideoView].frame viewableInView:self.scrollview] && self.teadsNativeVideo.isStarted == NO) {

        //Native video is viewable : we ad its view to the ScrollView
        [self.scrollview addSubview:[self.teadsNativeVideo getNativeVideoView]];
        //And then we start the video playing
        [self.teadsNativeVideo requestPlay];
    }
}
  ```

**3 --** The video playing depends on visibility on screen.

The ScrollView being the top UI component of our exemple, we have to check when user scrolls that the Native Video will still be viewable (meaning enough visibility to allow playing)

```objective-c
- (void)scrollViewDidScroll:(UIScrollView *)scrollView {
    //Is the Native Video is started ? (= is it presented and playing or paused ?)
    if (self.teadsNativeVideo.isStarted) {
        //Is the Native Video frame is viewable in the ScrollView that is its superview ?
        if ([self.teadsNativeVideo isFrame:[self.teadsNativeVideo getNativeVideoView].frame viewableInView:self.scrollview]){
            //Previous conditions are fulfilled, we now requestPlay only if NOT playing to avoid multiple requestPlay calls
            if (!self.teadsNativeVideo.isPlaying) {
                [self.teadsNativeVideo requestPlay];
            }
        } 
        //Native video is started and not viewable : we requestPause only if playing to avoid multiple requestPause calls
        else if (self.teadsNativeVideo.isPlaying) {
            [self.teadsNativeVideo requestPause];
        }
    } 
    //Native Video is not started yet
    //If it is loaded and its frame is viewable in ScrollView
    else if (self.teadsNativeVideo.isLoaded && [self.teadsNativeVideo isFrame:[self.teadsNativeVideo getNativeVideoView].frame viewableInView:self.scrollview]) {
        //You have to Native Video view to the ScrollView
        [self.scrollview addSubview:[self.teadsNativeVideo getNativeVideoView]];
        //Make it play
        [self.teadsNativeVideo requestPlay];
    }
}
  ```

**4 --** The advertisement has ended / user closed the ad
```teadsNativeVideoDidStop``` is then triggered, you have to remove the Native Video view from its container

```objective-c
- (void)teadsNativeVideoDidStop:(TeadsNativeVideo *)nativeVideo{
    //Video has stopped playing (it ended or user touched close button)
    //We remove our Native Video view frame from the ScrollView
    [[self.teadsNativeVideo getNativeVideoView] removeFromSuperview];
}
  ```







