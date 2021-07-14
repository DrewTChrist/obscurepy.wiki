# Advanced Usage
Obscurepy can accept custom handler classes to handle AST nodes in ways that it might not on its own.
This can be useful to quickly make large changes to source code or to replace entire nodes with complex and obscure
source.

To enable loading of custom handlers obscurepy is executed with the `p` flag:
```shell
obscure --filepath=my_module.py -p
```

Custom handlers are loaded from a `plugins` package in whichever directory obscurepy is executed from.
```
.
├── my_module.py
└── plugins
   ├── __init__.py
   └── classdef_handler.py
```

To create a custom handler:
1. Create a plugins directory
2. Inside the plugins directory create a file named `__init__.py`
3. Create a handler file `classdef_handler.py`
```python
from obscurepy.handlers.handler import Handler


class ClassDefHandler(Handler):

    def __init__(self, log=False, verbose=False):
    super(ClassDefHandler, self).__init__(log, verbose)
    self.execution_priority = 1

    def visit_ClassDef(self, node):
        node.name = 'FooClass'
        return node
```
4. Import your handler in `plugins/__init__.py`
```python
from plugins.classdef_handler import ClassDefHandler
```
Any handler in `obscurepy.handlers` can be replaced with a custom handler so long as the basic structure and execution
priority match the original. The module names must match and the class names must match.
