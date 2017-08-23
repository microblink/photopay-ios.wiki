## Getting started with PhotoPay SDK

This Quick Start guide will get you up and performing scanning as quickly as possible. All steps described in this guide are required for the integration.

This guide sets up basic Payment slip scanning functionality for Austrian payslips. For other payslip standards, the only difference is the initialization code and result obtaining code, so we suggest you go through this document anyway, and afterwards proceed to specific recognizer documentation on the bottom of this document.

This guide closely follows the PhotoPay-sample app. We highly recommend you try to run the sample app. The sample app should compile and run on your device, and in the iOS Simulator. 

The source code of the sample app can be used as the reference during the integration.

### 1. Initial integration steps

- Get access to PhotoPay SDK by contacting our team on [microblink.com](https://microblink.com/). They will give you information on how to download the SDK to your filesystem. Perform the download.
        
- Copy MicroBlink.framework and MicroBlink.bundle to your project folder.

- In your Xcode project, open the Project navigator. Drag the MicroBlink.framework and MicroBlink.bundle to your project, ideally in the Frameworks group, together with other frameworks you're using. When asked, choose "Create groups", instead of the "Create folder references" option.

![Adding MicroBlink.framework to your project](https://raw.githubusercontent.com/wiki/photopay/photopay-ios/Images/01%20-%20Add%20Framework.jpg)

- Since Microblink.framework is a dynamic framework, you also need to add it to embedded binaries section in General settings of your target.

![Adding MicroBlink.framework to embedded binaries](https://raw.githubusercontent.com/wiki/photopay/photopay-ios/Images/03%20-%20Embed%20Binaries.png)

- Include the additional frameworks and libraries into your project in the "Linked frameworks and libraries" section of your target settings. 
	
	- libc++.tbd
	- libz.tbd
	- libiconv.tbd
	- AVFoundation.framework
	- AudioToolbox.framework
	- CoreMedia.framework
	- AssetsLibrary.framework
	- Accelerate.framework

![Adding Apple frameworks to your project](https://raw.githubusercontent.com/wiki/blinkid/blinkid-ios/Images/02%20-%20Add%20Libraries.jpg)
	
### 2. Referencing header file
	
In files in which you want to use scanning functionality place import directive.

```objective-c
#import <MicroBlink/MicroBlink.h>
```
	
### 3. Initiating the scanning process
	
To initiate the scanning process, first decide where in your app you want to add scanning functionality. Usually, users of the scanning library have a button which, when tapped, starts the scanning process. Initialization code is then placed in touch handler for that button. Here we're listing the initialization code as it looks in a touch handler method.

```objective-c
- (PPCameraCoordinator*)coordinatorWithError:(NSError **)error {

    // Check if photopay is supported
    ([PPCameraCoordinator isScanningUnsupportedForCameraType:PPCameraTypeBack error:error]) {
        return nil;
    }

    // 1. ******* Instantiate Scanning settings ********/
    PPSettings* settings = [[PPSettings alloc] init];


    // 2. ************* Setup UI Settings **************/

    // Instantiate PhotoPay UI settings. This allows more customization in the initialization process.
    PPPhotoPayUiSettings* photopayUiSettings = [[PPPhotoPayUiSettings alloc] init];
    settings.uiSettings = photopayUiSettings;

    // Use german language
    photopayUiSettings.language = @"de";

    // Use Toast messages
    photopayUiSettings.presentToast = YES;

    // Autorotate overlay
    photopayUiSettings.autorotateOverlay = YES;


    // 3. ************* Setup Scan Settings **************/
    // *** In this sample we setup Austrian recognizers **/

    // Add recognizer for Austrian payslips
    [settings.scanSettings addRecognizerSettings:[[PPAusSlipRecognizerSettings alloc] init]];

    // Add QR code recognizer for Austrian payslips
    [settings.scanSettings addRecognizerSettings:[[PPAusQrRecognizerSettings alloc] init]];


    // 4. ************* Setup License Settings **************/

    // Set your license key here. This specific key is for demo purposes only!
    settings.licenseSettings.licenseKey = @"<your license key here>";

    // Allocate the recognition coordinator object
    PPCameraCoordinator *coordinator = [[PPCameraCoordinator alloc] initWithSettings:settings];
    
    return coordinator;
}

- (IBAction)didTapScan:(id)sender {

    /** Instantiate the scanning coordinator */
    NSError *error;
    PPCoordinator *coordinator = [self coordinatorWithError:&error];

    /** If scanning isn't supported, present an error */
    if (coordinator == nil) {
        NSString *messageString = [error localizedDescription];
        [[[UIAlertView alloc] initWithTitle:@"Warning"
                                    message:messageString
                                   delegate:nil
                          cancelButtonTitle:@"OK"
                          otherButtonTitles:nil, nil] show];

        return;
    }

    // Create camera view controller
    UIViewController *cameraViewController = [PPViewControllerFactory cameraViewControllerWithDelegate:self coordinator:coordinator error:nil];

    // present it
    cameraViewController.modalTransitionStyle = UIModalTransitionStyleCrossDissolve;
    [self presentViewController:cameraViewController animated:YES completion:nil];
}
```
	
### 4. Registering for scanning events
	
In the previous step, you instantiated `PPScanningViewController` object with a delegate object. This object gets notified on certain events in scanning lifecycle. In this example we set it to `self`. The protocol which the delegate has to implement is `PPScanDelegate` protocol. You can use the following default implementation of the protocol to get you started.
	
```objective-c	
- (void)scanningViewControllerUnauthorizedCamera:(UIViewController<PPScanningViewController> *)scanningViewController {
    // Add any logic which handles UI when app user doesn't allow usage of the phone's camera
}

- (void)scanningViewController:(UIViewController<PPScanningViewController> *)scanningViewController
                  didFindError:(NSError *)error {
    // Can be ignored. See description of the method
}

- (void)scanningViewControllerDidClose:(UIViewController<PPScanningViewController> *)scanningViewController {

    // As scanning view controller is presented full screen and modally, dismiss it
    [self dismissViewControllerAnimated:YES completion:nil];
}

- (void)scanningViewController:(UIViewController<PPScanningViewController> *)scanningViewController
              didOutputResults:(NSArray<PPRecognizerResult *> *)results {

    // Here you process scanning results. Scanning results are given in the array of PPRecognizerResult objects.

    // first, pause scanning until we process all the results
    [scanningViewController pauseScanning];

    NSString* message;
    NSString* title;

    // Collect data from the result
    for (PPRecognizerResult* result in results) {

        if ([result isKindOfClass:[PPAusSlipRecognizerResult class]]) {
            PPAusSlipRecognizerResult* ausSlipResult = (PPAusSlipRecognizerResult*)result;
            title = @"Aus slip";
            message = [ausSlipResult description];
        }
        if ([result isKindOfClass:[PPAusQrRecognizerResult class]]) {
            PPAusQrRecognizerResult* ausQrResult = (PPAusQrRecognizerResult*)result;
            title = @"Aus QR code";
            message = [ausQrResult description];
        }
    };

    // present the alert view with scanned results
    UIAlertView *alertView = [[UIAlertView alloc] initWithTitle:title message:message delegate:self cancelButtonTitle:@"OK" otherButtonTitles:nil];
    [alertView show];
}

// dismiss the scanning view controller when user presses OK.
- (void)alertView:(UIAlertView *)alertView clickedButtonAtIndex:(NSInteger)buttonIndex {
    [self dismissViewControllerAnimated:YES completion:nil];
}
```

### 5. Next steps
	
With this performed, you've successfully integrated the scanning functionality in your app. 

For next steps, you will either want to:

1. Know more about [obtaining scanning results](https://github.com/PhotoPay/photopay-ios/wiki/Obtaining-scanning-results) in general.

2. Jump directly to using different recognizers:
    - [Scanning Austrian payslips / barcodes](https://github.com/PhotoPay/photopay-ios/wiki/PhotoPay-Austria-results)
    - [Scanning Dutch Acceptgiros](https://github.com/PhotoPay/photopay-ios/wiki/PhotoPay-Dutch-results)
    - [Scanning German payslips / barcodes](https://github.com/PhotoPay/photopay-ios/wiki/PhotoPay-Germany-results)
    - [Scanning Croatian HUB payslips / barcodes](https://github.com/PhotoPay/photopay-ios/wiki/PhotoPay-Croatia-results)
    - [Scanning Hungarian payslips](https://github.com/PhotoPay/photopay-ios/wiki/PhotoPay-Hungarian-results)
    - [Scanning Slovenian payslips](https://github.com/PhotoPay/photopay-ios/wiki/PhotoPay-Slovenian-results)
    - [Scanning Belgian payslips](https://github.com/PhotoPay/photopay-ios/wiki/PhotoPay-Belgian-results)
    - [Using MRTD Recognizer for scanning ID documents](https://github.com/PhotoPay/photopay-ios/wiki/Using-MRTD-recognizer)
    - [Using PDF417 Recognizer](https://github.com/PhotoPay/photopay-ios/wiki/Using-PDF417-recognizer)
    - [Using BarDecoder Recognizer](https://github.com/PhotoPay/photopay-ios/wiki/Using-BarDecoder-recognizer)
    - [Using ZXing Recognizer](https://github.com/PhotoPay/photopay-ios/wiki/Using-ZXing-recognizer)
    - [Using Barcode Recognizer](https://github.com/PhotoPay/photopay-ios/wiki/Using-Barcode-recognizer)
    - [Using Detector Recognizer](https://github.com/PhotoPay/photopay-ios/wiki/Using-Detector-recognizer)
    - [Using BlinkInput OCR Recognizer](https://github.com/PhotoPay/photopay-ios/wiki/Using-BlinkInput-OCR-recognizer)
    
3. Know more about [customizing Camera UI](https://github.com/PhotoPay/photopay-ios/wiki/Customizing-Camera-UI).

4. Learn about [Direct Processing API](https://github.com/PhotoPay/photopay-ios/wiki/Direct-processing-API) which you can use to process UIImage objects directly, without using camera management in the SDK.

For additional help, contact us directly at [help.microblink.com](http://help.microblink.com).