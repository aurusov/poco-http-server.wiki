Один раз генерим Makefile
```
git clone git@github.com:aurusov/poco-http-server.git
cd poco-http-server
mkdir build
cd build
cmake ..
```

Работаем из [Eclipse IDE for C/C++ Developers](http://www.eclipse.org/downloads/packages/)
- `File - Import - C/C++ - Existing Code as Makefile Project - Next`
- `Existing code location` = корню скаченных исходников
- `Finish`
- `Project - Properties - C/C++ Build - Builder Settings - Build Directory` = `${workspace_loc:/poco-http-server/build}/`
- `Project - Properties - C/C++ Build - Behavior - Enable parallel build` = `on`
- `Project - Properties - C/C++ Build - Behavior - Build (Incremental build)` = `poco-http-server`
