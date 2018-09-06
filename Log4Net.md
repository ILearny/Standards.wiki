Jim Christopher (Application Instrumentation using log4net)  
Nuget: ```install-package log4net```  
Link: https://logging.apache.org/log4net/  
For Java: log4j  

## Basic configuration
```
// Configure
log4net.Config.BasicConfiguration.Configure();

// Get a Logger
var log = log4net.LogManager.GetLogger(ypeof(Program));

// Log : Default is Console Log
log.Info("Hello from log4net!");
```

## Introduction
- Logging Event: can be stored anywhere (more than one storage)
  - Storage: Application Event Log (Appender) , SQLServer Database (Appender), Local Text File (Appender)
  - Log Levels: DEBUG, INFO, WARN, ERROR, FATAL

### For Xml Configuration ``` log4net.Config.BasicConfiguration.Configure(); ```
    - By default it looks for app.config / web.config for XML Path
```
<configuration>
  <configSections>
    <section name="log4net" type="log4net.config.Log4NetConfigurationSectionHandler, log4net" />
  </configSections> 

  <log4net>
    <appender name="Console" type="log4net.Appender.ConsoleAppender" >
      <layout type="log4net.Layout.SimpleLayout" />
    </appender>
  </log4net>

  <root>
    <level value="All" />
    <appender-ref ref="Console" />
  </root>
</configuration>
```
