This is really hard to research. Like, _really_ hard. It's like trying to find a professional, human translator and googling "translator" only to find a few dozen terrible machine translators. Try searching for "JSON formatting" and see what comes up. I did find some things, but I don't think any of them are amazing solutions. Workable, though.

### Human Readable String
[This stackoverflow post](https://stackoverflow.com/questions/9609843/convert-json-hash-to-human-readable-string) has a good example of this. It doesn't use any machine learning to convert JSON formatted error messages into human readable strings. We're pretty limited if we do it this way because it's effectively all hard-coded.

**Input**
```
{"success":false,"errors":{"image":["file must be at least 1024x768px in size."]},"content_type":"text/json"}
```

**Output**
```
Image file must be at least 1024x768px in size.
```

**Implementation**
```javascript
$("#errors").empty();
$.each(responseJSON.errors, function(key, value) {
    $("#errors").append("<div>" + key + " " + value + "</div>");
});
```

### Graph
There's a javascript module called [Chart.js](https://www.chartjs.org/) that can plot different kinds of graphs based on JSON data. It looks really neat, has cool animations and stuff too. I think this is the prettiest way to present the data, but it might be a bit limited as well in that it may require numerical data, or data in a specific format. It also may not necessarily be what we want to display. It might be useful for statistics data for the course admins, though. [Canvasjs](https://canvasjs.com/javascript-charts/json-data-api-ajax-chart/) is an alternative.

[Interactive Sample](https://www.chartjs.org/samples/latest/charts/bar/vertical.html)