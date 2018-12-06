### How can I use password encryption for configuration files?

### How can I use Datamasking Feature?
1. Datamasking is included in SDK and is configured via config file.
2. Stop the client where you want to configure datamasking.
3. Open the json file where the client stores its dynamic configuration (eg. Tracepoints). By default the file's name is "configuration.json". You can change the default name and destination of the configuration.json by handing over a property to the client with key: "njams.sdk.configuration.file.file" and value: `YOURPATH/YOURFILENAME.json`.
4. Add the maskings that you want to use as regex (regex as defined in java.util.regex.Pattern (SE 8)) in the "dataMasking" tag as a String array:  
``` "dataMasking" : [ "<requesturi>(\\p{Alpha}|/|\\p{Digit})*</requesturi>", "<requesturl>(\\p{Alpha}|/|\\p{Digit}|:|-)*</requesturl>" ]```

***
**Attention**

If the client hasn't been started yet or there were no dynamic changes from the server side like switching on tracing, there is no configuration file yet. You can create one with the following content:

```
    {  
      "logMode" : "COMPLETE",  
      "processes" : { },  
      "dataMasking" : [ ],  
      "recording" : true  
    }   
```
***
