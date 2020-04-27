Welcome to the learning_ruby_on_rails wiki!

# learning_ruby_on_rails
Ruby on rails hands-on application(s)

1. Basics of ruby
2. Design a restful API in rails to serve cached weather information from a 3rd party weather API (OpenWeatherMap).
    
    This can serve as an integration layer to avoid rate limit of the external API. The app will have to end points:

    a. Weather information for next 5 days for one particular location (/weather/locations/<location_id>).

    b. Weather information in requested temperature units for next day for upto 5 different locations (/weather/summary?unit=<celsius|fahrenheit>&locations=<comma separated list of location ids>).
