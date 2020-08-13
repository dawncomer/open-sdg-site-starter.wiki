Read the Official Documentation [here](https://open-sdg.readthedocs.io/en/latest/maps/)  
To embed your own map (from R, Tableau, or another source), [click here](https://github.com/dawncomer/open-sdg-site-starter/wiki/Embedded-Feature#embed-r-chart-map)

[Working Example of LA Map](https://lindamejia.github.io/open-sdg-site-starter/1-1-1/)
## Additional notes:
### 1. Mapbox 
We used **Mapbox** to create our maps: [Mapbox Documentation](https://docs.mapbox.com/api/)  
You will have to make an account and get an **access token**: [Mapbox Access token](https://account.mapbox.com/access-tokens/)  
Example:  
![Map Box Example](https://github.com/angelamhkim/open-sdg-site-starter/blob/develop/wiki-images/3.png?raw=true)

### 2. GeoJSON
You will need to find at least one source for an accurate GeoJSON 
> Example:
![LA GeoJson](https://github.com/angelamhkim/open-sdg-site-starter/blob/develop/wiki-images/2.png?raw=true)

Find `nameProperty` and `idproperty` in the GeoJson file you have sourced
> Example: 
![GeoJson Properties](https://github.com/angelamhkim/open-sdg-site-starter/blob/develop/wiki-images/1.png?raw=true)

### 3. Metadata
The metadata field `data_show_map` must be set to `true`.