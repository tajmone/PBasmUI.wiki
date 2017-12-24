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

_... to be continued ..._

## 2. Compile/Run Options

![PureBASIC IDE Compile/Run Options][IDE CompTab 2]

_... to be continued ..._


## 3. Compiler Constants Options

![PureBASIC IDE Compiler Constants Options][IDE CompTab 3]

_... to be continued ..._


## 4. Version Information Options

![PureBASIC IDE Version Information Options][IDE CompTab 4]

_... to be continued ..._


## 5. Compiler Resources Options

![PureBASIC IDE Compiler Resources Options][IDE CompTab 5]

_... to be continued ..._


# External Links

[PureBASIC Documentation:]

- [Compiling your programs]




[PureBASIC Documentation:]: http://www.purebasic.com/documentation/index.html "PureBASIC online documentaion index"

[Compiling your programs]: http://www.purebasic.com/documentation/reference/ide_compiler.html

[Source Settings Save Options]: ./Source-Settings-Save-Options "Wiki Page: Source Settings Save Options"

[IDE Comp]: ./IDE561_CompilerOptions.png "PureBASIC IDE v5.61: Compiler Options for non-Project File"
[IDE CompProj]: ./IDE561_CompilerOptionsProj.png "PureBASIC IDE v5.61: Compiler Options for Project File"

[IDE CompTab 1]: ./IDE561_CompilerTab1_CompilerOptions.png "PureBASIC IDE v5.61: Compiler Options"
[IDE CompTab 2]: ./IDE561_CompilerTab2_CompileRun.png "PureBASIC IDE v5.61: Compile/Run Option"
[IDE CompTab 3]: ./IDE561_CompilerTab3_Constants.png "PureBASIC IDE v5.61: Constants Options"
[IDE CompTab 4]: ./IDE561_CompilerTab4_VersionInfo.png "PureBASIC IDE v5.61: Version Information Options"
[IDE CompTab 5]: ./IDE561_CompilerTab5_Resources.png "PureBASIC IDE v5.61: Compiler Resources Options"

