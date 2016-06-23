JPF Inspector may be configured. Most default configuration happens in the `jpf.properties` file in the `jpf-inspector` folder but it may be overwritten with properties from the system under test or in other ways as usual for JPF. 

It is possible this document will become out of date. However, all configuration options should have their defaults set in the Inspector's `jpf.properties` file and you may find additional, undocumented, options there.

## User Configuration

* `jpf-inspector.theme` determines whether the console is displayed as black text on white background (default) or white text on black background. Use the value `black_on_white` for the first option and `white_on_black` for the second option.
* `shell`: In your SuT properties file, you must put a shell such as `shell=.shell.basicshell.BasicShell` to use JPF Inspector. If you don't set up a shell in this way, JPF Inspector won't launch at all.
* `jpf-inspector.safe-mode` determines whether you can unsafely execute commands even though JPF is currently running. For example, using the command "print" while execution is not stopped usually results in an error and so it will be prevented in safe mode. It is recommended to use the default value `true`.
* `jpf-inspector.ignore-breakpoints-in-ignored-classes`, if set to `true` will cause breakpoints to be ignored when the topmost stack frame is in a ignored class (as specified in the configuration file).
* `jpf-inspector.ignored-classes` determines the ignored classes for the purposes of ignoring breakpoints. You may use the `*` sign as a wildcard. The default value is `java.*,javax.*,sun.*`.

### Search class

When using JPF Inspector, your search class must be Inspector-aware by implementing the `gov.nasa.jpf.inspector.server.jpf.SearchInspectorExtension` interface. If it doesn't, most things will still work but you may experience problems.

There are several ways to implement this extension:

1. Use the `gov.nasa.jpf.inspector.server.jpf.DFSearchInspector` search class (which is just `DFSearch` with the extension implemented).
2. Create a subclass of your preferred search class and have the subclass implement the `SearchInspectorExtension` interface. In your subclass's `terminate()` method, you must call `inspector.getStopHolder().terminating()`. See the `DFSearchInspector` class for a reference implementation.
3. Use the `gov.nasa.jpf.inspector.server.jpf.SearchWrapper` as your search class and set the configuration property `search.classwrapped` to your actual search class, such as, say, `gov.nasa.jpf.search.RandomSearch`. An example configuration would thus be:
```
search.class=gov.nasa.jpf.inspector.server.jpf.SearchWrapper
search.classwrapped=gov.nasa.jpf.search.RandomSearch
```

## Maintainer Configuration
Unless you are a JPF Inspector maintainer, you probably won't need to worry about these configuration properties:

* **Classpath loading**: I don't fully understand this myself.
* **Shell panel section**: Adds the `gov.nasa.jpf.inspector.frontends.jpfshell.InspectorPrimaryConsolePanel` as a panel to the JPF Shell.