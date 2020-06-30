1. Add the following to scripts.html file inside the includes folder:

`<script src="https://cdnjs.cloudflare.com/ajax/libs/chartjs-plugin-annotation/0.5.7/chartjs-plugin-annotation.js"></script>`

2. In assets/js/indicatorView.js in the includes folder as well add this function:
` //GOAL LINE`
  `function getGoal(chartInfo) {`
    `const index = chartInfo.labels.indexOf(2030);`
    `const goalPoint = chartInfo.datasets[0].data[index];`
    `remove2030(chartInfo);`
    `console.log("Goal Point:", goalPoint);`
    `return goalPoint;`
  `}`

  `function remove2030(chartInfo) {`
    `chartInfo.labels.map((x, i) => {`
      `const index = chartInfo.labels.indexOf(x);`
      `if (x === 2030) {`
        `chartInfo.labels.splice(index, 1);`
        `chartInfo.datasets.map((point) => {`
          `point.data.splice(index, 1);`
        `});`
      `}`
    `});`
  `}`
  `//END GOAL LINE `

3. Lastly, add the code below to the this.createPlot function (you can find an example [here](https://github.com/angelamhkim/open-sdg-site-starter/blob/55ca0d81eb0b3cda53af5012aa4169d4f777524c/_includes/assets/js/indicatorView.js#L626)):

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