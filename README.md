# Web-scraping
Building a Data Pipeline: From City Names to Flight Schedules. Have you ever wondered how data travels from scattered web sources to a clean, structured table you can actually use? This article walks through the creation of a multi-step data pipeline that gathers information about cities, their populations, weather, airports, and flights.
gvty

## Here's how it was executed!
The art of making sense of data is at the core of data engineering. When we scrape information from the web, run it through an ETL pipeline, and connect our tables to MySQL using Python in Jupyter Notebook, it feels like solving a Lego puzzle.

First, we laid the foundation by gathering the key information that will shape the pipeline. Then we made sure the data was complete and usable through careful extraction and cleaning. Step by step, these pieces come together to turn scattered raw data into something organised, reliable, and ready to work with.

As data engineers, we were expected to help the company GANS build a useful pipeline to improve their e-scooter availability based on demand and weather forecasts. Our goal was to piece together the right data sources, starting with weather information scraped from city Wiki-webpages. Using Beautiful Soup, we pulled weather details linked to each city’s longitude, latitude and country name, making the data easy to map and compare. This process is well known as web scraping. To enrich the pipeline further, we also gathered basic population information, giving the company a clearer picture of how weather and demographics might influence e-scooter usage.

As we pictured, the whole integration process, the pipeline really started taking shape with a simple city table (the town model), holding all the spatial and demographic details, basically the base layer that decides where each block of the puzzle will fit. After that came the weather table, capturing environmental conditions like cloudiness, rainfall, and the expected timing of rain. Then we added a demographic layer (population table).

The script scraped population numbers from the same city pages, cleaned them, and attached a timestamp for when the data was collected. All of this went into a new population table, making it easier to keep track of how population data shifts over time and how it might relate to mobility needs.

Integrating Weather Forecasts

This also gave us a chance to work with the OpenWeatherMap API, which provides hourly forecasts and helps us track how environmental factors shift across different cities. The tricky part was dealing with the different data formats, and at times it felt like the latitude and longitude were the real culprits behind the mess.

From there, the ETL process tied everything together: extracting data from both web pages and APIs, transforming it into clean and meaningful datasets, and finally loading it into a relational database for proper storage and analysis. By automating this workflow, we turned scattered online information into a structured system that captures how geography, environment, and mobility interact in the real world.

After obtaining the necessary information related to weather, we sewed it into a weather dataframe (weather_df).

Mapping Airports

Once we had our main anchor points in place, we stumbled onto something new: The AeroDataBox. Using the API key, we were able to fetch the airport information. An API key is a unique code that lets you access an API securely and identifies you as an authorised user.

It turned out to be a kind of magic box packed with airport codes and flight APIs that linked each city to its nearest travel hubs. Using the unique four-letter ICAO identifiers, we built an airports table and connected each airport to its corresponding city.

This became our next layer on top of the foundation, adding a mobility perspective that highlighted how people move in and out of these regions. The goal was to estimate how many tourists might be arriving, so we could better anticipate the demand for e-scooters in those areas depending on the weather forecast.

Even though we couldn’t actually build an imaginary land, this setup was the closest we could get to treating the project like a functional model. But unlike Lego blocks, real datasets don’t always click together neatly. The mismatched formats made it tough to connect everything from MySQL to Jupyter Notebook, and half the battle became figuring out which line of code was breaking instead of just placing a piece where it “should” fit.

Open in app
Sign up

Sign in

Search


Piecing Together Data: A Hands-On Journey Through Scraping, APIs, ETL, and SQL Integration
Naba
Naba

Follow
6 min read
·
Nov 20, 2025

Listen


Share

The art of making sense of data is at the core of data engineering. When we scrape information from the web, run it through an ETL pipeline, and connect our tables to MySQL using Python in Jupyter Notebook, it feels a bit like solving a Lego puzzle.

Press enter or click to view image in full size

Lego Land
First, we lay the foundation by gathering the key information that will shape the pipeline. Then we make sure the data is complete and usable through careful extraction and cleaning. Step by step, these pieces come together to turn scattered raw data into something organised, reliable, and ready to work with. Here are some snippets:

import requests
from bs4 import BeautifulSoup
from lat_lon_parser import parse
As data engineers, we were expected to help the company GANS build a useful pipeline to improve their e-scooter availability based on demand and weather forecasts. Our goal was to piece together the right data sources, starting with weather information scraped from city Wiki-webpages. Using Beautiful Soup, we pulled weather details linked to each city’s longitude, latitude and country name, making the data easy to map and compare. This process is well known as web scraping. To enrich the pipeline further, we also gathered basic population information, giving the company a clearer picture of how weather and demographics might influence e-scooter usage.

for city in cities:
    url = f"https://www.wikipedia.org/wiki/{city}"
    headers = {'User-Agent': 'Chrome/134.0.0.0'}
    response = requests.get(url, headers=headers)
    city_soup = BeautifulSoup(response.content, 'html.parser')
    # extract the relevant information
    city_latitude = city_soup.find(class_="latitude").get_text()
    city_longitude = city_soup.find(class_="longitude").get_text()
    country = city_soup.find(class_="infobox-data").get_text()
As I pictured the whole integration process, the pipeline really started taking shape with a simple city table (the town model), holding all the spatial and demographic details, basically the base layer that decides where each block of the puzzle will fit. After that came the weather table, capturing environmental conditions like cloudiness, rainfall, and expected timing of rain. Then we added a demographic layer (population table).

Press enter or click to view image in full size

Image Generator: Leonardo.Ai App
The script scraped population numbers from the same city pages, cleaned them, and attached a timestamp for when the data was collected. All of this went into a new population table, making it easier to keep track of how population data shifts over time and how it might relate to mobility needs.

    population_data = []

    for city in cities:
        
        # Use proper English Wikipedia URL format
        url = f"https://en.wikipedia.org/wiki/{city}"
        headers = {'User-Agent': 'Chrome/134.0.0.0'}

        response = requests.get(url, headers=headers)
        city_soup = BeautifulSoup(response.content, 'html.parser')

        city_population = city_soup.find(string="Population").find_next("td").get_text()
        city_population_clean = int(city_population.replace(",", ""))
        today = datetime.today().strftime("%d.%m.%Y")

        population_data.append({"City":city,
                            "Population": city_population_clean,
                            "Population_timestamp": today
                                })
Integrating Weather Forecasts

This also gave us a chance to work with the OpenWeatherMap API, which provides hourly forecasts and helps us track how environmental factors shift across different cities. The tricky part was dealing with the different data formats, and at times it felt like the latitude and longitude were the real culprits behind the mess.

Press enter or click to view image in full size

Image Generator: Leonardo.Ai App
From there, the ETL process tied everything together: extracting data from both web pages and APIs, transforming it into clean and meaningful datasets, and finally loading it into a relational database for proper storage and analysis. By automating this workflow, we turned scattered online information into a structured system that captures how geography, environment, and mobility interact in the real world.

weather_items = []
retrieval_time = datetime.now(berlin_timezone).strftime("%Y-%m-%d %H:%M:%S")
    for item in weather_json["list"]:
        weather_item = {"city": city,
            "forecast_time": item.get("dt_txt", None),
            "temperature": item["main"].get("temp", None),
            "forecast": item["weather"][0].get("main", None),
            "rain_in_last_3h": item.get("rain", {}).get("3h", 0),
            "wind_speed": item["wind"].get("speed", None),
            "data_retrieved_at": retrieval_time
        }
        weather_items.append(weather_item)
weather_df = pd.DataFrame(weather_items)
After obtaining the necessary information related to weather, we sewed it into a weather dataframe (weather_df).

Get Naba’s stories in your inbox
Join Medium for free to get updates from this writer.

Enter your email
Subscribe
Mapping Airports

Once we had our main anchor points in place, we stumbled onto something new: The AeroDataBox. Using the API key, we were able to fetch the airport information. An API key is a unique code that lets you access an API securely and identifies you as an authorised user.

all_airports = []

  for lat, lon in zip(latitudes, longitudes):
    # Construct the URL with the latitude and longitude
    url = f"https://aerodatabox.p.rapidapi.com/airports/search/location/{lat}/{lon}/km/50/16"

    # Make the API request
    response = requests.get(url, headers=headers, params=querystring)

    if response.status_code == 200:
      data = response.json()
      # print(f"API response for {lat},{lon}: {data}") # Uncomment to debug
      airports = pd.json_normalize(data.get('items', []))
      all_airports.append(airports)

  return pd.concat(all_airports, ignore_index=True)

# coordinates for cities
latitudes = [52.5200, 48.8567, 51.5072]
longitudes = [13.4050, 2.3522, -0.1275]

get_airports(latitudes, longitudes)
It turned out to be a kind of magic box packed with airport codes and flight APIs that linked each city to its nearest travel hubs. Using the unique four-letter ICAO identifiers, we built an airports table and connected each airport to its corresponding city.

airport_item = {"City_ID": city_id,
                "Airport_ICAO": airport.get("icao"),  # Changed from dt_text to icao
                "Airport_name": airport.get("name"),  # Changed from temp to name
                }
all_airports.append(airport_item)
This became our next layer on top of the foundation, adding a mobility perspective that highlighted how people move in and out of these regions. The goal was to estimate how many tourists might be arriving, so we could better anticipate the demand for e-scooters in those areas depending on the weather forecast.

Press enter or click to view image in full size

Even though we couldn’t actually build an imaginary land, this setup was the closest we could get to treating the project like a functional model. But unlike Lego blocks, real datasets don’t always click together neatly. The mismatched formats made it tough to connect everything from MySQL to Jupyter Notebook, and half the battle became figuring out which line of code was breaking instead of just placing a piece where it “should” fit.

Tracking Flights

In the final stage, we focused on bringing in live flight data within a fixed time window so the script could pull arrival schedules for the next 24 hours. Since the API only allows 12-hour queries, the function runs twice a day, once in the morning and once in the evening, to cover the full range. The flights table stores each flight’s arrival and departure airports, scheduled times, and identifiers, creating a constantly updated snapshot of air traffic. This layer becomes essential for predicting when e-scooter demand might spike, tying directly back to the project’s main goal. Altogether, the system forms a connected ecosystem of cities, weather, airports, and flights stored neatly in a MySQL database. And the real magic came from automating the entire update process through GCP (Google Cloud Platform), which honestly felt surprisingly efficient and well-suited to real-world challenges.

