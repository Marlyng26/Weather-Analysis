# What latitude tells us about city weather

This project pairs city coordinates with weather observations and looks at how temperature, humidity, cloud cover, and wind vary with latitude. I split the temperature comparison by hemisphere because moving north takes you toward the equator in one hemisphere and away from it in the other.

The [saved dataset](output_data/cities.csv) contains 550 city observations. The temperature and wind values in this export use the API’s standard units, kelvin and meters per second. It is a snapshot of weather at collection time, so it answers a different question from a long-term climate average.

## Explore the project

- [WeatherPy](starter_code/WeatherPy.ipynb) shows city sampling, API collection, scatterplots, and the hemisphere comparisons.
- [VacationPy](starter_code/VacationPy.ipynb) uses the saved observations to narrow down vacation locations and look for nearby hotels.
- [Cloud cover by latitude](output_data/Cloudiness_vs_Latitude_All_Cities.png) is one of the saved plots.

You can inspect the CSV and notebook outputs directly on GitHub. Refreshing the weather requires an OpenWeather API key. The hotel and map cells also depend on the original Google Maps services and Jupyter widget setup.
