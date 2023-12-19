# LogMessage
> 1.2.0

A ```LogMessage``` object is a message to be logged into a LogNode, it is extremely customizable and powerful.
It should not be used directly, as it is designed to be a parent class for classes.

## Usage

```python
from objlog import LogNode
from objlog.LogMessages import Debug, Info, Warn, Error, Fatal

# Log messages

log = LogNode("logger", print_to_console=True)

log.log(Debug("This is a debug message"))
log.log(Info("This is an info message"))
log.log(Warn("This is a warning message"))
log.log(Error("This is an error message"))
log.log(Fatal("This is a fatal message"))
```

## Builtins

by default, there are several built in LogMessages.

### ```Debug```

A debug message, in rich blue.

label: DEBUG

### ```Info```

An informative statement, in lime green.

label: INFO

### ```Warn```

A dangerous territory, in solar yellow.

label: WARN

### ```Error```

We're gonna die, in lava red.

label: ERROR

### ```Fatal```

Yea, We're dead, in panicking pink.

label: FATAL

## Custom Messages

To build a custom log message, create a new class that has the LogMessage class as it's parent, than set the variables ```color``` and ```level``` to your own values.

```python
from objlog import LogMessage

class custom(LogMessage):
   color = "\033[96m"  # set to standard python color, this is colorful cyan.
   level = "CUSTOM"  # set to what you want to appear in the log
```

## variables

## ```unix```
the unix timestamp when the message was logged.
> replaces ```unix_timestamp```

## Parameters

### ```message```
> message: str

the ```message``` attribute is the message you would like to log as a string.

## Methods

### ```colored()```
> colored() -> str:

the ```colored``` method returns a version of the log message string with the color escape sequences provided by the message.

## dunder methods

### ```__str__()```
returns an uncolored string of the message as how it would appear in the console.

### ```__repr__()```

returns the following f string:
```{self.level}: {self.message}```

### ```__eq__()```

checks the UUID's of 2 messages, and returns ```True``` if they are the same. only works with other ```LogMessage```s or their child classes.

### ```__ne__()```

checks the uuid's of 2 messages, and returns ```True``` if they are not the same. only works with other ```LogMessage```s or their child classes.