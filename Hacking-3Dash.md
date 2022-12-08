# Modifying the assembly of 3Dash (aka hacking)

## Tips
- Use unity's ["IMGUI"](https://docs.unity3d.com/ScriptReference/GUI.html) for well, gui (buttons, text and other stuff)
- Original dnSpy contains malware, please don't use that
- Check out my [reverse engineering](https://github.com/RewardedIvan/3DPS/wiki/Reverse-Engineering), you will get familier with the client without looking at the code

## Windows
1. Download [dnSpyEx](https://github.com/dnSpyEx/dnSpy/releases/latest)
2. Put the `Assembly-CSharp.dll` in to dnspy (you can find this in \_data/managed)
3. Also there is a `PathCreator.dll` inside the directory
4. Do whatever you like :D you just have to know C#  
5. Then File > Save Module

## Linux
1. You can use wine to open exes (it may be a bit laggy though)
2. You can compile [dnSpyEx](https://github.com/dnSpyEx/dnSpy), make sure you have `dotnet`
```bash
git clone --recursive https://github.com/dnSpyEx/dnSpy
cd dnSpy
dotnet build
```

## MacOS
I have no idea
