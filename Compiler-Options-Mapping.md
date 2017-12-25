    PureBASIC v5.61

This reference page documents how each of the PureBASIC IDE compiler settings for a source file are stored in the file's configuration as preference keys (ie: `<KEY> =  <VALUE>` pairs, or just simple `<KEY>` entries).


-----

**Table of Contents**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="true" lowercase_only_ascii="true" uri_encoding="true" depth="3" -->

- [Introduction](#introduction)
- [IDE Compiler Options](#ide-compiler-options)
    - [1. Compiler Options](#1-compiler-options)
    - [2. Compile/Run Options](#2-compilerun-options)
    - [3. Compiler Constants Options](#3-compiler-constants-options)
    - [4. Version Information Options](#4-version-information-options)
    - [5. Compiler Resources Options](#5-compiler-resources-options)
- [Related Wiki Pages](#related-wiki-pages)
- [External Links](#external-links)

<!-- /MarkdownTOC -->

-----

# Introduction

PureBASIC IDE saves the compiler settings for each source file as `<KEY> =  <VALUE>` pairs, or simple `<KEY>` entries. Depending on the IDE preferences for "__Editor »  Save Settings to:__", these options will be stored in either:

- __The end of the source file__ — as a comments block. 
- __The `<filename>.pb.cfg` file __ — each source file has its own preference file.
- __A common file `project.cfg` for every directory__ —  a preference file divided into groups/sections, one for each source file in the folder

For more info, see the Wiki page dedicated to these IDE settings:

- [Source Settings Save Options]

Regardless of where the settings are stored, the keys/values used for mapping the IDE source setttings to file are exactly the same. 

# IDE Compiler Options

The __Compiler Options__ dialog can be accessed from PureBASIC IDE's menu "__Compiler » Compiler Options...__". The dialog has 5 tabs, and we'll examine how the options of each tab are mapped to file settings.

![PureBASIC IDE Compiler Options][IDE Comp]

> __NOTE__ — The following screenshots and settings refer to non-project files. Project source files will show a slightly different __Compiler Options__ dialog.

For example, the __Compiler Options__ dialog for a project file will show some settings not available for non-project files:

![PureBASIC IDE Compiler Options for project-file][IDE CompProj]

... namely: "__Input source file:__" and "__Output executable:__" settings are only available for project files, whereas non-project files will display the "__Main source file:__" setting instead.

From [PureBASIC Documentation][Compiling your programs]:

> The right side of the compiler options is almost the same as in the non-project mode and reflects the settings for the compile target that is currently selected on the left. The only difference are the "Input source file" and "Output executable" fields on the first tab. These fields have to be specified for all compile targets. Other than that, the compiler options are identical to the options described above. 
> 
> In project mode, the information about the compile target is stored in the project file and not in the individual source files. Information that belongs to the file (such as the folding state) are still saved for the individual source files in the location specified by the Preferences.


For more details on the various compiler options, see:

- [PureBASIC Documentation: Compiling your programs][Compiling your programs]

## 1. Compiler Options

![PureBASIC IDE Compiler Options][IDE CompTab 1]

- "__Main source file :__" » `UseMainFile = <file.pb>`
- "__Use Compiler:__" » `Compiler = PureBasic 5.61 (Windows - x86)`
- "__Use Icon:__" » ` UseIcon = <file.ico>`
- "__Enable inline ASM support :__" » `EnableAsm` (_false_ if absent)
- "__Create thread-safe executable:__" » `EnableThread` (_false_ if absent)
- "__Enable modern theme support :__" » `EnableXP` (_false_ if absent)
- "__Request Administrator mode for Windows Vista and above:__" » `EnableAdmin`  (_false_ if absent)
- "__Request User mode for Windows Vista and above :__" » `EnableUser` (_false_ if absent)
- "__Enable OnError lines support:__" » `EnableOnError` (_false_ if absent)
- "__Library Subsystem:__" » `SubSystem = SubSys1 SubSys2` (one or more subsystem, space separated)
- "__Executable format:__" » `ExecutableFormat = <format>`; one of:
    + "__Windows__" » absent key (default) ~~`ExecutableFormat`~~
    + "__Console__" » `ExecutableFormat = Console`
    + "__Shared DLL__" » `ExecutableFormat = Shared dll`
- "__Cpu Optimisation:__" » `CPU = <num>`; one of:
    + "__All CPU:__" » absent key (default) ~~`CPU`~~
    + "__Dynamic CPU__" » `CPU = 1`
    + "__CPU with MMX__" » `CPU = 2`
    + "__CPU with 3DNOW__" » `CPU = 3`
    + "__CPU with SSE__" » `CPU = 4`
    + "__CPU with SSE2__" » `CPU = 5`
- "__Linker options file:__" » `LinkerOptions = <file>`


## 2. Compile/Run Options

![PureBASIC IDE Compile/Run Options][IDE CompTab 2]

- "__Enable Debugger:__" » absent key (default) or `DisableDebugger`
- "__Enable Purifier:__" » `EnablePurifier` (_false_ if absent)
- "__Use selected Debugger:__" » `Debugger = <debugger>`; one of:
    + "__Integrated IDE Debugger__" » `Debugger = IDE`
    + "__Standalone GUI Debugger__" » `Debugger = Standalone`
    + "__Console only Debugger__" » `Debugger = Console`
- "__Use Warning mode:__" » `Warnings = <mode>`; one of:
    + "__Ignore Warnings__" » `Warnings = Ignore`
    + "__Display Warnings__" » `Warnings = Display`
    + "__Treat Warnings as Errors__" » `Warnings = Error`
- "__Executable command-line:__" » `CommandLine = <args string>`
* "__Current directory:__" » `CurrentDirectory = ..\some\relative\path\`
- "__Create temporary executable in the source directory:__" » `CompileSourceDirectory`
- "__Execute tools:__" » `EnabledTools = <tools list>` — where `<tools list>` is a comma-separated list of external IDE tools identifiers (Eg: `EnabledTools = SOME_IDE_TOOL,ANOTHER_IDE_TOOL`. Identifiers are generated by PB IDE transforming the tool's name to uppercase, replacing spaces with underscores, and using letters and numbers only (eg: "Some IDE Tool" becomes `SOME_IDE_TOOL`).

_... to be continued ..._


## 3. Compiler Constants Options

![PureBASIC IDE Compiler Constants Options][IDE CompTab 3]

- "__#PB_Editor_CompileCount:__" » `EnableCompileCount = <number>`
- "__#PB_Editor_BuildCount:__" » `EnableBuildCount = <number>`
- "__#PB_Editor_CreateExecutable__" » `EnableExeConstant`
- "__Custom constants:__" » multiple `Constant = <definition>` entries (one for each constant definition)

> __NOTE__ — Because "__Custom constants:__" supports environment variables through Bash-like syntax (eg: `$ENV_VAR`), the dollar syntax for string constants can't be used here (eg: `#MyStr$ = "text"` will not work).

__CUSTOM CONSTANTS EXAMPLE__

``` INI
  Constant = #TEXT = "a text constant"
  Constant = #NUMERIC = 4
  Constant = #EnvVar_Constant="Username is $USERNAME"
  Constant = #TITLE="This Is A Title"
  Constant = #MoreText = "hello"
```

In the `#EnvVar_Constant` from the above example, `$USERNAME` in `"Username is $USERNAME"` will be expanded to a string with the actual value of `USERNAME` env var because of the Bash-like dollar syntax (eg: `"Username is John Doe"`).

## 4. Version Information Options

For the sake of clarity, here is a vertically-stretched composite screenshot of the "__Version Info__" tab in order to show all it's fields at once (in the IDE you'll have to scroll down to see all fields):

![PureBASIC IDE Version Information Options][IDE CompTab 4]

For more information on using Version Information, see the dedicated Wiki page:

- [Version Information]

The settings of the above IDE screenshot translate to the following settings in the configuration file:


``` INI
  IncludeVersionInfo
  VersionField0 = 1.2.3.4
  VersionField1 = 4.3.2.1
  VersionField2 = My Company
  VersionField3 = My Super Product
  VersionField4 = v1
  VersionField5 = v1.0.1
  VersionField6 = Super Product EXE
  VersionField7 = SuperProduct
  VersionField8 = SuperProduct.exe
  VersionField9 = (c) Tristano Ajmone
  VersionField10 = Trademark
  VersionField11 = Developers Test Pre-Release
  VersionField12 = Test all Bug Fixes before release
  VersionField13 = mymail@super.com
  VersionField14 = http://www.super-product.com
  VersionField15 = VOS_NT_WINDOWS32
  VersionField16 = VFT_APP
  VersionField17 = 0809 English (United Kingdom)
  VersionField18 = CustomField1
  VersionField19 = CustomField2
  VersionField20 = CustomField3
  VersionField21 = Custom field 1 value
  VersionField22 = Custom field 2 value
  VersionField23 = Custom field 3 value
```

As the above example shows, all fields are sequentially mapped to `VersionField[n]`, where `n` is a number ranging from 0 to 23; the fields numbering doesn't always mirror their appearance order in the user interface (only the first 15 do). Unused/empty fields will be omitted from the configuration.

The following table show how the Version fields in the IDE are mapped to saved-settings keys:

|                      VERSION FIELD                       | SETTINGS KEY                                    |
|----------------------------------------------------------|-------------------------------------|
| __File Version (&#1495;,&#1495;,&#1495;,&#1495;)\*:__    | `VersionField0`                     |
| __Product Version (&#1495;,&#1495;,&#1495;,&#1495;)\*:__ | `VersionField1`                     |
| __Company Name\*:__                                      | `VersionField2`                     |
| __Product Name\*:__                                      | `VersionField3`                     |
| __Product Version\*:__                                   | `VersionField4`                     |
| __File Version\*:__                                      | `VersionField5`                     |
| __File Description\*:__                                  | `VersionField6`                     |
| __Internal Name\*:__                                     | `VersionField7`                     |
| __Original File Name\*:__                                | `VersionField8`                     |
| __Legal Copyright:__                                     | `VersionField9`                     |
| __Legal Trademarks:__                                    | `VersionField10`                    |
| __Private Build:__                                       | `VersionField11`                    |
| __Special Build:__                                       | `VersionField12`                    |
| __Email:__                                               | `VersionField13`                    |
| __Website:__                                             | `VersionField14`                    |
| __Custom Field 1__ (Key & Val)                           | `VersionField18` & `VersionField21` |
| __Custom Field 2__ (Key & Val)                           | `VersionField19` & `VersionField22` |
| __Custom Field 3__ (Key & Val)                           | `VersionField20` & `VersionField23` |
| __File OS:__                                             | `VersionField15`                    |
| __File Type:__                                           | `VersionField16`                    |
| __Language:__                                            | `VersionField17`                    |

_... to be continued ..._


## 5. Compiler Resources Options

![PureBASIC IDE Compiler Resources Options][IDE CompTab 5]

_... to be continued ..._



# Related Wiki Pages

- [Version Information]

# External Links

[PureBASIC Documentation:]

- [Compiling your programs]




[PureBASIC Documentation:]: http://www.purebasic.com/documentation/index.html "PureBASIC online documentaion index"

[Compiling your programs]: http://www.purebasic.com/documentation/reference/ide_compiler.html

[IDE Comp]: ./IDE561_CompilerOptions.png "PureBASIC IDE v5.61: Compiler Options for non-Project File"
[IDE CompProj]: ./IDE561_CompilerOptionsProj.png "PureBASIC IDE v5.61: Compiler Options for Project File"

[IDE CompTab 1]: ./IDE561_CompilerTab1_CompilerOptions.png "PureBASIC IDE v5.61: Compiler Options"
[IDE CompTab 2]: ./IDE561_CompilerTab2_CompileRun.png "PureBASIC IDE v5.61: Compile/Run Option"
[IDE CompTab 3]: ./IDE561_CompilerTab3_Constants.png "PureBASIC IDE v5.61: Constants Options"
[IDE CompTab 4]: ./IDE561_CompilerTab4_VersionInfo.png "PureBASIC IDE v5.61: Version Information Options"
[IDE CompTab 5]: ./IDE561_CompilerTab5_Resources.png "PureBASIC IDE v5.61: Compiler Resources Options"

[MSDN VERSIONINFO]: https://msdn.microsoft.com/en-us/library/windows/desktop/aa381058(v=vs.85).aspx "MSDN Library: VERSIONINFO resource"

[Source Settings Save Options]: ./Source-Settings-Save-Options "Wiki Page: Source Settings Save Options"
[Version Information]: ./Version-Information "Wiki Page: Version Information"
