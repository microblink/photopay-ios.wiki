## Slovenian payment slip scanning results

### Initializing the scanning of Slovenian slips

To initialize the scanning of Austrian slips, use the following intialization code:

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


    // 3. ************* Setup Scan Settings **************/

    // Add recognizer for Dutch payslips
    [settings.scanSettings addRecognizerSettings:[[PPSloSlipRecognizerSettings alloc] init]];


    // 4. ************* Setup License Settings **************/

    // Set your license key here. This specific key is for demo purposes only!
    settings.licenseSettings.licenseKey = @"DXJPQMGB-DHHENPNE-WHR4E3YT-X7UVER7U-JL7XZKQQ-DOV42KW3-K53HTF2P-A65N5H3M";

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
    scanningViewController.supportedOrientations = UIInterfaceOrientationMaskAll;

    /** You can use other presentation methods as well */
    [self presentViewController:scanningViewController animated:YES completion:nil];
}
```

### Retrieving results

Scanning results for Slovenian payslips are obtained as instances of `PPSloSlipRecognizerResult` class. See the header files or sample below for all fields contained in these objects.

```objective-c
- (void)scanningViewController:(UIViewController<PPScanningViewController> *)scanningViewController
              didOutputResults:(NSArray *)results {

    // Here you process scanning results. Scanning results are given in the array of PPRecognizerResult objects.

    // Collect data from the result
    for (PPRecognizerResult* result in results) {

        if ([result isKindOfClass:[PPSloSlipRecognizerResult class]]) {
            PPSloSlipRecognizerResult* sloSlipResult = (PPSloSlipRecognizerResult*)result;
            [self processSloSlipRecognizerResult:sloSlipResult scanningViewController:scanningViewController];
        }
    };
}

- (void)processSloSlipRecognizerResult:(PPSloSlipRecognizerResult*)sloSlipResult
                scanningViewController:(UIViewController<PPScanningViewController> *)scanningViewController {

    // Here we log all field in PPSloSlipRecognizerResult object

    NSLog(@"Slovenian payment slip results\n");

    NSLog(@"Amount is %@", [sloSlipResult amount]);
    NSLog(@"Currency is %@", [sloSlipResult currency]);

    NSLog(@"IBAN is %@", [sloSlipResult iban]);
    NSLog(@"BIC is %@", [sloSlipResult bic]);

    NSLog(@"referenceModel is %@", [sloSlipResult referenceModel]);
    NSLog(@"referenceNumber is %@", [sloSlipResult referenceNumber]);

    NSLog(@"paymentDescription is %@", [sloSlipResult paymentDescription]);
}
```