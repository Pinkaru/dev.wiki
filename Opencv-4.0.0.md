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
>> 3. Git bash 예제 <br>
>> `opencv $ mkdir build` <br>
>> `opencv\build $ cmake ../ -DCMAKE_BUILD_TYPE=RELEASE -DBUILD_DOCS=ON -DBUILD_opencv_world=YES -DCMAKE_INSTALL_PREFIX=c:\\dev\\opencv` <br>
> 4. Opencv Install (Visual Studio)
>> Build 폴더 내 'OpenCV.sin' 열기
>> 세부 프로젝트 중 'INSTALL' 빌드
> 5. 시스템 환경 변수 설정
>> * Opencv 설치 폴더 지정
>> * Opencv 설치 폴더 내 bin 폴더 지정
> 6. Visual Studio 속성 설정
>> *보기 -> 속성 -> 속성관리자*                     전체 프로젝트 속성 관리
>> *프로젝트 속성*                                  개별 프로젝트 별 속성 관리
>> * C/C++ -> 일반 -> 추가 포함 디렉터리:           Opencv Include 폴더 추가
>> * 링커 -> 일반 -> 추가라이브러리 디렉터리:        Opencv\설치환경(x86)\vc\lib
>> * 링커 -> 입력 -> 추가 종속성:                   opencv_world.lib 또는 필요 라이브러리


* Test: git commit