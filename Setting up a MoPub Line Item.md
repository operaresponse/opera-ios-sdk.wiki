![](http://assets.omp.me/documentation/lineitems_3.png)

Line items are used to connect your order to your ad units, and invoke the Opera Response SDK. You can set up a line item when you [create your order](https://github.com/operaresponse/opera-ios-sdk/wiki/Create-an-Order-in-MoPub) or you can add a line item through your existing order's detail page, like the illustration above.

![](http://assets.omp.me/documentation/lineitems_1.png)
To set up a MoPub line item to work with Opera Response, first set **Type & Priority** to "Network". This will reveal the interface in  shown above. Then you can set **Network** to your Custom Native Network and configure **Custom Class** and **Data** with the following:

**Banner & MREC Setup**
* Custom class name for Banner Ads & MREC: **ORMediaworksBannerCustomEvent**
*  Custom data for Banner Ads:  
```json
    {
        "sig": <your_opera_publisher_sig>, 
        "width": <ad_unit_width>, 
        "height": <ad_unit_height>
    }
```
default sizes for mobile: 320x50, 300x250  
default sizes for tablet: 300x250, 728x90

**Interstitial Setup**
- Custom class name for Interstitial Ads: **ORMediaworksInterstitialCustomEvent**
- Custom data for Interstitial Ads: 
```json
    {
        "sig": <your_opera_publisher_sig>, 
        "width": <ad_unit_width>, 
        "height": <ad_unit_height>
    }
```
default sizes for mobile: 320x480, 480x320  
default sizes for tablet: 728x1024, 1024x728

Then you can add any appropriate Ad Units, like the example below. This is all that's required. 

>**Note:** line items should only be assigned ad units of the same sizes, to match the *Custom Class Name* and *Custom Data* entered above.

![](http://assets.omp.me/documentation/lineitems_2.png?123)
