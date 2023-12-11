# Basic Assets
> last updated for 1.1.0

ObjLog has some basic components you will need to learn to use it, this page covers those basic components and how to use them.

## LogNodes

LogNodes are the core of ObjLog, they are how you log data in your projects.

### Usage

A new LogNode can be defined as follows.

```python
from objlog import LogNode
from ObjLog.LogMessages import Info

logger = LogNode(name="Logger")

# log messages

logger.log(Info("Hello, world!"))

```

there are many parameters to defining a log node for ultimate customizability.

### Parameters

#### ```name: str```

the ```name``` attribute is a required attribute when defining a LogNode. It defines what process to register the log messages under, it is purely for visual and organization purposes.

#### ```log_file: str | None = None```

the ```log_file``` attribute is purely optional. And allows you to set a log file to save messages to. setting it to ```None``` means that there is no log file. Otherwise it is treated as a path to a file in an existing directory. The file does not have to exist beforehand.

#### ```print_to_console: bool = False```

the ```print_to_console``` attribute is an optional ```bool``` parameter for LogNodes, if enabled, it will print messages logged to the LogNode to the console.

#### ```print_filter: list | None = None```
the ```print_filter``` attribute only works if ```print_to_console``` is enabled, it uses a whitelist of classes to determine if it should print a message or not.

example:

```python
from objlog import LogNode
from objlog.LogMessages import Debug, Info

# create lognode

log = LogNode(name="example", print_to_console=True, print_filter=[Info])  # will only print info messages, but not debug messages.
```

#### ```max_messages_in_memory: int = 500```

the ```max_messages_in_memory``` attribute specifies how many messages should be stored in the log node at once, most operations on log messages only work with log messages in memory.

#### ```max_log_messages: int = 1000```

the ```max_log_messages``` attribute specifies how many messages can be stored in the log file specified in ```log_file``` attribute. It will do nothing if there is no log file.

#### ```log_when_closed: bool = True```
the ```log_when_closed``` attribute specifies if a message stating ```LogNode closed.``` should be logged when you ```del``` the LogNode.

### Methods

#### ```log(message, override_log_file: str | None = None, force_print: tuple[bool, bool] = (False, False), preserve_message_in_memory: bool = True) -> None```

the ```log()``` method allows you to log a ```LogMessage``` to the LogNode.

##### Parameters

###### ```message```

the LogMessage you want to save, required.

###### ```override_log_file: str | None = None```

an optional override to where the LogNode saves messages.

###### ```force_print: tuple[bool, bool] = (False, False)```

this overrides the LogNode's default behavior when determining if it should print a message to the console or not.

the FIRST value in the tuple is whether to override the LogNode's preferences or not.

the SECOND value is whether to print the message or not. (only applies if the first value is set to true)

###### ```preserve_message_in_memory: bool = True```

this is a parameter usually used for debugging, but it decides if the message you are logging should enter the saved list of LogMessages in the LogNode.

#### ```set_output_file(self, file: str | None, preserve_old_messages: bool = False) -> None```

(if you see this, tell @kokonico to "finish the god damn docs"