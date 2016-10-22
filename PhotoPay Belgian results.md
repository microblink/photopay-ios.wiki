## Belgian payment slip scanning results

### Initializing the scanning of Belgian slips

To initialize the scanning of Belgian slips, use the following intialization code:

```objective-c
- (PPCameraCoordinator*)coordinatorWithError:(NSError **)error {

    // Check if photopay is supported
    if ([PPCameraCoordinator isScanningUnsupportedForCameraType:PPCameraTypeBack error:error]) {
        return nil;
    }

    // 1. ******* Instantiate Scanning settings ********/
    PPSettings* settings = [[PPSettings alloc] init];


    // 2. ************* Setup UI Settings **************/

    // Instantiate PhotoPay UI settings. This allows more customization in the initialization process.
    PPPhotoPayUiSettings* photopayUiSettings = [[PPPhotoPayUiSettings alloc] init];
    settings.uiSettings = photopayUiSettings;

    // Use english language for UI texts
    settings.uiSettings.language = @"en";

    // disable viewfinder move
    photopayUiSettings.viewfinderMoveable = NO;

    // use toast messages
    photopayUiSettings.presentToast = YES;


    // 3. ************* Setup Scan Settings **************/

    // Add recognizer for Belgian payslips
    [settings.scanSettings addRecognizerSettings:[[PPBeSlipRecognizerSettings alloc] init]];


    // 4. ************* Setup License Settings **************/

    // Set your license key here. This specific key is for demo purposes only!
    settings.licenseSettings.licenseKey = @"LMQGTVOC-KCE7T2JJ-KQ3XHZNI-6DS2R4HF-VDYOLKHQ-4WUPBZNI-6DS2R4AF-QOZGAH4P";

    // Allocate the recognition coordinator object
    PPCameraCoordinator *coordinator = [[PPCameraCoordinator alloc] initWithSettings:settings];
    
    return coordinator;
}

- (void)showCoordinatorError:(NSError *)error {

    UIAlertController *alertController = [UIAlertController alertControllerWithTitle:@"Warning"
                                                                             message:[error localizedDescription]
                                                                      preferredStyle:UIAlertControllerStyleAlert];

    UIAlertAction* okAction = [UIAlertAction actionWithTitle:@"OK"
                                                       style:UIAlertActionStyleDefault
                                                     handler:nil];

    [alertController addAction:okAction];

    [self presentViewController:alertController animated:YES completion:nil];
}

- (IBAction)didTapScan:(id)sender {

    /** Instantiate the scanning coordinator */
    NSError *error;
    PPCameraCoordinator *coordinator = [self coordinatorWithError:&error];

    /** If scanning isn't supported, show an error */
    if (coordinator == nil) {
        [self showCoordinatorError:error];
        return;
    }

    /** Allocate and present the scanning view controller */
    UIViewController<PPScanningViewController>* scanningViewController = [PPViewControllerFactory cameraViewControllerWithDelegate:self overlayViewController:overlayVC coordinator:coordinator error:nil];

    scanningViewController.autorotate = YES;
    scanningViewController.supportedOrientations = UIInterfaceOrientationMaskLandscape;

    /** You can use other presentation methods as well */
    [self presentViewController:scanningViewController animated:YES completion:nil];
}
```

### Retrieving results

Scanning results for Belgian payslips are obtained as instances of a class `PPBeSlipRecognizerResult`. See the header files or sample below for all fields contained in these objects.

```objective-c
- (void)scanningViewController:(UIViewController<PPScanningViewController> *)scanningViewController
              didOutputResults:(NSArray *)results {

    // Here you process scanning results. Scanning results are given in the array of PPRecognizerResult objects.

    // Collect data from the result
    for (PPRecognizerResult* result in results) {

        if ([result isKindOfClass:[PPBeSlipRecognizerResult class]]) {
            PPBeSlipRecognizerResult* beSlipResult = (PPBeSlipRecognizerResult*)result;
            [self processBeSlipRecognizerResult:beSlipResult scanningViewController:scanningViewController];
        }
    };
}

- (void)processBeSlipRecognizerResult:(PPBeSlipRecognizerResult*)beSlipResult
               scanningViewController:(UIViewController<PPScanningViewController> *)scanningViewController {

    // Here we log all field in PPBeSlipRecognizerResult object

    NSLog(@"Belgian payment slip results\n");

    NSLog(@"Amount is %@", [beSlipResult amount]);
    NSLog(@"Currency is %@", [beSlipResult currency]);

    NSLog(@"iban is %@", [beSlipResult iban]);
    NSLog(@"reference is %@", [beSlipResult reference]);

    NSLog(@"recipientName is %@", [beSlipResult recipientName]);

    UIAlertController *alertController = [UIAlertController alertControllerWithTitle:@"Acceptgiro"
                                                                             message:[beSlipResult description]
                                                                      preferredStyle:UIAlertControllerStyleAlert];

    // pause scanning until the user presses OK buttom
    [scanningViewController pauseScanning];

    UIAlertAction* okAction = [UIAlertAction actionWithTitle:@"OK"
                                                       style:UIAlertActionStyleDefault
                                                     handler:^(UIAlertAction * _Nonnull action) {
                                                         // resume scanning when OK is pressed
                                                         [scanningViewController dismissViewControllerAnimated:YES completion:nil];
                                                     }];

    [alertController addAction:okAction];

    // present alert on top of scanning view controller
    [scanningViewController presentViewController:alertController animated:YES completion:nil];
}

```