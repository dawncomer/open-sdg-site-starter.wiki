You may want to download all the metadata to be able to review it on Excel or another spreadsheet software. The platform has a useful API, for more information on this [click here](https://open-sdg.readthedocs.io/en/latest/faq/#can-data-in-a-platform-be-accessed-via-api). Using the API, we've added a simple button which enables us to download a CSV of all the metadata at the bottom of the homepage.

To do this on your platform:
1. Create a new file in the _includes/components folder called 'download-metadata.html'. Here is our [example code](https://github.com/dawncomer/open-sdg-site-starter/blob/develop/_includes/components/download-all-metadata.html).

Make sure to add your "Github Organization Name" and "Data Repo Name" in the link (https://[GITHUB ORGANISATION].github.io/[DATA REPO NAME]/meta/all.json) in line 11.

2. Edit the _layouts/frontpage.html file to include this new button you created. See line 39 [here](https://github.com/dawncomer/open-sdg-site-starter/blob/develop/_layouts/frontpage.html). 
`{% include components/download-all-data.html %}`

Now, you should be able to see a green button at the bottom of the homepage!