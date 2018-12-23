# CMake란

## CMake With MinGW

1. MinGW System path configuration
2. CMake Compiler setting
> set(CMAKE_C_COMPILER "C:/MinGW/bin/gcc")

> set(CMAKE_CXX_COMPILER "C:/MinGW/bin/g++")

 * cmake -G "MinGW Makefiles" .. -DCMAKE_SH="CMAKE_SH-NOTFOUND"

CMake 빌드할 때 자동으로 MinGW 메이크파일을 생성하지 않는다면, G옵션 -generate- 를 이용하여 빌드

sh.exe를 찾지 못한다고 에러를 발생시키면 뒤에 -DCMAKE_SH 옵션을 붙인다.
    -DCMAKE_SH="CMAKE_SH-NOTFOUND"
    