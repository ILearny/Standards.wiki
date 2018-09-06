Jim Christopher (Application Instrumentation using log4net)  
Nuget: ```install-package log4net```  
Link: https://logging.apache.org/log4net/  
For Java: log4j  

## Basic configuration
```
// Configure
log4net.Config.BasicConfigurator.Configure();

// Get a Logger
var log = log4net.LogManager.GetLogger(typeof(Program));

// Log : Default is Console Log
log.Info("Hello from log4net!");
```

## Introduction
- Logging Event: can be stored anywhere (more than one storage)
  - Storage: Application Event Log (Appender) , SQLServer Database (Appender), Local Text File (Appender)
  - Log Levels: DEBUG, INFO, WARN, ERROR, FATAL

## Configuration
### Xml Configuration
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
    <appender name="File" type="log4net.Appender.FileAppender" >
      <file value="GuiApplicationLog.txt" />
      <layout type="log4net.Layout.SimpleLayout" />
    </appender>

    <root>
      <level value="All" />
      <appender-ref ref="Console" />
    </root>
  </log4net>
</configuration>
```
### Code Based - requires compilation
```
var layout = new SimpleLayout();
layout.ActivateOptions();

var appender = new ConsoleAppender();
appender.Layout = layout;
appender.ActivateOptions();

var hierarchy = (Hierarchy)LogManager.GetRepository();
Logger root = hierarchy.Root;
root.Level = log4net.Core.Level.All;

BasicConfiguration.Configure(appender);

// Usage
ILog log = LogManager.GetLogger(typeof(Program));
log.Info("Info!");
```

### Common Config Issues   
- (No error and No log so ensure below points)
- Forgetting to Initialize ```log4net.Config.<basicConfigurator>.Configure();```
- Ensure Logging Level is not OFF ``` <level value="All" /> ```
- Look for Configuration errors in debugger output window of Visual Studio
- Make sure Layout is set for Appenders ``` <layout type="log4net.Layout.SimpleLayout" />```
- Make sure Appenders is set for Loggers``` <appender-ref ref="Console" />```

### Log Level, Appenders - Hierarchy
- Log Level Order: Debug > Info > Warn > Error > Fatal
  - At root Levl
  ```
   <root>
      <level value="All" />
      <appender-ref ref="Console" />
    </root>  
  ```
  - Logger Object Properties
  ```
  <logger name="Sample.Program" >
    <level value="INFO" />
      <appender-ref ref="File" />        // prints twice on Console. AS the root one also gets copied
      <appender-ref ref="Console" />
  </logger>
  ```

### Appenders
- Common Properties: Level, Layout, Filter
- Console Appender
- Colored Console Appender
```
<configuration>
  <configSections>
    <section name="log4net" type="log4net.config.Log4NetConfigurationSectionHandler, log4net" />
  </configSections> 

  <log4net>
    <appender name="Console" type="log4net.Appender.ColoredConsoleAppender" >
      <target value="Console.Out" />
      <mapping>
        <level value="DEBUG" />
        <foreColor value="Green" />
      </mapping>
      <mapping>
        <level value="ERROR" />
        <foreColor value="Red, HighIntensity" />
      </mapping>
      <mapping>
        <level value="FATAL" />
        <foreColor value="Red" />
        <backColor value="White" />
      </mapping>
      <layout type="log4net.Layout.SimpleLayout" />
    </appender>
    
    ...
  </log4net>
</configuration>
```






