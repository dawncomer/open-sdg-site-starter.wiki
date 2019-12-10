# Changing progress bar to have “Not Applicable”

![Progress Bars](https://github.com/angelamhkim/open-sdg-site-starter/blob/develop/wiki-images/4.png?raw=true)

1. In the "_layouts" folder of the **site** repo add this file: [reporting-status.html](https://github.com/angelamhkim/open-sdg-site-starter/blob/develop/_layouts/reportingstatus.html)
2. In the "/assets/css/custom.scss" file add:  
`.notapplicable {`  
  `background-color: #B7B7B7;`  
`}`
3. In the "_prose.yml" file in the **data** repo under:   
`######### Data Info #########`   
      `- name: "reporting_status"`  
Add:  
`- name: 'notapplicable'`  
     `value: 'notapplicable'`  
_Refer to [this](https://github.com/dawncomer/open-sdg-data-starter/blob/develop/_prose.yml) for proper format (indentation is important)_

**Rounding on Reporting Status Page (overflowing progress bar)**  
When adding the above feature you may encounter a problem where the status bar is overflowing. To fix:
1. In the open-sdg-site-starter create the item "percentage_precise" in the the reportingstatus.html for both the [overall status bar](https://github.com/dawncomer/open-sdg-site-starter/blob/c6cb7bee364bdea9fc04c413834424e8de5f12d9/_layouts/reportingstatus.html#L31) and for [status by goal bar](https://github.com/dawncomer/open-sdg-site-starter/blob/c6cb7bee364bdea9fc04c413834424e8de5f12d9/_layouts/reportingstatus.html#L76)
2. Override CSS to get rid of inherent span tag space [goal-stats](https://github.com/dawncomer/open-sdg-site-starter/blob/c6cb7bee364bdea9fc04c413834424e8de5f12d9/assets/css/custom.scss#L26)