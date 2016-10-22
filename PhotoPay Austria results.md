## Austrian payment slip scanning results

### Initializing the scanning of Austrian slips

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
    settings.uiSettings.language = @"de";


    // 3. ************* Setup Scan Settings **************/

    // Add recognizer for Aus slip payslips
    [settings.scanSettings addRecognizerSettings:[[PPAusSlipRecognizerSettings alloc] init]];

    // Add recognizer for Aus payment QR codes
    [settings.scanSettings addRecognizerSettings:[[PPAusQrRecognizerSettings alloc] init]];


    // 4. ************* Setup License Settings **************/

    // Set your license key here. This specific key is for demo purposes only!
    settings.licenseSettings.licenseKey = @"7KHIDF5P-PRRVZ5EQ-SMDYQF4Q-NRUDZ7O7-NRUDZ7O7-NRUDZ7O7-NRUDZ7J7-76DCOZKC";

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

Scanning results for Austrian payslips are obtained as instances of two possible classes `PPAusSlipRecognizerResult` (if payment slip was scanned), or `PPAusQrRecognizerResult` (if QR code was scanned). See the header files or sample below for all fields contained in these objects.

```objective-c
- (void)scanningViewController:(UIViewController<PPScanningViewController> *)scanningViewController
              didOutputResults:(NSArray *)results {

    // Here you process scanning results. Scanning results are given in the array of PPRecognizerResult objects.

    // Collect data from the result
    for (PPRecognizerResult* result in results) {

        if ([result isKindOfClass:[PPAusSlipRecognizerResult class]]) {
            PPAusSlipRecognizerResult* ausSlipResult = (PPAusSlipRecognizerResult*)result;
            [self processAusSlipRecognizerResult:ausSlipResult scanningViewController:scanningViewController];
        }

        if ([result isKindOfClass:[PPAusQrRecognizerResult class]]) {
            PPAusQrRecognizerResult* ausQrResult = (PPAusQrRecognizerResult*)result;
            [self processAusQrRecognizerResult:ausQrResult scanningViewController:scanningViewController];
        }
    };
}

- (void)processAusSlipRecognizerResult:(PPAusSlipRecognizerResult*)ausSlipResult
                scanningViewController:(UIViewController<PPScanningViewController> *)scanningViewController {

    // Here we log all field in PPAusSlipRecognizerResult object

    NSLog(@"Austrian payment slip results\n");

    NSLog(@"Amount is %@", [ausSlipResult amount]);
    NSLog(@"Currency is %@", [ausSlipResult currency]);

    NSLog(@"IBAN is %@", [ausSlipResult iban]);
    NSLog(@"bankCode is %@", [ausSlipResult bankCode]);
    NSLog(@"accountNumber is %@", [ausSlipResult accountNumber]);
    NSLog(@"bic is %@", [ausSlipResult bic]);

    NSLog(@"referenceNumber is %@", [ausSlipResult referenceNumber]);

    NSLog(@"paymentDescription is %@", [ausSlipResult paymentDescription]);

    NSLog(@"customerData is %@", [ausSlipResult customerData]);
    NSLog(@"contractAccount is %@", [ausSlipResult contractAccount]);
    NSLog(@"taxNumber is %@", [ausSlipResult taxNumber]);
    NSLog(@"documentType is %@", @([ausSlipResult documentType]));
    NSLog(@"belegNummer is %@", [ausSlipResult belegNummer]);
    NSLog(@"prufziffer is %@", [ausSlipResult prufziffer]);

    UIAlertController *alertController = [UIAlertController alertControllerWithTitle:@"Aus slip"
                                                                             message:[ausSlipResult description]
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

- (void)processAusQrRecognizerResult:(PPAusQrRecognizerResult*)ausQrResult
              scanningViewController:(UIViewController<PPScanningViewController> *)scanningViewController {

    // Here we log all field in PPAusSlipRecognizerResult object

    NSLog(@"Austrian payment slip results\n");

    NSLog(@"Amount is %@", [ausQrResult amount]);
    NSLog(@"Currency is %@", [ausQrResult currency]);

    NSLog(@"IBAN is %@", [ausQrResult iban]);
    NSLog(@"bankCode is %@", [ausQrResult bankCode]);
    NSLog(@"accountNumber is %@", [ausQrResult accountNumber]);
    NSLog(@"bic is %@", [ausQrResult bic]);

    NSLog(@"referenceNumber is %@", [ausQrResult referenceNumber]);

    NSLog(@"paymentDescription is %@", [ausQrResult paymentDescription]);

    NSLog(@"displayData is %@", [ausQrResult displayData]);
    NSLog(@"purposeCode is %@", [ausQrResult purposeCode]);

    UIAlertController *alertController = [UIAlertController alertControllerWithTitle:@"Aus QR code"
                                                                             message:[ausQrResult description]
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