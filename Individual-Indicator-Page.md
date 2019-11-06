# Add a tab to embed custom feature
![tab embed](https://lh4.googleusercontent.com/sIAM2v7vicBU7LoKpphC87Mfh0fvCjzVgMwGtEQDCrjzf7I3tiM3k1ZTc32NEDvTWfKH31nnr7ImSIqdUdmevqzl5_vkcypLITO3ifkbQi1iZNSBXCnCeSpGCRnVmhoTdtuZU8ES)
1. Add indicator.html
2. Add autotrack.html
3. Add edit-buttons.html
4. Add indicator-content.html (maybe)

# Embed custom feature as main content
![main content embed](https://lh6.googleusercontent.com/avgPdjcNqGIKp4kA3-uXrbQ4JCiZbIPUwyltQeMudqViB9lGA5MD6Gm6Mx22-6a3yMkwo4ZUp3CL3oyIqevtGABnb-BI_wk-cBbox18G)
Head to Prose.io via the “edit metadata” button under the edit tab, click on the pencil button and add feature like so:
![prose.io embed](https://lh6.googleusercontent.com/GobzTPttnpC3L-aUitNrnLvyDEG2j9l4AfXIcRB9W18nSb-69zCVQmOCBrl1UdXgyQ3E5bE_GiE6a3b-YOvzTmuuD4MP7ZWGrGYUh3bl)
To do the same through Github, go to the indicator metadata file in your data repo and add anywhere under the Front Matter (or “---”) the embedded code:
![github embed](https://lh3.googleusercontent.com/RmrYjzr6ZMOeaOPekCmpHa7fxIvk9Mlef7ZY2mmzNMVqkD0Xa3xWXNbcdorl8Y4fDI0tn3pqsnn6NosxBSdS5xUmfVsqa7fJSZZWBjUtiMs-Z-NjD3TYOCddTfkDtlpekD4ufKY-)

Change National Metadata label to 'Local Metadata'
For now, local implementation doesn't need to support multiple languages, so you can just put the text "Local Metadata" directly in the _config.yml file , like so:
non_global_metadata: Local Metadata
![local metadata](https://lh5.googleusercontent.com/allDZF-_K7GIOrPYFH0y3aDh3R4y7wSHCnhqAZF-uerXESI-L_2URbc8wiu0eTot917qxWPg_b5KYqz7Hq-Bbn6qXPK4Sjt4f-fBU787P725T7mQA4NRL-WRwSwHCAf4-_kep6aE)


# Leveraging National Metadata fields
The first step would be to add the fields to this file. The syntax is a little quirky and the indentation is important, but you can copy-paste from an entry to create something new.

Once it has been added to this "schema", you can start using the new field in actual metadata.
