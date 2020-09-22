**Development**

This information is designed for a VisualStudio 2017 environment.

**Qt** must be installed locally on your computer. The library is based on the **Qt 5.11.2** installation.

Create an Environment variable (System settings or via batch file when starting the development environment) for the **%QTDIR%**, which should result in something like this: ...\Qt\5.11.2\msvc2017_64

Install the **Qt VS Tools** Add-on for Visual Studio

In the Qt VS Tool options add a new Qt Version with the name: $(QTDIR). This will disable the path selection and read the path from the environment variable.

When you want to be able to use the provided batch files the following environment variables should be provided:

**Variable name**	**Purporse**							**Example**
%UI_CORE_ROOT%		The root directory of this library				...\uiCore
%DEVENV_ROOT%		The root directory of the development environment		...\Microsoft Visual Studio\2017\Community\Common7\IDE (devenv.exe must be included)
%QTDIR%			The root directory of the Qt installation			...\Qt\5.11.2\msvc2017_64