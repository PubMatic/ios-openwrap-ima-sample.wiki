OpenWrap module provides various fields and methods to pass information such as demographics and key-value pairs, or to configure different compliance policies for CCPA or GDPR. The following sections provide information required to pass additional parameters or configure settings.

Please include following header file if not already.
```objc
#import "POWConfiguration.h"
```

### Pass GDPR and GDPR consent
The following code samples help ensure that your ads comply with the General Data Protection Regulation (GDPR). 
```objc
// Indicates whether or not the ad request is GDPR (General Data Protection Regulation) compliant.
[POWConfiguration sharedConfig].enableGDPR = YES;
```

The GDPR consent string indicates whether the user has granted consent to use their data, and how their data may be used, as obtained from the CMP partner or OpenRTB. Your app should base64-encode the consent string and make it URL-safe.
```objc
// A valid Base64 encoded consent string. See, https://github.com/InteractiveAdvertisingBureau/GDPR-Transparency-and-Consent-Framework
[POWConfiguration sharedConfig].GDPRConsent = @"<#Base64ConsentString#>";
```

### Set CCPA string
The CCPA string lets publishers comply with the [California Consumer Privacy Act (CCPA)](https://www.iab.com/guidelines/ccpa-framework/).
```objc
[POWConfiguration sharedConfig].CCPA = @"<#CCPAString#>";
```

### Manage Advertisement Identifier
The Advertising Identifier (IDFA) lets your app receive targeted ads with higher relevancy for its users, and greater monetization for you. You can check [The Apple Developer Program License Agreement](https://download.developer.apple.com/Documentation/License_Agreements__Apple_Developer_Program/Apple_Developer_Program_License_Agreement_20181019.pdf)

The majority of the DSPs process only raw advertising IDs. As such, you'll achieve best monetization by sending raw advertising IDs. If security requirements prohibit using the advertising ID in raw format, you can apply SHA1 or MD5 hashing to the advertising ID as shown in the following example. By default, it is sent in raw format.
```objc
[POWConfiguration sharedConfig].hashTypeForAdvertisingId = POWHashTypeSHA1;
```

### Pass app information
Pass app details to OpenWrap as follows.
```diff
- It is mandatory to pass a valid storeURL, containing the app id of your app. 
```

See the sample below for details.


```objc
// Set application info
POWApplicationInfo *appInfo = [POWApplicationInfo new];

// A valid app Store URL of an iOS app. Required.
appInfo.storeURL = @"https://itunes.apple.com/app/id378458261";

// If the site/app falls under multiple IAB categories, you can send categories separated by comma.
appInfo.categories = @"val1,val2";

// App Domain
appInfo.domain = @"pubmatic.sampleapp.com";
appInfo.paid = POWBOOLNo;

// Set app info to be used for ad request.
[POWConfiguration sharedConfig].appInfo = appInfo;
```

### Set bid request timeout
OpenWrap module's default timeout is 5 seconds for bid requests. Applicable only for bid requests from configured partners; not for IMA's requests.

You can set a custom network timeout for OpenWrap requests.
```objc
// Create ad request
POWAdRequest *adRequest = ...;

// Set request timeout in seconds
adRequest.networkTimeout = <#Timeout_in_seconds>;
```

### Pass bidder specific key-value pairs
Pass the bidder specific custom parameters in the form of a dictionary. The dictionary should contain partner specific keywords in the format of { "<partner_name>": { "keywords": [ { "key" : "<key_name>", "value": <value>}, ... ] } }. 
Only use string or array of string as values. To set multiple values against same key, use array. 
Please check the example below:
```objc
// Create ad request
POWAdRequest *adRequest = ...;

// Set bidder specific custom key-values.
adRequest.bidderCustomParams = @{ @"pubmatic": @{
            @"keywords": @[@{
                @"key": @"dctr",
                @"value": @[@"val1", @"val2"]
            }]
        },
        @"appnexus": @{
            @"keywords": @[@{
                    @"key": @"key1",
                    @"value": @[@"val1", @"val2"]
                },
                @{
                    @"key": @"key2",
                    @"value": @[@"val1"]
                }
            ]
        }
    };
```

### Pass user information
Pass the user Information to OpenWrap using the following examples. 

Note: PubMatic does not use user information internally for any targeting purpose.

```objc
// Set User Info info
POWUserInfo *userInfo = [POWUserInfo new];

// User city
userInfo.city = @"Rochester";

// User Country
userInfo.country = @"USA";

// Designated market area (DMA) code of the user. This field is applicable for US users only.
userInfo.metro = @"734";

// Home zip code for the U.S.; otherwise it indicates the postal code
userInfo.zip = @"14602";

// User gender
userInfo.gender = POWGenderMale;

// Birth year in YYYY format.
userInfo.birthYear = @1989;

// User's location coordinates
userInfo.location = [[CLLocation alloc] initWithLatitude:12.384 longitude:94.3];

// Set user info to be used for ad requests
[POWConfiguration sharedConfig].userInfo = userInfo;
```

### Pass extra key-value pairs
To pass extra key value pairs in OpenWrap request. Please use the only keys mentioned in the table below and pass the values you want.

| Key name | Data Type | Meaning |
|----------|-----------|---------|
| pwtplbk | NSString | Playback Method. Please refer [Playback Method](https://github.com/PubMatic/ios-openwrap-ima-sample/wiki/Supported-Parameters-and-Testing#playback-method-pwtpblk) |
| pwtdvry | NSNumber | Content delivery method i.e. 1 = Streaming, 2 = Progressive, 3 = Download |
| pwtvpos | NSString | Ad position. Please refer [Ad position](https://github.com/PubMatic/ios-openwrap-ima-sample/wiki/Supported-Parameters-and-Testing#ad-position-pwtvpos). |
| pwtvapi | NSString | String with list of Integers e.g. "5,6,7". Please refer [API Framework](https://github.com/PubMatic/ios-openwrap-ima-sample/wiki/Supported-Parameters-and-Testing#api-framework-pwtvapi)|
| pwtgenre | NSString | Genre that best describes the content |
| pwttitle | NSString | Content title | 

Example for passing extra key-values to OpenWrap:
```objc
// The playback method is 2,3 i.e. "Initiates on Page Load with Sound Off by Default" and 
// "Initiates on Click with Sound On", so @"pwtplbk": @"2,3"
// Video ad position is fullscreen i.e. @"pwtvpos": @7
[POWConfiguration sharedConfig].customKeyValues = @{@"pwtplbk": @"2,3", @"pwtvpos": @7};
```

## Test and Debug

Before releasing your ad-enabled app into the world, you must first test that your integration is working correctly, and debug as necessary. The following section will help you perform QA on your integration before going live.

### Test profile with a staging version
Use this call to set a test profile versionId for an ad request. If you do not set a test profile versionId, then OpenWrap defaults to the live version of your profile.
```objc
// Create ad request
POWAdRequest *adRequest = ...;

// Set OpenWrap profile version Id
adRequest.versionId = @<#Version_Id>;
```

### Debug OpenWrap network call
Turn on bid response debugging as shown in the following sample.
```objc
// Create ad request
POWAdRequest *adRequest = ...;

// Enable debug
adRequest.enableDebug = YES;
```

## Custom parameter values
Below are the values are reffered from [oRTB document](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf).

### Ad position (pwtvpos)
| Value | Description |
|----------|---------|
| 0 | Unknown |
| 1 | Above the Fold |
| 2 | DEPRECATED - May or may not be initially visible depending on screen size/resolution. |
| 3 | Below the Fold |
| 4 | Header |
| 5 | Footer |
| 6 | Sidebar |
| 7 | Full Screen |

### API Framework (pwtvapi)
| Value | Description |
|----------|---------|
| 1 | VPAID 1.0 |
| 2 | VPAID 2.0 |
| 3 | MRAID-1 |
| 4 | ORMMA |
| 5 | MRAID-2 |
| 6 | MRAID-3 |
| 7 | VIEWABITY MEASUREMENT | 

### Playback Method (pwtpblk)
| Value | Description |
|----------|---------|
| 1 | Initiates on Page Load with Sound On |
| 2 | Initiates on Page Load with Sound Off by Default |
| 3 | Initiates on Click with Sound On |
| 4 | Initiates on Mouse-Over with Sound On |
| 5 | Initiates on Entering Viewport with Sound On |
| 6 | Initiates on Entering Viewport with Sound Off by Default |
