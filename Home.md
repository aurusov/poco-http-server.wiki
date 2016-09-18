Один раз генерим Makefile
```
git clone git@github.com:aurusov/poco-http-server.git
cd poco-http-server
mkdir build
cd build
cmake ..
```

Для [Eclipse IDE for C/C++ Developers](http://www.eclipse.org/downloads/packages/)
- `File - Import - C/C++ - Existing Code as Makefile Project - Next`
- `Existing code location` = корню скаченных исходников
- `Finish`
- `Project - Properties - C/C++ Build - Builder Settings - Build Directory` = `${workspace_loc:/poco-http-server/build}/`
- `Project - Properties - C/C++ Build - Behavior - Enable parallel build` = `on`
- `Project - Properties - C/C++ Build - Behavior - Build (Incremental build)` = `poco-http-server`
![properties for poco-http-server _002](https://cloud.githubusercontent.com/assets/5585202/18615707/c18b524a-7db5-11e6-8e30-7c8d102118ba.png)
![properties for poco-http-server _001](https://cloud.githubusercontent.com/assets/5585202/18615706/c0995a62-7db5-11e6-896e-04de1bf024fd.png)


- `Project - Build All`
