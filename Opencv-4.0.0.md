## Source Download
_____

[Opencv 공식 홈페이지](https://opencv.org)
* [Opencv-4.0.0 다운로드](https://github.com/opencv/opencv/archive/4.0.0.zip)

1. 다운로드
2. 압축해제

____

## Opencv Build: CMake
____
* [CMake란?](https://github.com/Pinkaru/dev/wiki/CMake)
* Build 순서
> 1. Build 폴더 생성 
> 2. CMake 옵션 지정
>> 1. 
> 3. 
> 4. 


build 폴더 생성 및 cmake 옵션 으로 빌드
	+ ~/build $ cmake ../ -DCMAKE_BUILD_TYPE=RELEASE -DBUILD_DOCS=ON -DBUILD_EXAMPLES=ON -DBUILD_opencv_apps=ON -DBUILD_opencv_world=YES -DCMAKE_INSTALL_PREFIX=c:\\dev\\opencv -DBUILD_SHARED_LIBS=ON -DENABLE_SSE41=ON -DENABLE_SSE42=ON

>> * Source Download
>> * CMake build
>> * Visual Studio Install
>> * 시스템 환경 변수 설정
>> * Visual Studio 속성 설정