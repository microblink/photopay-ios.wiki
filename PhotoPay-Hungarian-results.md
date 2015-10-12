## Hungarian payment slip scanning results

### Initializing the scanning of Hungarian slips

To initialize the scanning of Hungarian slips, use the following intialization code:

```objective-c
- (PPCoordinator*)coordinatorWithError:(NSError **)error {

    // Check if photopay is supported
    if ([PPCoordinator isScanningUnsupported:error]) {
        return nil;
    }

    // 1. ******* Instantiate Scanning settings ********/
    PPSettings* settings = [[PPSettings alloc] init];


    // 2. ************* Setup UI Settings **************/

    // Instantiate PhotoPay UI settings. This allows more customization in the initialization process.
    PPPhotoPayUiSettings* photopayUiSettings = [[PPPhotoPayUiSettings alloc] init];
    settings.uiSettings = photopayUiSettings;

    // Use german language
    photopayUiSettings.language = @"en";

    // Help is available so present it just in the first app run
    photopayUiSettings.helpDisplayMode = PPHelpDisplayModeFirstRun;

    // Use Toast messages
    photopayUiSettings.presentToast = YES;

    // Autorotate overlay
    photopayUiSettings.autorotateOverlay = YES;


    // 3. ************* Setup Scan Settings **************/

    // Add recognizer for Hungarian payslips
    [settings.scanSettings addRecognizerSettings:[[PPHuSlipRecognizerSettings alloc] init]];


    // 4. ************* Setup License Settings **************/

    // Set your license key here. This specific key is for demo purposes only!
    settings.licenseSettings.licenseKey = @"DBRWHNRH-YLGPHFUJ-Q7TGEPYE-G22L7IFY-2V2E7NTP-DB5I5T2P-WZXRQ6UO-Z5H56WZN";

    // Allocate the recognition coordinator object
    PPCoordinator *coordinator = [[PPCoordinator alloc] initWithSettings:settings];
    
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
    UIViewController *cameraViewController = [coordinator cameraViewControllerWithDelegate:self];

    // present it
    cameraViewController.modalTransitionStyle = UIModalTransitionStyleCrossDissolve;
    [self presentViewController:cameraViewController animated:YES completion:nil];
}
```

### Retrieving results.

Scanning results for Hungarian payslips are obtained as instances of a class `PPHuSlipRecognizerResult`. See the header files or sample below for all fields contained in these objects.

```objective-c
- (void)scanningViewController:(UIViewController<PPScanningViewController> *)scanningViewController
              didOutputResults:(NSArray *)results {

    // Here you process scanning results. Scanning results are given in the array of PPRecognizerResult objects.

    // Collect data from the result
    for (PPRecognizerResult* result in results) {

        if ([result isKindOfClass:[PPHuSlipRecognizerResult class]]) {
            PPHuSlipRecognizerResult* huSlipResult = (PPHuSlipRecognizerResult*)result;
            [self processHuSlipRecognizerResult:huSlipResult];
            
            [self dismissViewControllerAnimated:YES completion:nil];
        }
    };
}

- (void)processHuSlipRecognizerResult:(PPHuSlipRecognizerResult*)huSlipResult {

    // Here we log all field in PPHuSlipRecognizerResult object

    NSLog(@"Hungarian payment slip results\n");

    NSLog(@"Amount is %@", [huSlipResult amount]);
    NSLog(@"Currency is %@", [huSlipResult currency]);

    NSLog(@"Recipient name is %@", [huSlipResult recipientName]);
    NSLog(@"Bank code is %@", [huSlipResult bankCode]);
    NSLog(@"Account number is %@", [huSlipResult accountNumber]);

    NSLog(@"Payer ID is %@", [huSlipResult payerId]);
}

```