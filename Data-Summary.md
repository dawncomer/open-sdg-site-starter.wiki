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