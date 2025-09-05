# Snowpocalypse-

import urllib.request        # "import" tells Python: load a module (toolbox)
                             # "urllib" is a built-in package for working with URLs (web addresses)
                             # "." means go inside urllib and get "request" part
                             # "request" lets us send web requests (like open a website)
                             # so this line = "grab the tools for opening websites"

import json                  # "import" again = load another toolbox
                             # "json" = built-in module for JSON (JavaScript Object Notation)
                             # JSON is text with { } and [ ] that holds structured data
                             # NWS sends weather data in JSON, so we need this to read it
                             # this line = "grab the tools to read JSON data"


def get_forecast():          # "def" = define a function (a block of code we can run later)
                             # "get_forecast" = name of the function
                             # "()" = no input parameters right now
                             # ":" = start of a code block (everything indented after belongs to this function)


    url = "https://api.weather.gov/gridpoints/CLE/88,55/forecast"
                             # "url" = a variable name (we are creating it here)
                             # "=" means assign (store) something in the variable
                             # the thing on the right is a string (text between quotes)
                             # this string is the web address (endpoint) for the forecast
                             # CLE = Cleveland weather office, 88,55 = grid coordinates
                             # so url now holds the address we’ll request from


    req = urllib.request.Request(
                             # "req" = variable to hold our request object
                             # "=" assigns to it
                             # "urllib.request.Request(" means call the Request function from urllib.request
                             # we are creating a Request object (fancy container for a web request)
        url,                 # first argument = the URL string we made above
        headers={"User-Agent": "Snowpocalypse/1.0"}  
                             # "headers" = optional argument
                             # here we give a dictionary: {"User-Agent": "Snowpocalypse/1.0"}
                             # curly braces {} = dictionary (key : value pairs)
                             # "User-Agent" = the key (string)
                             # "Snowpocalypse/1.0" = the value (string)
                             # websites require "User-Agent" to know who is calling
                             # NWS blocks requests if no User-Agent is provided
    )                        # ")" closes the Request(...) call
                             # so now req = a Request object ready to be sent


    with urllib.request.urlopen(req) as response:
                             # "with" = context manager (safe open/close)
                             # "urllib.request.urlopen" = function that opens the URL or Request
                             # "(req)" = we pass our request object into urlopen
                             # "as response" = give the opened connection a name: response
                             # response is like a file object we can read from
                             # when the with-block ends, the connection closes automatically


        data = json.load(response)
                             # "data" = variable to hold parsed JSON
                             # "=" assign to it
                             # "json.load" = function to read JSON from a file-like object
                             # "response" is our open connection, so load reads JSON from it
                             # result = Python object (nested dicts and lists)
                             # now data is a dictionary representing all the forecast info


    periods = data["properties"]["periods"]
                             # "periods" = variable name
                             # "=" assign to it
                             # "data" = dictionary from JSON
                             # "["properties"]" = look up the key "properties" inside data
                             # that returns another dictionary
                             # "["periods"]" = look up the key "periods" inside that dictionary
                             # that returns a list of forecasts (each one is another dict)
                             # so now periods = list of forecast dictionaries


    for p in periods[:7]:
                             # "for" = start of a loop
                             # "p" = variable that will hold each item in the list as we loop
                             # "in" = go through each item of this list
                             # "periods" = the list of forecasts
                             # "[:7]" = slice notation → take only first 7 items (0 through 6)
                             # ":" means "from start to ...", "7" means "up to index 7"
                             # so periods[:7] = first 7 forecasts
                             # loop will run 7 times, each time p = one forecast dictionary


        name = p["name"]     
                             # "name" = variable
                             # "=" assign
                             # "p" = one forecast dictionary (like {"name": "Today", ...})
                             # "["name"]" = look up the key "name"
                             # result = string like "Today", "Tonight", "Monday"


        temp = p["temperature"]
                             # temp = variable
                             # "=" assign
                             # p["temperature"] = number from the dictionary, like 75


        unit = p["temperatureUnit"]
                             # unit = variable
                             # p["temperatureUnit"] = string, "F" or "C"


        cond = p["shortForecast"]
                             # cond = variable
                             # p["shortForecast"] = string description, like "Sunny", "Clear", "Rain Showers"


        print(f"{name}: {temp}°{unit} {cond}")
                             # "print" = function to show text in the console
                             # "f" before quotes = f-string (format string)
                             # inside {} we put variables to insert their values
                             # {name} replaced by p["name"]
                             # {temp} replaced by p["temperature"]
                             # {unit} replaced by p["temperatureUnit"]
                             # {cond} replaced by p["shortForecast"]
                             # "°" is just a degree symbol we typed in the string
                             # result = e.g. "Today: 75°F Sunny"


if __name__ == "__main__":   
                             # "if" = check a condition
                             # "__name__" = special built-in variable
                             # if we run this file directly, __name__ == "__main__"
                             # if we import this file into another, __name__ is different
                             # so this block only runs when script is executed directly


    get_forecast()
                             # call the function we defined above
                             # runs all the steps: request → parse → loop → print
