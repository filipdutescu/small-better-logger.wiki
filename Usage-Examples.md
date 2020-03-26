## Basic Usage
The quickest way to use **SBLogger** is to simply create an instance of it. Then just use the methods available for outputting your logs:
````cpp
...
#include "SmallBetterLogger.hpp"
...
int main()
{
  sblogger::StreamLogger logger;
  ...
  logger.WriteLine("Hello");
  logger.Write("{0}!", "World");
  ...
}
````
Output:
````console
Hello
World!
````

***

Or if you wanted to write to a file:
````cpp
...
#include "SmallBetterLogger.hpp"
...
int main()
{
  sblogger::FileLogger logger("mylog.log");
  ...
  logger.WriteLine("Hello");
  logger.Write("{0}!", "World");
  ...
}
````
Output:
````console
#In "mylog.log"
Hello
World!
````

## Adding Formats to Loggers
````cpp
#include "SmallBetterLogger.hpp"

int main()
{
  sblogger::StreamLogger logger("[MyLogFormat] ");
  logger.WriteLine("Foo");
  logger.WriteLine("Bar");

  return 0;
}
````
Output:
````console
[MyLogFormat] Foo
[MyLogFormat] Bar
````

## Indenting/Dedenting Messages
````cpp
#include "SmallBetterLogger.hpp"

int main()
{
  sblogger::StreamLogger logger("[MyLogFormat]");

  logger.Indent();
  logger.WriteLine("Hello World,");
  logger.Dedent();
  logger.WriteLine("This is my logger!");

  return 0;
}
````
Output:
````console
    [MyLogFormat] Hello World,
[MyLogFormat] This is my logger!
````