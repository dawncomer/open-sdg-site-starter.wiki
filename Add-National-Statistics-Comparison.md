To add national statistics to each indicator chart we will be deriving the data from the US SDG platform, using the Open SDG API. For more information on how to use this API [click here](https://open-sdg.readthedocs.io/en/latest/faq/#can-data-in-a-platform-be-accessed-via-api). 

An important thing to note before implementing this is that how the statistic is measured may differ, therefore it may not be an accurate representation.

To proceed to add a national comparison add the following function to the indicatorView.js file:

![national data function](https://github.com/angelamhkim/open-sdg-site-starter/blob/develop/wiki-images/National%20Data%20Function.png?raw=true)

Then, call the `getNationalData(chartInfo)` function inside of `this.createPlot`