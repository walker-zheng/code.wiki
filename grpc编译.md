* 代码下载: 
  - `git clone https://github.com/grpc/grpc.git && git submodule update --init`
* windows: 
  - **vcpkg** :    
      `vcpkg install grpc:x64-windows && vcpkg integrate install`
  - **choco & cmake** : [vs,git]   
      `choco install activeperl golang yasm`    
      `cmake .. -G "Visual Studio 15 2017" -DCMAKE_BUILD_TYPE=Release && cmake --build .`
  - 使用：
    - 编译proto时，**grpc_cpp_plugin** 要写全路径(mingw64/windows)
    - 修改 **CMakeLists.txt** 中    
      `add_definitions(-D_WIN32_WINNT=0xA00)`  
      `target_link_libraries(main PRIVATE gRPC::gpr gRPC::grpc gRPC::grpc_cronet gRPC::grpc_unsecure)`
* linux:
  - `sudo apt-get install build-essential autoconf libtool pkg-config && make && make install`
  + 修改 **Makefile** 中 `LDFLAGS` 为 **`-Wl,--unresolved-symbols=ignore-all`**