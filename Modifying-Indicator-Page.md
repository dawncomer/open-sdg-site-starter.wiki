# Add a **tab** to embed custom feature
![tab embed](https://lh3.googleusercontent.com/9iEbQ37PeYkeU3-RycE5Kx_dl4R29_NuXwV9m2XaPPV1yjyeJMziZ5WxjwJRULFgdAp_2lakRl0Ba3C1JyH-Yp8LsQ7jFKauZelxFSpw)
1. In the "_layouts" folder, add this file: [indicator.html](https://github.com/angelamhkim/open-sdg-site-starter/blob/develop/_layouts/indicator.html) 
2. In the "_includes" folder, add this file: [autotrack.html](https://github.com/angelamhkim/open-sdg-site-starter/blob/develop/_includes/autotrack.html)
3. In the "_includes/components" folder:
* Add this file: [data-notice.html](https://github.com/angelamhkim/open-sdg-site-starter/blob/develop/_includes/components/data-notice.html) 
* Add this file: [edit-buttons.html](https://github.com/angelamhkim/open-sdg-site-starter/blob/develop/_includes/components/edit-buttons.html)
* Add this file: [indicator-content.html](https://github.com/angelamhkim/open-sdg-site-starter/blob/develop/_includes/components/indicator-content.html)

# Embed custom feature as main content
![main content embed](https://lh4.googleusercontent.com/0xozytW_qFx_2MPo73IC2Sdy-5xKN0lxAjgWUlmo5XeZj4wB52ThSvrMjqsDlpYVyFCyTzeLjOKW2REexM7bHGV08s6ocFDx9Pe77deaSNE0Xs3sH327rr7I9qXXLQDNkDEWwyN5)
Head to Prose.io via the “edit metadata” button under the edit tab, click on the pencil button and add feature like so:
![prose.io embed](https://lh6.googleusercontent.com/bXrcQO9-dAFbym1YUv5RujR-fsivNKSQjP-0Lbd3wWAVrWr5NM4xMADcnmH6ff6Ov1Ev4ElOACwI82LDM2I7_xaax81qfIUFG3b3ePUYwJ6_PXFdLTI8vygJANdu924CfJ8cwBC1)
To do the same through Github, go to the indicator metadata file in your data repo and add anywhere under the Front Matter `---` the embedded code:
![github embed](https://lh3.googleusercontent.com/RmrYjzr6ZMOeaOPekCmpHa7fxIvk9Mlef7ZY2mmzNMVqkD0Xa3xWXNbcdorl8Y4fDI0tn3pqsnn6NosxBSdS5xUmfVsqa7fJSZZWBjUtiMs-Z-NjD3TYOCddTfkDtlpekD4ufKY-)

# Change National Metadata label to 'Local Metadata'
For now, local implementation doesn't need to support multiple languages, so you can just put the text "Local Metadata" directly in the _config.yml file , like so:
`non_global_metadata: Local Metadata`
![local metadata](https://lh5.googleusercontent.com/allDZF-_K7GIOrPYFH0y3aDh3R4y7wSHCnhqAZF-uerXESI-L_2URbc8wiu0eTot917qxWPg_b5KYqz7Hq-Bbn6qXPK4Sjt4f-fBU787P725T7mQA4NRL-WRwSwHCAf4-_kep6aE)

# Leveraging National Metadata fields
The first step would be to add the fields to the _prose.yml file in the data repo. The syntax is a little quirky and the **indentation is important**, but you can copy-paste from an entry to create something new.

Once it has been added to this "schema", you can start using the new field in actual metadata.

# Setting up a page with non-statistical data

1. `data_non_statistical` in the metadata must be set to `true` (this prevents the graph from displaying)
2. Any amount of arbitrary text can appear after the `---` at the bottom. 
