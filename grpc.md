## 编译
* 代码下载: 
  - `git clone https://github.com/grpc/grpc.git && git submodule update --init`
* windows: 
  - **vcpkg** :    
      `vcpkg install grpc:x64-windows && vcpkg integrate install`
  - **choco & cmake** : [vs,git]   
      `choco install activeperl golang yasm`    
      `cmake .. -G "Visual Studio 15 2017" -DCMAKE_BUILD_TYPE=Release && cmake --build .`
* linux:
  - `sudo apt-get install build-essential autoconf libtool pkg-config && make && make install`
  + 修改 **Makefile** 中 `LDFLAGS` 为 **`-Wl,--unresolved-symbols=ignore-all`**
## 使用：
  - 编译proto时，**grpc_cpp_plugin** 要写全路径(mingw64/windows)
```
protoc -I ../../protos --grpc_out=. --plugin=protoc-gen-grpc='/e/tools/grpc/grpc_cpp_plugin.exe' ../../protos/route_guide.proto
protoc -I ../../protos --cpp_out=. ../../protos/route_guide.proto
```
  - vs引入.h/.cc文件，其中.cc可能要添加预编译头` #include "stdafx.h" `
  - vs禁用 SDL检查 ` error C4146: 一元负运算符应用于无符号类型，结果仍为无符号类型 `
  - vs依赖库引用 `ws2_32.lib;grpc++_cronet.lib;grpc++_unsecure.lib;grpc_unsecure.lib;grpc_cronet.lib;grpc++_reflection.lib;grpc++_error_details.lib;grpc_plugin_support.lib;grpc++.lib;grpc.lib`
  - cmake修改 **CMakeLists.txt** 中    
    `add_definitions(-D_WIN32_WINNT=0xA00)`  
    `target_link_libraries(main PRIVATE gRPC::gpr gRPC::grpc gRPC::grpc_cronet gRPC::grpc_unsecure)`