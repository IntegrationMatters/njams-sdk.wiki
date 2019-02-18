# How can I provide settings to njams? #
### Since njams4-sdk-4.0.0 ###
To determine for your njams which settings provider to use, you have to create a Properties object **props**, with one property:
- njams.sdk.settings.provider=**NAME_OF_THE_SETTINGSPROVIDER**

After that you call the SettingsProviderFactory.getSettingsProvider(**props**) to get a provider object.
## Which providers are there? ##
There are 4 types of settings providers (You can write your own aswell, with the SettingsProvider interface)
### FileSettingsProvider ###
**NAME_OF_THE_SETTINGSPROVIDER** = "file"

This provider reads .json files. For the provider to know where the file is, you either have to create a Properties object
**fileProps**, with one property:
 - njams.sdk.settings.file=**PATH_OF_THE_JSON_FILE**

and call configure(**fileProps**), or you can just create the FileSettingsObject, it creates a File object for the name
"config.json".

After that, you can call loadSettings() to get an Settings object with the read properties.

### MemorySettingsProvider ###
**NAME_OF_THE_SETTINGSPROVIDER** = "memory"

This provider holds the properties just in memory.
When you call configure(**fileProps**), they will be safed in the MemorySettingsProvider as settings. If you call loadSettings() afterwards, you will get them back as a Settings object.

### PropertiesFileSettingsProvider ###
**NAME_OF_THE_SETTINGSPROVIDER** = "propertiesFile"

This provider loads and saves settings to a specified file in common Properties format. It also allows recursively 
loading parent properties via key! (Explained in the "Which settings can I set" section)

You either have to create a Properties object **fileProps**, with one property:
 - njams.sdk.settings.properties.file=**PATH_OF_THE_PROPERTIES_FILE**

and call configure(**fileProps**), or you don't call configure at all, a File object with the name
"config.properties" has been created on initialisation, or you call setFile(File **YOUR_FILE**) to set your properties file to be read from.

When you call loadSettings() the properties file will be read, and all its parent files aswell. If the child has any properties that the ancestors have aswell, they will be overridden by the child's property (only in the Settings object, not in the real file!).

### SystemPropertiesSettingsProvider ###
**NAME_OF_THE_SETTINGSPROVIDER** = "systemProperties"

This provider uses Java properties for the settings.
If you call configure(**fileProps**), nothing happens.
If you call loadSettings(), the System.getProperties() properties will be used as properties for the Settings object.

## Which settings can I set? ##
### Since njams4-sdk-4.0.5 ###
**For cloud communication:**
- njams.sdk.communication.cloud.maxPayloadBytes=YOUR-MAXPAYLOAD-BYTES (Default is 10485760)

This properties default is the upper cap of the json message filesize.
 
### Since njams4-sdk-4.0.4 ###
**For optional parameters:**
- njams.client.sdk.minqueuelength=YOUR-MINIMUM-QUEUELENGTH (Default is 1)

This properties default is 1 sender thread as core thread (that means it can't be closed even if its idle time has been exceeded) that can send project and log messages to the server.

- njams.client.sdk.senderthreadidletime=YOUR-SENDER-THREAD-IDLE-TIME (Default is 10000)(in ms)

This properties default is 10000 (ms) that means that idle sender threads that haven't send any message in the last 10 seconds and are not core threads will be removed.

### Since njams4-sdk-4.0.0 ###
**For Communication:**
- njams.sdk.communication=JMS|HTTP|HTTPS|CLOUD|YOUR-OWN-COMMUNICATION

This properties must be set for choosing between the communication types. For each of the previous types you have to use matching set of more properties:

For JMS (In General)

- njams.sdk.communication.jms := **pref** is always the prefix of the properties key. This as to be prepended on each properties left- hand side if the properties should be handed over to an initial context factory.

For JMS (EMS&trade; by Tibco):

**Necessary**

- **pref**.java.naming.factory.initial=com.tibco.tibjms.naming.TibjmsInitialContextFactory
- **pref**.java.naming.security.principal=JNDI-USERNAME
- **pref**.java.naming.security.credentials=JNDI-PASSWORD
- **pref**.java.naming.provider.url=PROVIDER_URL
- **pref**.connectionFactory=ConnectionFactory
- **pref**.username=JMS-USERNAME
- **pref**.password=JMS-PASSWORD
- **pref**.destination=YOUR-DESTINATION

**Optional**

- **pref**.destination.commands=YOUR-OTHER-TOPIC


For HTTP/HTTPS:

For Cloud:

For YOUR-OWN-COMMUNICATION:

**For configuration:**

**For settings:**

# How can I use a custom ProcessModelLayouter? #
If you don't want to use the default ProcessModelLayouter (SimpleProcessModelLayouter), you can do this:
### Since njams4-sdk-4.0.3 ### 
Use the NoopLayouter that does nothing. You can set the x and y coordinates and the width and height of every ActivityModel by your own. Create a NoopLayouter object ::= noopLayouter and call "setProcessModelLayouter(noopLayouter)" on your Njams object. 
### Since njams4-sdk-4.0.0 ###
Write your own layouter by implementing the interface com.im.njams.sdk.model.layout.ProcessModelLayouter. The method "layout(ProcessModel processModel)" needs to be overriden. Create a YourLayouter object ::= yourLayouter and call "setProcessModelLayouter(yourLayouter)" on your Njams object.
# How can I use password encoding for configuration files? #
### Since njams4-sdk-4.0.1 ###
1. Call ``` java -jar njams-sdk-4.x.x.jar YOUR_NOT_ENCODED_VALUE ```
2. Something like 
    ``` This is the encoded argument: 
        '??0190029006d0048004c0055000c0017002d00090005006a004d007100b500bd' (without '') for 'foo'. 
    ```   
    will appear if the encoding was successful, otherwise  
    ``` 
        The argument: 'foo' could not be encoded correctly. 
    ```  
    will appear.
***
**Attention**
Don't prepend '??' on the value you want to encode! This is used to determine which property is encoded. 
***
3. Go to the config file and replace the corresponding value with the encoded value. The SDK will decode it when needed.

# How can I use Datamasking feature and which values are masked by that? #
## Which values are masked? ##
### Since njams4-sdk-4.0.4 ###
The Datamasking works for the following values:
* TraceInput
* TraceOutput
* EventMessage
* EventCode
* EventPayload
* EventStackTrace
* StartData
* CorrelationLogId
* ExternalLogId
* BusinessObject
* ParentLogId
* BusinessService
* All other attributes

### Since njams4-sdk-4.0.0 ###
The Datamasking works for the following values:
* TraceInput
* TraceOutput
## How can I use Datamasking? ##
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
