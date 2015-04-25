Welcome to the sieve wiki!

Sieve requests begin as JSON objects with the following layout:

    var request = {
            "url" : "https://api.github.com/repos/alexose/sieve/commits",
            "selector" : ".commit .date"
        };

By default, Sieve uses the JSONSelect engine, which expects to receive raw JSON.  If your target URL doesn't return raw JSON, however, you can specify other selector engines:

    var request = {
            "url" : "http://google.com/finance",
            "selector" : "//td[@class='price']",
            "engine" : "xpath"
        };

You can then POST the request directly to the Sieve server:

    $.post("http://sieve.server.example", request, function(result){
        console.log(result);
    });

Which will log the following data to the console:

    {
        "result":[
            "2014-02-12T18:19:31Z",
            "2014-02-12T18:19:31Z",
            "2014-02-12T15:36:45Z",
            "2014-02-12T15:36:45Z",
            "2014-02-12T15:00:53Z"
        ]
    }

If your access control policy is particularly restrictive, don't worry!  You can also put provide the JSON as a base64-encoded URL parameter. It sounds crazy, but it's actually not so bad in practice:

    var string = btoa(JSON.stringify(json));

    $.ajax({
        url : "http://sieve.server.example?callback=?",
        data : { json : string },
        dataType : "jsonp",
        success: function(result){
            console.log(result);
        }
    });