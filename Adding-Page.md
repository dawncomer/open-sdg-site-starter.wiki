## Option 1:
To add a simple page, like an "About" page:
1. Add a markdown file in the **site** repo under the "_pages" folder
2. Add [Front Matter](https://jekyllrb.com/docs/front-matter/) / first lines of code, which should look something like:  
`---`  
`title: About`   
`permalink: /about/ `  
`layout: page`  
`---  `
3. Below the `---` add your content

## Option 2:
To include a page with more functionality:
1. Follow the above steps
2. Add the html file in the "_layouts" folder in the **site** repo. 
3. Add the javascript file in the "_includes" folder under "/assets/js/"
