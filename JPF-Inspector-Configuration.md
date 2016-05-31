JPF Inspector may be configured. Most default configuration happens in the `jpf.properties` file in the `jpf-inspector` folder but it may be overwritten with properties from the system under test or in other ways as usual for JPF. 

## User Configuration

* `jpf-inspector.theme` determines whether the console is displayed as black text on white background (default) or white text on black background. Use the value `black_on_white` for the first option and `white_on_black` for the second option.
* `shell`: In your SuT properties file, you must put a shell such as `shell=.shell.basicshell.BasicShell` to use JPF Inspector. If you don't set up a shell in this way, JPF Inspector won't launch at all.
* `jpf-inspector.safe-mode` determines whether you can unsafely execute commands even though JPF is currently running. For example, using the command "print" while execution is not stopped usually results in an error and so it will be prevented in safe mode. It is recommended to use the default value `true`.
* `jpf-inspector.ignore-breakpoints-in-ignored-classes`, if set to `true` will cause breakpoints to be ignored when the topmost stack frame is in a ignored class (as specified in the configuration file).
* `jpf-inspector.ignored-classes` determines the ignored classes for the purposes of ignoring breakpoints. You may use the `*` sign as a wildcard. The default value is `java.*,javax.*,sun.*`.

## Maintainer Configuration
Unless you are a JPF Inspector maintainer, you probably won't need to worry about these configuration properties:

* **Classpath loading**: I don't fully understand this myself.
* **Shell panel section**: Adds the `gov.nasa.jpf.inspector.frontends.jpfshell.JPFShellInspectorPanel` as a panel to the JPF Shell.