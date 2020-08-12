You may want to download all the metadata to be able to review it on Excel or another spreadsheet software. The platform has a useful API, for more information on this [click here](https://open-sdg.readthedocs.io/en/latest/faq/#can-data-in-a-platform-be-accessed-via-api). Using the API, we've added a simple button which enables us to download a CSV of all the metadata by going to this link: https://angelamhkim.github.io/open-sdg-site-starter/download-metadata/
 ![Metadata Button](https://github.com/angelamhkim/open-sdg-site-starter/blob/develop/wiki-images/Metadata%20Button.png?raw=true)

To do this on your platform:
1. First, you'll need to create a new page. In your site repo in the "_pages" folder create a new file called "download-metadata.md" and paste in the following code:    

`---`  
`layout: download-metadata`    
`title: Download Metadata`   
`permalink: /download-metadata/`   
`---`   

2. Next, go to the "_layouts" folder and create a new file called "download-metadata.html", and add the code [found here](https://github.com/angelamhkim/open-sdg-site-starter/blob/develop/_layouts/download-metadata.html), make sure to add your "Github Organization Name" and "Data Repo Name" in the link (https://[GITHUB ORGANISATION].github.io/[DATA REPO NAME]/meta/all.json) as seen on line 14 below: 
![download-metadata](https://github.com/angelamhkim/open-sdg-site-starter/blob/develop/wiki-images/download-metadata.png?raw=true)

Now, you should be able to go to the page you've created (https://[GITHUB ORGANISATION].github.io/[DATA REPO NAME]/download-metadata/) and see the button to download all the metadata from your data repo. 