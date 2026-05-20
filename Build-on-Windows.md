# Setup
### 1. Download and Install **`Git for Windows`**.
https://github.com/git-for-windows/git/releases/download/v2.51.0.windows.1/Git-2.51.0-64-bit.exe


### 2. Create an empty directory for the project. 
This guide uses **`C:\nara\dev\reone`** as an example. You can use any directory, but make sure to adjust instructions accordingly.

### 3. Open the directory and **`Git Bash`**.
Open the directory, right-click for a context menu, and click on **`Open Git Bash here`**
Enter the following command and press **`Enter`**. You can copy commands from this guide, and insert them to Git Bash using **`Shift-Insert`** keyboard shortcut.

<img width="793" height="817" alt="Open Git Bash here" src="https://github.com/user-attachments/assets/4e7e17a5-ead1-40b1-bb37-3ad2e6fe5b1f" />

### 4. Download repository **`reone`**.
Copy the following command and press **`Enter`**:

_`git clone https://github.com/modawan/reone`_

<img width="1198" height="432" alt="git clone reone" src="https://github.com/user-attachments/assets/e70bcde4-625e-4326-9fd9-ef9a51fd0e21" />


### 5. Download repository **`vcpkg`**.
Enter another command and press **`Enter`**:

_`git clone https://github.com/microsoft/vcpkg`_

<img width="1076" height="402" alt="git clone vcpkg" src="https://github.com/user-attachments/assets/1050cb5a-b7da-41fa-93c5-f4754e694f1f" />


### 6. Download **`CMake`**.
Enter 3 more commands:

_`curl -OL https://github.com/Kitware/CMake/releases/download/v4.1.0/cmake-4.1.0-windows-x86_64.zip`_

<img width="1262" height="404" alt="download cmake with curl" src="https://github.com/user-attachments/assets/97ba3da2-4043-45d1-b443-6608c8259341" />

_`unzip cmake-4.1.0-windows-x86_64.zip`_

After unzip is done, you can delete the zip file.

<img width="866" height="398" alt="unzip cmake zip" src="https://github.com/user-attachments/assets/ba9fa2ab-f5a8-489f-b136-3f5d54e23dba" />

_`mv cmake-4.1.0-windows-x86_64 cmake`_

<img width="798" height="404" alt="rename to just cmake" src="https://github.com/user-attachments/assets/bdb5782d-9031-45c2-a174-9f59fa04e395" />


### 7. Setup **`VCPkg`**. 
Enter the following commands:

_`export VCPKG_ROOT="$PWD/vcpkg"`_

_`export PATH="$VCPKG_ROOT:$PATH"`_

_`bootstrap-vcpkg.sh`_

<img width="823" height="524" alt="bootstrap vcpkg" src="https://github.com/user-attachments/assets/bced09ed-6cb3-4116-a701-9d03142f2837" />


### 8. Install all build dependencies.
Use the following command.  It is one long line. Insert it and press Enter:

_`vcpkg/vcpkg install --triplet x64-windows boost-algorithm boost-endian boost-format boost-functional boost-program-options boost-json glm sdl2 glew openal-soft libmad ffmpeg wxwidgets gtest`_

<img width="759" height="415" alt="run vcpkg install" src="https://github.com/user-attachments/assets/aeb0c36f-5d86-4fee-b8e5-9296e3dba458" />

### 9. Run **`CMake`**.

_`cmake/bin/cmake -B reone/build -S reone -DCMAKE_TOOLCHAIN_FILE="$PWD/vcpkg/scripts/buildsystems/vcpkg.cmake"`_

<img width="766" height="659" alt="run cmake" src="https://github.com/user-attachments/assets/602e88ca-d7ef-4b0e-9933-c30a8580b99e" />



***

# Build
### 10. Go to build folder in reone folder and launch **`reone.sln`**.
Example: **`C:\nara\dev\reone\reone\build`**

<img width="761" height="391" alt="open reone.sln in Visual Studio" src="https://github.com/user-attachments/assets/ade746d6-c224-4ba8-82fb-20e11b611fc3" />

### 11. Right-click **`ALL_BUILD -> Build`**. 
Wait for the build process to complete.

<img width="920" height="458" alt="ALL_BUILD" src="https://github.com/user-attachments/assets/836332ed-7792-4e8a-83e1-0d78027a763a" />

### 12. Run `launcher.exe`
Then go to the project directory, then `build\debug\bin`, and run `launcher.exe`.
For example, `C:\nara\dev\reone\reone\build\debug\bin`:

<img width="1324" height="573" alt="open launcher.exe" src="https://github.com/user-attachments/assets/32ee08ef-4655-4ac9-b3fb-6a7da439a948" />

### 13. Choose the KOTOR game directory. 
Here we use a Steam version of the game

<img width="662" height="286" alt="select KOTOR game directory" src="https://github.com/user-attachments/assets/15ca66ff-729c-433d-abdc-2215312581df" />

### 14. Click **`Save configuration`**. 
Launcher should generate a **`reone.cfg`** configuration file.

<img width="900" height="368" alt="save configuration" src="https://github.com/user-attachments/assets/7b32cbfc-27f8-411e-b081-b04c254ac649" />

### 15. After that, go back to **`Visual Studio`** and right-click on **`engine -> Properties`**

<img width="863" height="495" alt="open engine properties" src="https://github.com/user-attachments/assets/69c548d8-5f02-435e-b613-12cd45bb7988" />

### 16. In the  window click on **`Debugging`**. 
Change Working Directory from **`$(ProjectDir)`** to **`$(TargetDir)`** and press OK.

<img width="843" height="541" alt="change ProjectDir" src="https://github.com/user-attachments/assets/02542762-14fc-4f55-8fae-9b37123e4e7c" />

<img width="843" height="539" alt="to TargetDir" src="https://github.com/user-attachments/assets/2ed9b1b1-13df-453a-9440-3245d48ec14e" />


***

# Run
### 17. Right-click on **`engine -> Debug -> Start New instance`**

<img width="925" height="426" alt="start reone" src="https://github.com/user-attachments/assets/4db61fc9-5fcc-48ca-9da5-81e41128cc5a" />

### 18. Done

<img width="1034" height="802" alt="main menu" src="https://github.com/user-attachments/assets/ccf3a976-40f4-40a0-9a5b-816ff243f3ad" />


***
