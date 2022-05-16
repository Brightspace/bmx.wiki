## Getting BMX

### Linux

These steps were tested on a Ubuntu distro running on WSL2.
* Start in your home directory `cd ~`
* Download the BMX Linux binary `wget https://github.com/Brightspace/bmx/releases/download/v2.0.1/bmx_2.0.1_linux_amd64.zip`
* Unzip BMX to temporary directory `unzip bmx_2.0.1_linux_amd64.zip -d ./bmx`
* Remove the zip file `rm bmx_2.0.1_linux_amd64.zip`
* Move to the BMX directory `cd bmx`
* Rename the BMX binary `mv bmx_v2.0.1 bmx`
* Move the binary to your application directory `sudo mv bmx /usr/local/bin`
* Delete the temporary directory `rm -R bmx`
* Confirm the installation `bmx version`

If you create a config file, do not set `allow_project_configs=true`. There is a bug affecting BMX on Linux that causes BMX to crash when this property is enabled.

### macOS

* Download the Darwin build on the [V2.0 Beta page](https://github.com/Brightspace/bmx/releases/tag/v2.0.1-beta) page
* UPDATE Monterey > The file is seen as a Document. After download the file must be changed to an Executable file with: `chmod a+x bmx`
* Rename `bmx_darwin_amd64` or however the executable is named to `bmx`
* Move the file to `/usr/local/bin/` -> if the executable is in your downloads directory run `mv ~/Downloads/bmx /usr/local/bin`
* Open you terminal and run the executable `/usr/local/bin/bmx`, likely it will be blocked from running due to an unidentified developer
* If blocked, go into Mac  Security and Privacy settings to override block
* You should now be able to run `bmx` in your terminal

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
