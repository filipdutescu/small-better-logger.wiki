There are 2 ways of logging messages using **SBLogger**:
  1. Through method calls, as seen in the [Logger Methods](#Logger-Methods) section,
  2. Through predefined macros, as seen in the [Logger Predefined Macros](Logger-Predefined-Macros) section

All of those methods allow for the usage of various defined [placeholders](#Placeholders), with some of those being exclusive to one of the methods (more in the [Placeholders](#Placeholders) section, further below).

## Logger Methods
All loggers have the following general methods for printing and formatting messages (inherited from ```sblogger::Logger```):
  * ```void Write(...)``` - write the message ```const std::string& message``` after replacing all [placeholders](#Placeholders) with the respective parameter value (ex.: ```"{0}"``` will be changed to the value of the first parameter after the string)
  * ```void WriteLine([...])``` - write the message ```const std::string& message``` after replacing all placeholders with the respective parameter value (ex.: ```"{0}"``` will be changed to the value of the first parameter after the string) and append the newline character (system dependent, define system macros for proper support, check the [Cross-Platform Info](Setting-Up#Cross-Platform-Info))
  * ```void Trace(...)``` - same as the ```sblogger::Write(...)``` method previously mentioned, with the addition that output from the call will only appear if the log level (at the time of the call) is at most ```sblogger::LOG_LEVELS::TRACE```
  * ```void Debug(...)``` - same as the ```sblogger::Write(...)``` method, with the addition that output from the call will only appear if the log level (at the time of the call) is at most ```sblogger::LOG_LEVELS::DEBUG```
  * ```void Info(...)``` - same as the ```sblogger::Write(...)``` method, with the addition that output from the call will only appear if the log level (at the time of the call) is at most ```sblogger::LOG_LEVELS::INFO```
  * ```void Warn(...)``` - same as the ```sblogger::Write(...)``` method, with the addition that output from the call will only appear if the log level (at the time of the call) is at most ```sblogger::LOG_LEVELS::WARN```
  * ```void Error(...)``` - same as the ```sblogger::Write(...)``` method, with the addition that output from the call will only appear if the log level (at the time of the call) is at most ```sblogger::LOG_LEVELS::ERROR```
  * ```void Critical(...)``` - same as the ```sblogger::Write(...)``` method, with the addition that output from the call will only appear if the log level (at the time of the call) is at most ```sblogger::LOG_LEVELS::CRITICAL```
  * ```int Indent()```/```int Dedent()``` - increase/decrease indent by 1
  * ```void Flush()``` - flushes the stream

> ***Note:*** *```sblogger::Write``` and ```sblogger::WriteLine``` methods use a logging level of **sblogger::LOG_LEVELS::TRACE**.*

> ***Note:*** *In order to set the logging level, you can do it either at compile or at run time. More information concerning them can be found either in the [Default Log Level](Setting-Up#Default-Log-Level).*

**```sblogger::StreamLogger```** contains an additional method:
  * ```void SetStreamType(sblogger::STREAM_TYPE streamType)``` - change the current stream type to a different ```sblogger::STREAM_TYPE```

**```sblogger::FileLogger```** (and thus **```sblogger::DailyLogger```** as well) also contains an additional method:
  * ```void ClearLogs()``` - removes all content from the log file

***

## Logger Predefined Macros
For all the aforementioned methods of logging there are also compile-time ways of outputting messages to streams. There are predefined macros for each method, with the exception of ```sblogger::Indent```, ```sblogger::Dedent``` and ```sblogger::Flush``` (and each logger's specific methods).
  * ```SBLOGGER_WRITE(x, ...)``` - write the message ```const std::string& message``` after replacing all [placeholders](#Placeholders) with the respective parameter value (ex.: ```"{0}"``` will be changed to the value of the first parameter after the string)
  * ```SBLOGGER_WRITELINE(x, ...)``` - same as ```SBLOGGER_WRITE(x, ...)```, but appends the newline character (system dependent, define system macros for proper support, check the [Cross-Platform Info](Setting-Up#Cross-Platform-Info))
  * ```SBLOGGER_TRACE(x, ...)``` - same as the ```SBLOGGER_WRITE(x, ...)``` method previously mentioned, with the addition that output from the call will only appear if the log level (at the time of the call) is at most ```sblogger::LOG_LEVELS::TRACE```
  * ```SBLOGGER_DEBUG(x, ...)``` - same as the ```SBLOGGER_WRITE(x, ...)``` method previously mentioned, with the addition that output from the call will only appear if the log level (at the time of the call) is at most ```sblogger::LOG_LEVELS::DEBUG```
  * ```SBLOGGER_INFO(x, ...)``` - same as the ```SBLOGGER_WRITE(x, ...)``` method previously mentioned, with the addition that output from the call will only appear if the log level (at the time of the call) is at most ```sblogger::LOG_LEVELS::INFO```
  * ```SBLOGGER_WARN(x, ...)``` - same as the ```SBLOGGER_WRITE(x, ...)``` method previously mentioned, with the addition that output from the call will only appear if the log level (at the time of the call) is at most ```sblogger::LOG_LEVELS::WARN```
  * ```SBLOGGER_ERROR(x, ...)``` - same as the ```SBLOGGER_WRITE(x, ...)``` method previously mentioned, with the addition that output from the call will only appear if the log level (at the time of the call) is at most ```sblogger::LOG_LEVELS::ERROR```
  * ```SBLOGGER_CRITICAL(x, ...)``` - same as the ```SBLOGGER_WRITE(x, ...)``` method previously mentioned, with the addition that output from the call will only appear if the log level (at the time of the call) is at most ```sblogger::LOG_LEVELS::CRITICAL```

> ***Note:*** *The ```x``` found in the macro parameters denotes the message that would be passed in the method calls, shown previously. In the case of the predefined macros it is mandatory to have it.*

> ***Note:*** *The predefined macros also expose placeholders for the ***file***, ***line*** and ***function*** information. Please check the [Placeholders](#Placeholders) section for more info related to placeholders.*

Another important aspect concerning this way of logging is that **those macros are available based on whether or not the ```SBLOGGER_LOG_LEVEL``` macro is defined** (which is defined and initialized by default with the ```SBLOGGER_LEVEL_TRACE``` value).

***

## Placeholders
**SBLogger** provides a good amount of placeholders at your disposal, in order to allow easier creation and formatting of logs. They vary from date related placeholders (such as for the current date or time) to colour placeholders (which allow you to add colours for ```sblogger::StreamLogger``` generated output). Below you can find a short summary of the most relevant of those placeholders:

| Placeholder     | Meaning                                                                      | Other                                                                                    |
|-----------------|------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|