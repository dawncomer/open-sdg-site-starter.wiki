Read the Official Documentation [here](https://open-sdg.readthedocs.io/en/latest/maps/)

## Additional notes:
### 1. Mapbox 
We used **Mapbox** to create our maps: [Mapbox Documentation](https://docs.mapbox.com/api/)  
You will have to make an account and get an **access token**: [Mapbox Access token](https://account.mapbox.com/access-tokens/)  
Example:  
![Map Box Example](https://lh4.googleusercontent.com/kReJ7xtkxBbVetkcQo57T09Xt0PaeJZ7iDSRT3Oa39sW1PVQ3mmZG6KdRvu8Q4x2iDG4p9Dv-4yDeD9pAJq9pPsoxKpZXFyT0JyGlOnzv-2Tbvs7Q151fSIXleeNSIocP0RLTriL)

### 2. GeoJSON
You will need to find at least one source for an accurate GeoJSON 
> Example:
![LA GeoJson](https://lh3.googleusercontent.com/G1EA50V-3BSZBfPgRzjylG_v1cLdigVFbop9boIAveLoHYbmajKyzgvbLdjdKagiv6JlqqSZiaMovxlpK8zjIytWH7iIbeO19LOdHwRU9LEw61wwrS6ByTS52tDnHz4mPTAan9mL)

Find `nameProperty` and `idproperty` in the GeoJson file you have sourced
> Example: 
![GeoJson Properties](https://lh6.googleusercontent.com/Ov_76vMR3uKEyWE2_g_f0ABWzGeBmbeZpGBeL_CLmQBNk4mJ8BLbYafqQ9oaV86OEarPoYKF-nK8VHr6o5pFqFrfPuXbRpQQh5AEYdS7ZJ0W6rEkUugHjyOTH1nAZrhpwR_zHzCA)

### 3. Metadata
The metadata field `data_show_map` must be set to `true`.