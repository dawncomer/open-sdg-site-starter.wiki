To create a trend line we have used a linear regression javascript library. 

1. Add the following to scripts.html file inside the _includes folder:

`<script src="https://cdn.jsdelivr.net/npm/regression@2.0.1/dist/regression.min.js"></script>`

2. Add the following code to this file (open-sdg-site-starter/_includes/assets/js/indicatorView.js), which can also be found [here](https://github.com/dawncomer/open-sdg-site-starter/blob/ba2e92550008b978e9f87a5b4058f0252611860a/_includes/assets/js/indicatorView.js#L426):

![linear regression function](https://github.com/angelamhkim/open-sdg-site-starter/blob/develop/wiki-images/Trends%20Line.png?raw=true)

3. Then, add the points created with the linear regression function to the dataset by adding  `chartInfo.datasets.push(linearRegression(chartInfo))` inside of this.createPlot. [Here is an exmaple](https://github.com/angelamhkim/open-sdg-site-starter/blob/b08df1b60eb75af46117915a896bdf55f62fb2e0/_includes/assets/js/indicatorView.js#L554).