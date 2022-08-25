# Modifying the assembly of 3Dash (aka hacking)

## Windows
1. Download [dnspy](https://github.com/dnSpy/dnSpy/releases/tag/v6.1.8)
2. Put the `3DPS Client/3Dash PS_Data/Managed/Assembly-CSharp.dll` in to dnspy
3. Also there is a `PathCreator.dll` inside the folder
4. Do whatever you like :D you just have to know C#
5. Then File > Save Module

## Linux
1. You can use wine to open exes (it may be laggy though)
2. You can compile [dnspy](https://github.com/dnSpy/dnSpy), make sure you have `dotnet`
```bash
git clone --recursive https://github.com/dnSpy/dnSpy.git
cd dnSpy
dotnet build
```

## MacOS

brew install --cask dotnet-sdk
brew install git
brew install winetricks
```bash
git clone --recursive https://github.com/dnSpy/dnSpy.git
cd dnSpy
dotnet build
```