Welcome to the Phausto wiki!

## Installation

To have Phausto working in your Pharo image, follow the next steps:

1. Download a new Pharo image. _(At the moment of this writing, Phausto was tested in Pharo 11, 12 , 13)_

2. Load the project in your image using Metacello, copy and execute in a Playground **_one_ of these** installation script.

   - Reccomended: if you want to use the _User Interface_, you need to install the CoypuIDE (it has Phausto as dependency):
   ```st
   Metacello new
	baseline: 'CoypuIDE';
	repository: 'github://pharo-graphics/CoypuIDE/';
	onConflict: [ :ex | ex useIncoming ];
	onUpgrade: [ :ex | ex useIncoming ];
	load
   ```

   - For advanced user: if you want to use _just_ Phausto:
   ```st
   Metacello new
    baseline: 'Phausto';
    repository: 'github://lucretiomsp/phausto:main';
    load
   ```

3. Check the Phausto `librariesBundle` for your OS are copied to the folder next to your `.image` file:

   <img width="700" alt="image" src="https://github.com/user-attachments/assets/849f1c6d-05f8-4013-af34-5b39c4094deb">

   **If you do not have the `librariesBundle` folder**, you can do it manually by:

   - Mac 🍎 [intel here](https://raw.githubusercontent.com/lucretiomsp/phausto/refs/heads/main/librariesBundle_mac_intel.zip) and [arm here](https://raw.githubusercontent.com/lucretiomsp/phausto/refs/heads/main/phaustoLibrariesM1.dmg)
   - Linux 🐧 [here](https://raw.githubusercontent.com/lucretiomsp/phausto/refs/heads/main/librariesBundle_Linux.zip)
   -- If Portaudio is not installed on your distribution, open and terminal and execute:
      ```c
      sudo apt install libportaudio2
      ```
   - Windows 🪟 [here](https://raw.githubusercontent.com/lucretiomsp/phausto/refs/heads/main/librariesBundle_windows_intel.zip)


> ### Warning for Mac 🍎!
> If you are using an Intel Mac, you need to open the three `.dylib` files and allow the execution in `Security & Privacy` settings.
>
> <img width="780" alt="image" src="https://github.com/user-attachments/assets/294be642-598d-4f45-a63d-d1461116b3cd">
> A terminal should be opened if the file could be executed, you can close it and continue with the installation.


4. Ready! You should be able to try the examples in the [README](https://github.com/lucretiomsp/phausto/blob/main/README.md).

## Export DSP developed in Phausto to different architectures
To be able to export your DSPs to a different architecture (C++, Cmajor, Bela, Julia, etcetera) you need to download the [architecture folder](https://raw.githubusercontent.com/lucretiomsp/phausto/refs/heads/main/architecture) and place the directory next to your Pharo image.