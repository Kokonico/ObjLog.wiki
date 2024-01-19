# LogNodes
> 1.2.0

LogNodes are the core of ObjLog, they are how you log data in your projects.

## Usage

A new LogNode can be defined as follows.

```python
from objlog import LogNode
from ObjLog.LogMessages import Info

logger = LogNode(name="Logger")

# log messages

logger.log(Info("Hello, world!"))

```

there are many parameters to defining a log node for ultimate customizability.

## Parameters

### ```name```
> name: str

the ```name``` attribute is a required attribute when defining a LogNode. It defines what process to register the log messages under, it is purely for visual and organization purposes.

### ```log_file```
> log_file: str | None = None

the ```log_file``` attribute is purely optional. And allows you to set a log file to save messages to. setting it to ```None``` means that there is no log file. Otherwise it is treated as a path to a file in an existing directory. The file does not have to exist beforehand.

### ```print_to_console```
> print_to_console: bool = False

the ```print_to_console``` attribute is an optional ```bool``` parameter for LogNodes, if enabled, it will print messages logged to the LogNode to the console.

### ```print_filter```
> print_filter: list | None = None

the ```print_filter``` attribute only works if ```print_to_console``` is enabled, it uses a whitelist of classes to determine if it should print a message or not.

example:

```python
from objlog import LogNode
from objlog.LogMessages import Debug, Info

# create lognode

log = LogNode(name="example", print_to_console=True, print_filter=[Info])  # will only print info messages, but not debug messages.
```

### ```max_messages_in_memory```
> max_messages_in_memory: int = 500

the ```max_messages_in_memory``` attribute specifies how many messages should be stored in the log node at once, most operations on log messages only work with log messages in memory.

#### ```max_log_messages```
> max_log_messages: int = 1000

the ```max_log_messages``` attribute specifies how many messages can be stored in the log file specified in ```log_file``` attribute. It will do nothing if there is no log file.

### ```log_when_closed```
> log_when_closed: bool = True

the ```log_when_closed``` attribute specifies if a message stating ```LogNode closed.``` should be logged when you ```del``` the LogNode.

### ```wipe_log_file_on_init```
> wipe_log_file_on_init: bool = False

wipes the log file (if there is one) on LogNode creation.

## Methods

### ```log()```
> log(message, override_log_file: str | None = None, force_print: tuple[bool, bool] = (False, False), preserve_message_in_memory: bool = True) -> None

the ```log()``` method allows you to log a ```LogMessage``` to the LogNode.

#### Parameters

##### ```message```

the LogMessage you want to save, required.

##### ```override_log_file```
> override_log_file: str | None = None

an optional override to where the LogNode saves messages.

##### ```force_print```
> force_print: tuple[bool, bool] = (False, False)

this overrides the LogNode's default behavior when determining if it should print a message to the console or not.

the FIRST value in the tuple is whether to override the LogNode's preferences or not.

the SECOND value is whether to print the message or not. (only applies if the first value is set to true)

##### ```preserve_message_in_memory```
> preserve_message_in_memory: bool = True

this is a parameter usually used for debugging, but it decides if the message you are logging should enter the saved list of LogMessages in the LogNode.

### ```set_output_file()```
> set_output_file(file: str | None, preserve_old_messages: bool = False) -> None

The ```set_output_file()``` method allows you to set a log file, and optionally load previously logged messages into it with the ```preserve_old_messages``` parameter. This will only load messages saved 

### ```dump_messages()```
> dump_messages(file: str, elementfilter: list | None = None, wipe_messages_from_memory: bool = False) -> None

the ```dump_messages()``` method allows you to export all saved messages to a log file without setting the log_file attribute of the LogNode. If you would like to wipe all messages that will be saved into the log from memory, just set ```mine_messages_from_memory`` to True.

### ```filter()```
> filter(typefilter: list, filter_logfiles: bool = False) -> None

the ```filter()``` method for LogNodes (not to be confused with the python built-in [```filter()```](https://docs.python.org/3/library/functions.html#filter)) function allows you to filter the messages in memory.

example:

```python
from objlog import LogNode
from objlog.LogMessages import Debug, Info

log = LogNode(name="logger")

log.log(Debug("Hello debugging world!"))
log.log(Info("Hello Informational world!"))

log.filter([Info]) # delete all log messages that are not Info messages

log.filter([Info], filter_logfiles=True)  # also remove messages from log files (if any)
```

### ```dump_messages_to_console()```
> dump_messages_to_console(elementfilter: list | None = None) -> None

the ```dump_messages_to_console()``` method is the exact same as the ```dump_messages()``` method, but it will dump the messages to the console, printing them.

### ```wipe_messages()```
> wipe_messages(wipe_logfiles: bool = False) -> None

wipes the messages stored in a LogNode from memory and optionally from log files.

### ```clear_log()```
> clear_log() -> None

clears the log file specified by a LogNode.

### ```set_max_messages_in_memory()```
> set_max_messages_in_memory(max_messages: int) -> None

can be used to change the max_messages_in_memory that was specified when creating the LogNode.

### ```set_max_messages_in_log()```
> set_max_messages_in_log(max_file_size: int) -> None

exact same as ```set_max_messages_in_memory()```, but for log sizes.

### ```get()```
> get(element_filter: list | None) -> list

gets all the LogMessages saved in memory, and returns them as a list with an optional message filter.

### ```squash()```
> squash(message: LogMessage) -> None

deletes all messages currently within the LogNode, and replaces them with a single message.

## dunder methods

### ```__repr__()```

returns the following string:

```LogNode (name) at output (log file)```

### ```__len__()```

returns how many messages are currently stored in memory.

### ```__contains__()```

check if a log node contains a specific log message. (by uuid)