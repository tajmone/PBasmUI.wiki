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

> __NOTE__ — The following screenshots and settings apply to non-project files only. Project source files will show a slightly different __Compiler Options__ dialog.

For more details on the various compiler options, see:

- [PureBASIC Documentation: Compiling your programs][Compiling your programs]

## 1. Compiler Options

![PureBASIC IDE Compiler Options][IDE Comp 1]

_... to be continued ..._

## 2. Compile/Run Options

![PureBASIC IDE Compile/Run Options][IDE Comp 2]

_... to be continued ..._


## 3. Compiler Constants Options

![PureBASIC IDE Compiler Constants Options][IDE Comp 3]

_... to be continued ..._


## 4. Version Information Options

![PureBASIC IDE Version Information Options][IDE Comp 4]

_... to be continued ..._


## 5. Compiler Resources Options

![PureBASIC IDE Compiler Resources Options][IDE Comp 5]

_... to be continued ..._


# External Links

[PureBASIC Documentation:]

- [Compiling your programs]




[PureBASIC Documentation:]: http://www.purebasic.com/documentation/index.html "PureBASIC online documentaion index"

[Compiling your programs]: http://www.purebasic.com/documentation/reference/ide_compiler.html

[Source Settings Save Options]: ./Source-Settings-Save-Options "Wiki Page: Source Settings Save Options"

[IDE Comp 1]: ./IDE561_Compiler1_CompilerOptions.png "PureBASIC IDE v5.61: Compiler Options"
[IDE Comp 2]: ./IDE561_Compiler2_CompileRun.png "PureBASIC IDE v5.61: Compile/Run Option"
[IDE Comp 3]: ./IDE561_Compiler3_Constants.png "PureBASIC IDE v5.61: Constants Options"
[IDE Comp 4]: ./IDE561_Compiler4_VersionInfo.png "PureBASIC IDE v5.61: Version Information Options"
[IDE Comp 5]: ./IDE561_Compiler5_Resources.png "PureBASIC IDE v5.61: Compiler Resources Options"

