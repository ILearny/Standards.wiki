- Jim Christopher (Application Instrumentation using log4net)
- Nuget: ```install-package log4net```  
- Link: https://logging.apache.org/log4net/  
- For Java: log4j  

- Basic configuration
```
// Configure
log4net.Config.BasicConfiguration.Configure();

// Get a Logger
var log = log4net.LogManager.GetLogger(ypeof(Program));

// Log
log.Info("Hello from log4net!");
```
