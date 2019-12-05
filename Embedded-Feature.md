# Add a **tab** to embed custom feature
![tab embed](https://github.com/angelamhkim/open-sdg-site-starter/blob/develop/wiki-images/17.png?raw=true)
1. In the "_layouts" folder, add this file: [indicator.html](https://github.com/angelamhkim/open-sdg-site-starter/blob/develop/_layouts/indicator.html) 
2. In the "_includes" folder, add this file: [autotrack.html](https://github.com/angelamhkim/open-sdg-site-starter/blob/develop/_includes/autotrack.html)
3. In the "_includes/components" folder add these files:
* [data-notice.html](https://github.com/angelamhkim/open-sdg-site-starter/blob/develop/_includes/components/data-notice.html) 
* [edit-buttons.html](https://github.com/angelamhkim/open-sdg-site-starter/blob/develop/_includes/components/edit-buttons.html)
* [indicator-content.html](https://github.com/angelamhkim/open-sdg-site-starter/blob/develop/_includes/components/indicator-content.html)

# Embed custom feature as main content
![main content embed](https://github.com/angelamhkim/open-sdg-site-starter/blob/develop/wiki-images/13.png?raw=true)  
Head to Prose.io via the “edit metadata” button under the edit tab, click on the pencil button and add feature like so:    
![prose.io embed](https://github.com/angelamhkim/open-sdg-site-starter/blob/develop/wiki-images/11.png?raw=true)  
To do the same through Github, go to the indicator metadata file in your data repo and add anywhere under the Front Matter `---` the embedded code:
![github embed](https://github.com/angelamhkim/open-sdg-site-starter/blob/develop/wiki-images/14.png?raw=true)  

# Embed R-Chart/ Map
![Embedded R-Chart](https://github.com/angelamhkim/open-sdg-site-starter/blob/develop/wiki-images/Screen%20Shot%202019-11-12%20at%204.14.59%20PM.png?raw=true)
1. After creating your map or chart on R, convert to HTML and copy the code
2. Create an HTML file in the **site** repo under "_layouts" & paste the code
> To modify the height of the chart/ map, find the div containing `id="htmlwidget_container"` (at the bottom of the page) and change height to desired pixels. 
3. Before you commit add the following right before the closing `</body>` tag (**this is important or else the height of the page will not adjust to the embedded map/ chart**):  
`<script src="https://pym.nprapps.org/pym.v1.min.js"></script>`
`<script>new pym.Child();</script>`
4. Create a new markdown file in the **site** repo under "_pages", with the following code:    
`---`  
`layout: name-of-html-file`  
`title: Title`  
`permalink: /name-of-html-file/`  
`---`  
5. Get the link of the page you just created, should be something like: `https://username.github.io/open-sdg-site-starter/name-of-html-file/`
6. This is the link you can use in the meta data for the `embedded_feature_url`. Read more on how to do this [here](https://open-sdg.readthedocs.io/en/latest/metadata-format/#embedded-feature-metadata), the code in the meta folder of the indicator should look something like this:
![embedded feature code](https://github.com/angelamhkim/open-sdg-site-starter/blob/develop/wiki-images/Screen%20Shot%202019-11-12%20at%204.55.25%20PM.png?raw=true)

