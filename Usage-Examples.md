## Basic Usage
The quickest way to use **SBLogger** is to simply create an instance of it. Then just use the methods available for outputting your logs:
````cpp
...
#include "SmallBetterLogger.hpp"
...
int main()
{
  sblogger::StreamLogger logger();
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

## Logging with Parameters
````cpp
#include "SmallBetterLogger.hpp"

int main()
{
  sblogger::StreamLogger logger();

  logger.WriteLine("{0} {1} {2} {0}", "Foo", "bar");

  return 0;
}
````
Output:
````console
Foo bar {2} Foo
````

***

Or:
````cpp
#include "SmallBetterLogger.hpp"

int main()
{
  sblogger::StreamLogger logger();

  logger.WriteLine("{0} {1} ", "Foo", "bar", "foobar");

  return 0;
}
````
Output:
````console
Foo bar
````
### Logging an Object
**This assumes you have followed the steps explained in the [Logging Objects](Logging-Messages#Logging-Objects) section.**
````cpp
#include "SmallBetterLogger.h"

class MyClass;

int main()
{
  MyClass myObj();
  sblogger::StreamLogger logger();
  
  logger.WriteLine("{0}", myObj);

  return 0;
}
````
Output:
````console
# Assuming the operator added "This is my object" as data to std::ostream
This is my object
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

## Using Placeholders
More information about placeholders can be found in the [Placeholders](Logging-Messages#Placeholders) section.
````cpp
#include "SmallBetterLogger.hpp"

int main()
{
  sblogger::StreamLogger logger("[%Y-%m-%d %H-%M-%S] %msg [%^er]\n");
  
  logger.Error("This is an error with a custom format.\n");
  
  return 0;
}
````
Output:
````console
[2019-11-07 13:37:00] This is an error with a custom format. [ERROR]
````