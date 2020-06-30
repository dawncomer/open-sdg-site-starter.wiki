1. First add the Year: 2030 and the desired goal Value to the indicator data file. An example can be found [here](https://github.com/angelamhkim/open-sdg-data-starter/blob/develop/data/indicator_1-2-1.csv#L2). 
 
2. Add the following to scripts.html file inside the includes folder:

`<script src="https://cdnjs.cloudflare.com/ajax/libs/chartjs-plugin-annotation/0.5.7/chartjs-plugin-annotation.js"></script>`

3. In assets/js/indicatorView.js in the includes folder as well add these functions. The first function adds the line and calls the remove2030 function to remove the value for the year 2030 from the dataset captured by the chart:
![Get Goal Function](https://github.com/angelamhkim/open-sdg-site-starter/blob/develop/wiki-images/Get%20Goal%20Function.png?raw=true)

4. Lastly, add the code below to the this.createPlot function (you can find an example [here](https://github.com/angelamhkim/open-sdg-site-starter/blob/55ca0d81eb0b3cda53af5012aa4169d4f777524c/_includes/assets/js/indicatorView.js#L626)):

`annotation: {`
          `annotations: [`
            `{`
              `type: "line",`
              `mode: "horizontal",`
              `scaleID: "y-axis-0",`
              `value: getGoal(chartInfo),`
              `borderColor: "rgb(75, 192, 192)",`
              `borderDash: [10, 5],`
              `borderWidth: 4,`
              `label: {`
                `enabled: true,`
                `content: "2030 Goal",`
                `position: "right",`
              `},`
            `},`
          `],`
        `},`