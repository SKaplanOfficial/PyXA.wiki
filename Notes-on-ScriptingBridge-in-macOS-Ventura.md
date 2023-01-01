## Getting around SBApplication.open_() limitations

Most applications support AppleScript's "open" command, and calling `open_([NSURL])` on an _SBApplication_ instance generally returns a _document_-class _SBObject_. However, in some circumstances, ScriptingBridge's `open_()` method is not flexible enough to adequately match AppleScript's "open" command. For example, when working with Database Events, you use "open database [POSIX path]" to open a locally stored database file. ScriptingBridge's `open_()` method has no clear way to specify that you want to open a _database_ object instead of a _document_ object. To get around this, you must create a new instance of a _database_ object, with the correct name and location properties, then call `open_([database object])`. Refer to the code below, which aims to open a database stored at "/Users/exampleUser/Documents/test.dbev":

```python
import AppKit
import ScriptingBridge

>>> app = ScriptingBridge.SBApplication.alloc().initWithBundleIdentifier_("com.apple.databaseevents")
>>> db_prototype = app.classForScriptingClass_("database").alloc().initWithProperties_({"name": "test", "location": "/Users/exampleUser/Documents/"})
>>> app.databases().addObject_(db_prototype)
>>> db = app.open_(db_prototype)
>>> print(db.records()[0])
<SBObject @0x600002f35830: <class 'reco'> id 694049232 of <class 'DATA'> \"test\" of application \"Database Events\" (73966)>
```

The same procedure might be useful for other applications.