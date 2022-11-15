# Modifying the assembly of 3Dash (aka hacking)

## Windows
1. Download [dnspy](https://github.com/dnSpy/dnSpy/releases/tag/v6.1.8)
2. Put the `Assembly-CSharp.dll` in to dnspy (you can find this in \_data/managed)
3. Also there is a `PathCreator.dll` inside the directory
4. Do whatever you like :D you just have to know C#
5. Then File > Save Module

## Linux
1. You can use wine to open exes (it may be a bit laggy though)
2. You can compile [dnspy](https://github.com/dnSpy/dnSpy), make sure you have `dotnet`
```bash
git clone --recursive https://github.com/dnSpy/dnSpy.git
cd dnSpy
dotnet build
```

## MacOS
I have no idea
