# Web-scraping
Building a Data Pipeline: From City Names to Flight Schedules. Have you ever wondered how data travels from scattered web sources to a clean, structured table you can actually use? This article walks through the creation of a multi-step data pipeline that gathers information about cities, their populations, weather, airports, and flights.
gvty

## Here's how it was executed!
The art of making sense of data is at the core of data engineering. When we scrape information from the web, run it through an ETL pipeline, and connect our tables to MySQL using Python in Jupyter Notebook, it feels like solving a Lego puzzle.

First, we laid the foundation by gathering the key information that will shape the pipeline. Then we made sure the data was complete and usable through careful extraction and cleaning. Step by step, these pieces come together to turn scattered raw data into something organised, reliable, and ready to work with.

As data engineers, we were expected to help the company GANS build a useful pipeline to improve their e-scooter availability based on demand and weather forecasts. Our goal was to piece together the right data sources, starting with weather information scraped from city Wiki-webpages. Using Beautiful Soup, we pulled weather details linked to each city’s longitude, latitude and country name, making the data easy to map and compare. This process is well known as web scraping. To enrich the pipeline further, we also gathered basic population information, giving the company a clearer picture of how weather and demographics might influence e-scooter usage.

As we pictured, the whole integration process, the pipeline really started taking shape with a simple city table (the town model), holding all the spatial and demographic details, basically the base layer that decides where each block of the puzzle will fit. After that came the weather table, capturing environmental conditions like cloudiness, rainfall, and the expected timing of rain. Then we added a demographic layer (population table).

The script scraped population numbers from the same city pages, cleaned them, and attached a timestamp for when the data was collected. All of this went into a new population table, making it easier to keep track of how population data shifts over time and how it might relate to mobility needs.

##Integrating Weather Forecasts

This also gave us a chance to work with the OpenWeatherMap API, which provides hourly forecasts and helps us track how environmental factors shift across different cities. The tricky part was dealing with the different data formats, and at times it felt like the latitude and longitude were the real culprits behind the mess.

From there, the ETL process tied everything together: extracting data from both web pages and APIs, transforming it into clean and meaningful datasets, and finally loading it into a relational database for proper storage and analysis. By automating this workflow, we turned scattered online information into a structured system that captures how geography, environment, and mobility interact in the real world.

After obtaining the necessary information related to weather, we sewed it into a weather dataframe (weather_df).

##Mapping Airports

Once we had our main anchor points in place, we stumbled onto something new: The AeroDataBox. Using the API key, we were able to fetch the airport information. An API key is a unique code that lets you access an API securely and identifies you as an authorised user.

It turned out to be a kind of magic box packed with airport codes and flight APIs that linked each city to its nearest travel hubs. Using the unique four-letter ICAO identifiers, we built an airports table and connected each airport to its corresponding city.

This became our next layer on top of the foundation, adding a mobility perspective that highlighted how people move in and out of these regions. The goal was to estimate how many tourists might be arriving, so we could better anticipate the demand for e-scooters in those areas depending on the weather forecast.

Even though we couldn’t actually build an imaginary land, this setup was the closest we could get to treating the project like a functional model. But unlike Lego blocks, real datasets don’t always click together neatly. The mismatched formats made it tough to connect everything from MySQL to Jupyter Notebook, and half the battle became figuring out which line of code was breaking instead of just placing a piece where it “should” fit.

##Tracking Flights

In the final stage, we focused on bringing in live flight data within a fixed time window so the script could pull arrival schedules for the next 24 hours. Since the API only allows 12-hour queries, the function runs twice a day, once in the morning and once in the evening, to cover the full range. The flights table stores each flight’s arrival and departure airports, scheduled times, and identifiers, creating a constantly updated snapshot of air traffic. This layer becomes essential for predicting when e-scooter demand might spike, tying directly back to the project’s main goal. Altogether, the system forms a connected ecosystem of cities, weather, airports, and flights stored neatly in a MySQL database. And the real magic came from automating the entire update process through GCP (Google Cloud Platform), which honestly felt surprisingly efficient and well-suited to real-world challenges.

