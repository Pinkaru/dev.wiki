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
>>  *-D 옵션 지정*
>> * MAKE_BUILD_TYPE=RELEASE/DEBUG      빌드 타입 지정
>> * BUiLD_DOCS=ON/OFF                  문서 생성
>> * BUILD_EXAMPLES=ON/OFF              예제 생성 - 실행파일
>> * BUILD_opencv_apps=ON/OFF           앱 생성
>> * BUILD_opencv_world=YES/NO          통합 lib 생성 옵션 opencv_world.lib
>> * CMAKE_INSTALL_PREFIX=설치 경로      VS install 할 때 설치 경로 지정
>> * DBUILD_SHARED_LIBS=ON/OFF          Shared Lib 생성 옵션
>> 3. Git bash 예제
>> `opencv $ mkdir build`
>> `opencv/build $ cmake ../ -DCMAKE_BUILD_TYPE=RELEASE -DBUILD_DOCS=ON -DBUILD_opencv_world=YES -DCMAKE_INSTALL_PREFIX=c:\\dev\\opencv`
> 4. 


build 폴더 생성 및 cmake 옵션 으로 빌드
	+ ~/build $ cmake ../ -DCMAKE_BUILD_TYPE=RELEASE -DBUILD_DOCS=ON -DBUILD_EXAMPLES=ON -DBUILD_opencv_apps=ON -DBUILD_opencv_world=YES -DCMAKE_INSTALL_PREFIX=c:\\dev\\opencv -DBUILD_SHARED_LIBS=ON -DENABLE_SSE41=ON -DENABLE_SSE42=ON

>> * Source Download
>> * CMake build
>> * Visual Studio Install
>> * 시스템 환경 변수 설정
>> * Visual Studio 속성 설정