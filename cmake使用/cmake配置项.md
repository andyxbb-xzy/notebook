# -S
指定顶层CmakeLists.txt所在目录

```bash
cmake  -S ..
```

# -B 
指定生成构建目录 

```bash
cmake -S .. -B x86_build
```

# -D 
配置cmake 中配置项变量

```bash

cmake -S .. -B x86_build -DCMAKE_TOOLCHAIN_FILE=filename
```

# --install
用于库安装

```bash

cmake --install build-dir
```

# --build
编译指令

```bash

cmake --build build-dir
```

# --clean-first
清理旧的编译产物

```bash


cmake --build build-dir --clean-first
```

