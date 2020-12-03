I designed this API to be very simple, but I highly recommend using [PostMan](https://www.postman.com) or a similar client to use it properly. You can of course create an interface to interact with the API, please feel free.

# Heroku

This project is hosted on Heroku at: https://adventofcode2020.herokuapp.com/

If you want to test the raw API via PostMan or a similar client I will refer to the above link as [Base] moving forward.

# Usage

I have designed the API with a basic routing scheme that follows the pattern below:

### Getting Answers

[Base]/day/<day #>/part1

or

[Base]/day/<day #>/part2

## PostMan Usage

Each of the routes are GET routes. So be sure to set the route method to GET.

### Header Tab

After changing your route method you'll need to change or add a key-value pair in the header tab. The following is exactly what you need to add/modify.

| KEY | VALUE |
|-----|-------|
| Content-Type | text/plain |

### Body Tab

Go into the body tab and select the RAW option, and paste your input data into the body section.

## Possible Outputs

If nothing was modified, and the input was directly from Advent of Code, it should return the correct and appropriate result<sup>1</sup>.

### Possible Errors

**Bad Request** - This error can happen if the data that was sent into the body could not properly be parsed. So if the route expects a list of numbers separated by new lines, it will fail parsing and return a Bad Request error.

**Not Found** - In the situation that the data parsed correctly by in trying to find the answer, and there is no default answer, the route will return a Not Found error.

<sup>1</sup>_At present all the "answers" to the challenges have been integers, so the return type from each API request will be an integer. If this changes moving throughout the Advent the appropriate type will be used as the return type._