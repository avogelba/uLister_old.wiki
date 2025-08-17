# Compiling & Release

## Get external

1. Get Oracle Insigt Out Viewer SDK (VW sdk).

**Note:**
* 8.5.7 from Oct 18, 2023 is last that supports 32 Bit and 64 Bit.
* 8.5.8 is only 64 Bit.

2. Get Visual studio 2022 Comunity from Microsoft
3. Get Git for windows
4. Download project from github
>    git clone --recursive https://github.com/avogelba/uLister
5. Unpack VW SDK in to external directories
```
\source\externals\VW sdk 64x
\source\externals\VW sdk 32x
```
6. Change code if required
7. change version in \source\src 
> ulister.rc
8. change version in \release
```
pluginst.inf
Totalcmd.ru.diz
Totalcmd.diz
```
9. change history in \\release
```
readme_ru.html
readme.html
```
10. Compile Project Release|Win32 and Release|x64
11. Check for compile errors
12. Run Powershell in \ and enter version (or pack manually)
>release.ps1


## Links

Oracle Outside In Techology [Downloade 8.5](https://www.oracle.com/content-management/webcenter-content/technologies/webcenter/outside-in-technology.html).

Git for Windows [Download](https://git-scm.com/downloads/win).

Visual Studio Comunity [Website](https://visualstudio.microsoft.com/vs/community/).