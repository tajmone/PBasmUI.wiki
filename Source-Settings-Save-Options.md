    PureBASIC v5.61

A close look at the different ways the PureBASIC IDE can save source file configurations.

-----

**Table of Contents**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="true" lowercase_only_ascii="true" uri_encoding="true" depth="3" -->

- [IDE Settings](#ide-settings)
    - [Retriving The IDE Settings](#retriving-the-ide-settings)
        - [Code Example](#code-example)
- [The Three Cfg-Modes](#the-three-cfg-modes)
    - [Source-Cfg Mode](#source-cfg-mode)
    - [File-Cfg Mode](#file-cfg-mode)
    - [Folder-Cfg Mode](#folder-cfg-mode)
- [External Links](#external-links)

<!-- /MarkdownTOC -->

-----

# IDE Settings

In "__Preferences » Editor »  Save Settings to:__" you can specify where the IDE should save and load the compiler options of a source file.

![PureBASIC IDE Editor Preferences][IDE SaveSettingsTo]

There are four options available, with three different ways to handle how compiler options are saved/loaded:

- __The end of the Source file__ — settings are saved as a comments block at the end of each source file. 
- __The file &lt;filename&gt;.pb.cfg__ — for each source file, a corresponding `<filename>.pb.cfg` file is created. The file is a PureBASIC preference file.
- __A common file project.cfg for every directory__ — a single `project.cfg` preference file is created within a folder, the settings of each source file are grouped in a Preference Group named as the source file.
- __Don't save anything__

For the sake of brevity, in these pages we'll refer to them as "_cfg-modes_" (configuration modes):

- _source-cfg_ mode
- _file-cfg_ mode
- _folder-cfg_ mode

## Retriving The IDE Settings

The cgf-mode settings are saved in the PureBASIC IDE preferences file ("`PureBasic.prefs`"), under the "`SaveSettingsMode`" key ("`[Global]`" group/section):

``` INI
;  PureBasic IDE Preference File
; 
; 
[Global]
SaveSettingsMode = 2
```

The possible values for the "`SaveSettingsMode`" key are in the range 0-2, mirroring the order of the dropdown's options:

|                      CFG-MODE                     | VAL |
|---------------------------------------------------|-----|
| __The end of the Source file__                    | `0` |
| __The file &lt;filename&gt;.pb.cfg__              | `1` |
| __A common file project.cfg for every directory__ | `2` |
| __Don't save anything__                           | `3` |

The user configuration for "__Editor » Save Settings to:__" can be easily retrived using the [Prefernce] library. From within a tool invoked from the IDE, the full path to the PureBASIC preferences file (on the user's machine) can be accessed by reading the environment variable `PB_TOOL_Preferences`.

### Code Example

Here is an example on how an external tool can retrive the settings (must be compiled to binary and launched as an external tool from the IDE, otherwise the `PB_TOOL_Preferences` env var won't be available):

``` purebasic
; PureBASIC 5.61 | by Tristano Ajmone | Public Domain
; ==============================================================================
;                  Read IDE Preferences for "SaveSettingsMode"                  
; ==============================================================================
; Example: get the user's PB IDE settings for "Editor -> Save Settings to:" from
; a custom external tool (must be launched from the IDE as tool).

Enumeration
  ; Possible values for "SaveSettingsMode" key in "PureBasic.prefs":
  #CFG_SOURCE ; = 0 | The end of the Source file 
  #CFG_FILE   ; = 1 | The file "<filename>.pb.cfg"
  #CFG_FOLDER ; = 2 | A common file "project.cfg" for every directory
  #CFG_NONE   ; = 3 | Don't save anything
EndEnumeration
#CFG_NOT_FOUND = -1 ; In case the Key is not found (shouldn't happen)

; PB_TOOL_Preferences (env var): Full path and filename of the IDE's Preference file
If OpenPreferences(GetEnvironmentVariable("PB_TOOL_Preferences"))
  PreferenceGroup("Global")
  Select ReadPreferenceInteger("SaveSettingsMode", #CFG_NOT_FOUND)
    Case #CFG_NOT_FOUND
      MessageRequester("WARNING", "Setting not found.")
      End
    Case #CFG_SOURCE
      Result$ = "The end of the Source file"
    Case #CFG_FILE
      Result$ = "The file <filename>.pb.cfg"
    Case #CFG_FOLDER
      Result$ = "A common file project.cfg For every directory"
    Case #CFG_NONE
      Result$ = "Don't save anything"
  EndSelect
  ClosePreferences()
Else
  MessageRequester("ERROR!", "Unable to open the PB IDE preferences file.",
                   #PB_MessageRequester_Error)
  End
EndIf
MessageRequester("RESULT", "The IDE is configured to save source settings to:" +
                           #CRLF$ + Result$)
```

# The Three Cfg-Modes

All three cfg-modes use the same `Key = Value` approach, they just differ in the way they store them. For detailed references on how the settings shown in the IDE are mapped to file, see the dedicated Wiki page:

- [Compiler Options Mapping]

The _file-cfg_ and _folder-cfg_ modes create PureBASIC preference files, and they can be read using the [Preference] library. Prefrences files are like a Windows [INI file].

The _source-cfg_ mode stores the key-value pairs as commented lines within the source file. A custom approach is required to read preferences stored in this mode, as the [Preference] library can't read comments.

## Source-Cfg Mode

Settings saved in this mode are gathered in a single comments block at the end of the source file. The PureBASIC IDE hides them from view in the editor, so you'll need to open the source file with another plain text editor in order to view them.

A settings comments-block looks like this:

``` PureBasic
End ; <= Last line of code
; IDE Options = PureBasic 5.61 (Windows - x64)
; CursorPosition = 2
; EnableAsm
; EnableXP
```

> __TIP__ — A quick way to check if a source file contains settings at its end is to look for the `IDE Options` key, which is always present in any type of saved settings. This key-value pair indicates the PB IDE version used to edit the source file.

## File-Cfg Mode

A "`<filename>.pb.cfg`" file is just a preference file, like those managed by the PureBASIC's [Preference] library. Since in this mode each configuration file is associated to a single source file, no Preference Groups are used.

For source files with extensions "`*.pbi`" and "`*.pbf`" (ie: include- and form-files) the corresponding configuration files will be "`<filename>.pbi.cfg`" and "`<filename>.pbf.cfg`", respectively.

The contents of a `*.pb.cfg` file looks like this:

``` INI
IDE Options = PureBasic 5.61 (Windows - x64)
CursorPosition = 2
EnableAsm
EnableXP
```

## Folder-Cfg Mode

The "`project.cfg`" is just a preference file, like the "`<filename>.pb.cfg`" of the file-cfg mode, except that it contains the settings of multiple source files. Each source file's settings are grouped in a Preference Group (aka _section_, in [INI file] terminology) named as the source file.

When parsing a "`project.cfg`" file, the [`PreferenceGroup(filename$)`][PreferenceGroup()] command allows to select the settings of the desired source file.

Here is an example of a "`project.cfg`" storing the configuration of two source files ("`helloworld.pb`" and "`fibonacci example.pb`"):

``` INI

[helloworld.pb]
  IDE Options = PureBasic 5.61 (Windows - x64)
  CursorPosition = 2
  EnableXP
  EnableUser
  UseIcon = pb5.ico
[fibonacci example.pb]
  IDE Options = PureBasic 5.61 (Windows - x64)
  ExecutableFormat = Console
  CursorPosition = 1
  Compiler = PureBasic 5.61 (Windows - x86)
```



# External Links

[PureBASIC Documentation:]

- [Customizing the IDE]
- [Preference]

[Wikipedia:]

- [INI file]

[PureBASIC Documentation:]: http://www.purebasic.com/documentation/index.html "PureBASIC online documentaion index"

[Customizing the IDE]: http://www.purebasic.com/documentation/reference/ide_preferences.html

[Preference]: http://www.purebasic.com/documentation/preference/index.html "PureBASIC Preference library and file format documentaion"

[PreferenceGroup()]: http://www.purebasic.com/documentation/preference/preferencegroup.html "PureBASIC Preference library documentation: PreferenceGroup() command"

[Wikipedia:]: https://en.wikipedia.org/ "Wikipedia Homepage"

[INI file]: https://en.wikipedia.org/wiki/INI_file "INI file page at Wikipedia"

[Compiler Options Mapping]: ./Compiler-Options-Mapping "Wiki Page: Compiler Options Mapping"

[IDE SaveSettingsTo]: ./IDE561_Prefs_SaveSettingsTo.png "PureBASIC IDE v5.61: Preferences » Editor » Save Settings to"
