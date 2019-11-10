**NOTE:** This page assume the development environment is either Spring Tool Suite (STS)/Eclipse or that there is access to a CLI environment. If Visual Studio Code is the IDE of choice, please see its [configuration page](https://github.com/Revature-RPM/meta-repo/wiki/Visual-Studio-Code).

## How to Use the JAR File (CLI)

After writing some code, run `google-style-formatter --replace /path/to/file`, from Git Bash where `/path/to/file` is the relative path to the file to format. The formatter does not understand * unless it's pointed to a directory with Java files in it. For exmaple, `google-style-formatter --replace src/main/java/com/revature/rpm/services/*` would successfully format all Java files in that directory. The `--replace` flag is used to tell the formatter to write any changes it makes to the file. If this is omitted, the default behavior is to output the changes to the console without altering the file itself. Enter `google-style-formatter --help` for more options.

## Configuring the Eclipse Plugin

Google has created a plugin for Eclipse which allows for automatic Google Style formatting. It can be installed as follows:

1. Go to the [releases page](https://github.com/google/google-java-format/releases) of the Google Style Formatter repository.
2. Scroll down to and select 1.6.
3. Download ` google-java-format-eclipse-plugin_1.6.0.jar`
4. Copy the pluggin's JAR to the `dropins` folder of the local Eclipse/STS installation. The `dropins` folder can be found at the root of the Eclipse/STS installation.
5. Launch Eclipse/STS and navigate to `Window > Preferences > Java > Code Style > Formatter > Formatter Implementation`.
6. Select `google-style-format` from the drop down menu.

Congratulations! You should now be able to format the current file using `Ctrl + A` followed by `Ctrl + Shift + F`. On OSX, this would be `Command + A` followed by `Command + Shift + F`. However, for reasons discussed in the next section, this is not the recommended approach to formatting source code in Google Style.

## Preferring the JAR over the Eclipse Plugin

It is recommended that the independent JAR be used instead of the Eclipse plugin for formatting files. For those using Visual Studio Code, this does not apply (see [Visual Studio Code](https://github.com/Revature-RPM/meta-repo/wiki/Visual-Studio-Code)) for more information. The JAR is preferred because the Eclipse plugin currently lags behind the JAR by a minor release at the time of this writing (2019/11/10). As a result, it misses some formatting that is corrected by the standalone JAR.

Regardless of using the JAR or the plugin, there is some formatting that cannot be automated and requires the developer manually correct. These include adding braces to conform with the "one true brace style" if they are missing and adding Java docs to every method.