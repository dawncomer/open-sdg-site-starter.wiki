To add national statistics to each indicator chart we will be deriving the data from the US SDG platform, using the Open SDG API.

An important thing to note before implementing this is that how the statistic is measured may differ therefore its not an accurate representation.

To proceed to add a national comparison add the following function to the indicatorView.js file:

` function getNationalData(chartInfo) {`
    `$.get(`
      ``https://GSA.github.io/sdg-data-usa/data/${chartInfo.shortIndicatorId}.json`,`
      `function (data, status) {`
        `console.log("National Data:", data);`
        `let years = [...new Set(data.Year)];`

        `let unique = years.concat(chartInfo.labels);`
        `unique = unique.map((item, i) =>`
          `unique.includes(item, i + 1) ? item : ""`
        `);`
        `unique = [...new Set(unique)].filter((n) => n);`

        `let yearIndex = unique.map((year) => {`
          `return data.Year.indexOf(year);`
        `});`

        `const nationalPoints = yearIndex.map((x) => {`
          `return data.Value[x];`
        `});`

        `const nationalPlot = {`
          `label: "National Statistics",`
          `backgroundColor: "rgb(54,162,235)",`
          `data: nationalPoints,`
        `};`
        `chartInfo.datasets.push(nationalPlot);`
        `view_obj._chartInstance.update(1000, true);`
      `}`
    `);`
  `}`