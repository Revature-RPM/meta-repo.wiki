**NOTE:** This page assume the development environment is either Spring Tool Suite (STS)/Eclipse or that there is access to a CLI environment. If Visual Studio Code is the IDE of choice, please see its [configuration page](https://github.com/Revature-RPM/meta-repo/wiki/Visual-Studio-Code).

## How to Use the JAR File (CLI)

After writing some code, run `google-style-formatter --replace /path/to/file`, from Git Bash where `/path/to/file` is the relative path to the file to format. The formatter does not understand * unless it's pointed to a directory with Java files in it. For exmaple, `google-style-formatter --replace src/main/java/com/revature/rpm/services/*` would successfully format all Java files in that directory. The `--replace` flag is used to tell the formatter to write any changes it makes to the file. If this is omitted, the default behavior is to output the changes to the console without altering the file itself. Enter `google-style-formatter --help` for more options.

## Using the JAR over the Eclipse Plugin

It is recommended that the independent JAR be used instead of the Eclipse plugin for formatting files. For those using Visual Studio Code, this does not apply (see [Visual Studio Code](https://github.com/Revature-RPM/meta-repo/wiki/Visual-Studio-Code)) for more information. The JAR is preferred because the Eclipse plugin currently lags behind the JAR by a minor release at the time of this writing (11/10/2019). As a result, it misses some formatting that is corrected by the standalone JAR.

Regardless of using the JAR or the plugin, there is some formatting that cannot be automated and requires the developer manually correct. These include adding braces to conform with the "one true brace style" if they are missing and adding Java docs to every method.