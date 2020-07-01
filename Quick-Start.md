## Getting BMX

### Linux

TODO

### macOS

TODO 

### Windows 10 (x64)

* Create a folder named `bin` in `C:\` (`C:\bin`)
* Download `*windows_amd64.zip` on the [Releases](https://github.com/Brightspace/bmx/releases) page
* Extract `bmx_v*.exe`, and extract it into `C:\bin`
* Rename `bmx_v*.exe` to `bmx.exe`
* Add `C:\bin` to the `Path` environment variable (search for `Edit the system environment variables` in the Start Menu)
* You should now be able to run `bmx` in PowerShell or Command Prompt
* Create a folder named `.bmx` in your home folder (`%USERPROFILE%\.bmx`)
* Create a new file named `config` (no extension), and add your configurations to it (see below for details)

## Recommended Configuration File

These configurations should reduce the number of parameters you need to provide when using `bmx`:

```
org=<org>
user=<user>
allow_project_configs=true
```

E.g.

```
org=d2l
user=neverendingqs
allow_project_configs=true
```
